# 集中器守护进程

## 一句话概括

syswatchd 按配置启动集中器业务程序，通过进程存活、业务心跳和硬件看门狗三层信号发现故障，并根据影响范围选择重新拉起进程或重启设备。

## 为什么这么设计

集中器上的采集、通信、任务管理等服务需要长期运行。故障有三种典型形态：进程退出；进程仍存在但关键任务不再推进；守护进程或系统本身卡住。单一的 PID 检查只能覆盖第一种，因此需要分层监控。

| 层次 | 判断的问题 | 信号 | 恢复方式 |
| --- | --- | --- | --- |
| 进程监控 | 程序是否已经退出 | 检查受管 PID 对应的 /proc/<pid>/status | 依据配置重新启动或重启设备 |
| 业务软看门狗 | 进程活着时，业务是否仍有进展 | 业务程序周期写入 /var/volatile/watch/<pid> | 超时后终止进程，再交给进程监控层恢复 |
| 硬件看门狗 | 守护进程和系统是否还能持续运行 | syswatchd 周期写 /dev/watchdog | 停止喂狗后由硬件复位 |

核心方法是：先定义故障类型，再给每种故障选能反映它的信号；恢复时从局部到整机逐级升级。进程存在不等于业务正常，业务心跳也无法监控守护进程自身，所以三层各有作用。

## 实际工作流程

1. 安装时根据机型 TTYPE 和场景 LOCALE 生成 watchdog.conf，列出要启动的业务程序及其恢复模式。
2. syswatchd 运行初始化脚本，重建软看门狗目录，读取配置，转为后台守护进程。
3. 对每个配置项执行 fork + execv，并记录子进程 PID。
4. 主循环约每秒喂硬件狗、回收退出子进程、检查配置进程的 PID、扫描软心跳文件。
5. 业务程序调用 Feed(dead_seconds, name)，写入系统运行时间、允许的无心跳时长、PID 和名称。超过时限后，syswatchd 向该 PID 发送 SIGKILL；若进程陷入不可中断的 D 状态且多次尝试仍无法终止，则升级为整机重启。

## 三种恢复策略

- rerun：常驻业务退出后重新拉起，优先恢复局部功能。
- reboot：关键服务退出后，向其他受管子进程发送 SIGTERM，约 30 秒后调用系统重启。生成脚本中的 linkwatchd 使用该模式。
- once：允许任务结束后不再重新启动。生成脚本中的 flashspace-check.sh 是示例。

实际监控名单以设备上的 watchdog.conf 为准。软心跳只覆盖主动调用 Feed 的程序，不等于所有受管进程都有业务级健康检查。

## 适合面试的回答

> 我们把故障分成进程退出、业务卡死、守护程序或系统失效三个层次。守护进程保存自己启动的子进程 PID，周期检查它们是否存在；业务程序在关键工作路径写心跳，用来发现“进程还在但业务不推进”；守护进程持续喂硬件看门狗，为自身和系统级故障兜底。恢复时优先重新拉起单个进程，对关键依赖失效或无法终止的异常再升级到整机重启。

## 常见追问

**为什么心跳要由业务程序写？** 只有业务代码知道什么算有效进展。若独立的空循环一直喂狗，核心采集线程卡死时也会被误判为健康。喂狗点应选在关键任务完成或状态推进的位置。

**为什么已经有硬件狗，还要软狗？** 硬件狗只能判断 syswatchd 是否还能喂狗，不能区分哪个业务程序卡住。软狗支持针对单个进程进行局部恢复。

**为什么不只检查 PID？** PID 存在只表示进程还在，无法发现死锁、无限等待或业务线程停滞。

**如何选择阈值？** 应覆盖正常任务的最长执行时间和合理抖动，并结合实际工作周期。阈值太短会误杀，太长会拖慢恢复；不同业务应独立设置。

**有哪些实现风险？** 当前进程层按 PID 判断存在，未校验进程身份；心跳扫描未校验文件内容和 PID 对应关系，PID 复用可能误杀；看门狗打开或喂狗失败没有阻止主循环。工程上可增加身份校验、心跳文件校验、故障日志、重启退避和次数限制。

## ConfigFile::Read() 如何解析配置

ConfigFile 只负责把配置文件转为进程链表；真正的启动和监控由 ProgramWatch 完成。Read() 的步骤如下：

1. 确定路径：有非空 FileName 就使用它；否则优先选择 /home/app/watchdog.conf，不可读时退到 /home/app/conf/watchdog.conf。fopen 失败则打印错误并返回。
2. 设置默认 rebootinterval 为 10 天，然后逐行读取。每行最多读入 159 个字符；空格、等号、逗号、冒号、制表符和换行符都被当作分隔符。
3. 跳过空行、首个字段以 # 开头的注释行和不认识的指令。它不支持带引号的参数、转义或行内注释。
4. 遇到 rebootinterval 时读取天数并限制最大为 10 天；遇到 locale、cputype 时分别保存全局值，后续作为子进程环境变量。
5. 遇到 reboot、rerun、once 时分配 ProgramList 节点，设置 mode；下一个字段作为可执行文件 path，后续字段作为 execv 所需的 argv，最多存入 10 项。
6. 把节点插到链表头部，因此遍历与启动顺序和文件中的行顺序相反；读完后关闭文件。FirstProg() / NextProg() 供 ProgramWatch 遍历，Clear() 释放内存。

例：rerun /home/app/gathermng gathermng 会形成 mode=RERUN、path=/home/app/gathermng、param[0]=gathermng、param[1]=NULL。param[0] 是子进程的 argv[0]。

实现边界：while (!feof(fp)) 未检查 fgets 返回值，可能重复解析最后一行；全局配置缺值时 atoi/strlen 可能收到空指针；恰好 10 个参数时没有留下 argv 的 NULL 结束项；新节点的 zombie_stat 未初始化。rebootinterval 虽然被解析，但当前主循环未使用。

## D 状态与不可中断睡眠

Linux 进程状态 D 表示 uninterruptible sleep：进程正在内核中等待某项操作完成，常见于存储 I/O、网络文件系统和设备驱动。名称常被译为“磁盘睡眠”，但并不意味着一定在访问磁盘。可以通过 ps 的 STAT 列或 /proc/<pid>/status 的 State 字段观察。

与普通 S 状态的可中断睡眠不同，进程处在 D 状态时通常无法立即处理信号。即使发送 SIGKILL，也要等内核中的等待结束后才可能真正退出。如果底层设备或驱动一直不返回，进程可能长期停在 D 状态。

本项目的软心跳超时处理先检查目标 PID 是否为 D；若是，则调用 SaveSystem()，连续三次发送 SIGKILL，每次等待 1 秒。仍处于 D 状态就调用 /sbin/reboot，等待 20 秒后再尝试杀掉 syswatchd。这体现了“局部恢复无效时升级为整机重启”的思路。

面试中需要指出边界：D 状态不必然是永久故障，短暂 I/O 延迟也可能使进程暂时处于 D。仅约 3 秒就判定需要整机重启，可能造成误重启；更稳妥的办法是结合等待位置、设备错误日志、持续时长和业务影响判断。

## 启动与守护进程化

main() 先解析 -f 配置路径，运行 setsysmsq.sh 和 sysinit，清空并重建 /var/volatile/watch，然后读取配置。InitDaemon() 使用两次 fork：第一次让子进程调用 setsid() 脱离原会话和控制终端；忽略 SIGHUP 后第二次 fork，使最终进程不再是会话首进程。它还切到 /、设置 umask(0)、建立进程组、关闭继承的文件描述符，并将标准输入、输出、错误输出接到 /dev/null。随后 initenv() 设置 HOME、locale、cputype 并把工作目录切回 /home/app。

业务进程是在 InitDaemon() 之后由 ProgramWatch::Run() 执行 fork + execv 启动的，所以最终的守护进程保存并监控这些子进程的 PID。

在启动业务进程前，main() 还调用 setrlimit(RLIMIT_MSGQUEUE, ...) 申请把 POSIX 消息队列的软、硬资源上限设为 RLIM_INFINITY。这个限制针对同一实际用户 ID 可占用的 POSIX 消息队列内存，设置成功后会被子进程继承；它不取消单队列的其他内核限制。代码没有检查 setrlimit() 返回值，权限不足时可能未设置成功。

## 主循环：退出回收、恢复与心跳检查

主循环大致每秒执行一轮：

1. 向 /dev/watchdog 写数据喂硬件狗。
2. 用 waitpid(-1, &stat, WNOHANG) 非阻塞地回收所有当前已退出的子进程，避免僵尸进程；每回收一个 PID，就删除对应的 /var/volatile/watch/<pid> 文件。这里的 stat 没有用于判断退出原因。
3. 调用 ProgramWatch::Watch() 检查受管 PID。rerun 模式重新 fork + execv；reboot 模式通过 RebootSystem() 给仍运行的受管子进程发送 SIGTERM，并将 isreboot 置为 true；once 模式不再启动。
4. 若 isreboot 为 true，继续喂硬件狗并等待约 30 秒，给其他业务进程留退出时间，再调用 /sbin/reboot。守护进程的标准错误已指向 /dev/null，因此该分支的 perror() 通常不会在终端显示。
5. 调用 ftw(SOFT_WATCH_PATH, Watch, MAX_FILE_NUM) 扫描心跳文件，然后 sleep(1)。

这里有两个同名的 Watch：ProgramWatch::Watch() 判断子进程是否存在；全局 Watch() 是 ftw 的回调，判断心跳是否超时。ftw 的 MAX_FILE_NUM=100 是最多同时打开的目录描述符数量，不是最多扫描 100 个心跳文件。主循环没有检查 ftw() 的返回值。

## 监控媒介与数据流

| 路径 | 生产者和使用者 | 作用 |
| --- | --- | --- |
| /home/app/watchdog.conf 或 /home/app/conf/watchdog.conf | 安装脚本生成，syswatchd 启动时读取 | 配置受管程序及恢复模式，不是实时心跳 |
| /proc/<pid>/status | 内核提供，syswatchd 读取 | 查询 PID 是否存在以及进程状态 |
| /var/volatile/watch/<pid> | 业务进程的 Feed() 写入，syswatchd 扫描和删除 | 保存业务软看门狗心跳 |
| /dev/watchdog | syswatchd 写入，驱动处理 | 硬件看门狗设备接口，不是普通磁盘文件 |

syswatchd 在内存中保存自己启动的子进程 PID，再查询 /proc；没有依赖独立的 PID 文件判断其存活。syswatchd.log 是诊断日志，不是心跳媒介。

## 业务心跳：Feed() 怎样写

SoftDog.hpp 中的 process_t 包含 up_time（调用 Feed 时的系统运行秒数）、dead_seconds（允许无心跳的秒数）、pid 和 name[40]。Feed(dead_seconds, process_name) 使用 getpid()、sysinfo() 构造记录，再以 O_RDWR | O_CREAT 打开 /var/volatile/watch/<pid>，从文件开头写入整个二进制结构体并关闭。心跳采用系统运行时间，因此修改日历时间不会直接改变超时比较。

注释把 process_name 称作线程名，但文件按进程 PID 命名：这是每进程一份心跳。多个线程调用 Feed() 会覆盖同一记录，仍在喂狗的线程可能掩盖另一个线程卡死。源码建议喂狗间隔至少 5 秒且小于 dead_seconds；这只是调用方约定，Feed() 自身没有定时器。函数也没有检查 write() 是否完整成功，返回 true 不保证心跳真正落盘。

**关键边界：从未调用 Feed() 的进程没有心跳文件，syswatchd 无法对它做软心跳超时检查。** 如果该进程在配置中，进程退出仍可被 PID 监控发现；但进程活着却不工作时，不能仅靠 PID 检出。如果进程曾调用 Feed()，之后停止调用，已有文件才会随时间过期并触发软狗处理。

## 心跳扫描：全局 Watch() 怎样判超时

ftw() 将目录项的路径和类型交给全局 Watch(file, sb, flag)。回调只处理 FTW_F 普通文件；以二进制方式读取 process_t，并调用 sysinfo() 取得当前系统运行秒数。判断条件是 process.up_time + process.dead_seconds < info.uptime：严格大于截止时间才算超时。

超时且文件内 pid > 0 时，先检查该 PID 是否处于 D 状态；若是则进入 SaveSystem() 尝试终止并在必要时请求整机重启。随后当前编译分支使用 kill(pid, SIGKILL)；按名称执行 killall 的 #else 分支不会编译进去，这避免同名的多个 gatherexe 一起被杀。如果 name 是 gathermng，还会删除 /mtdpart0/record*.db。最后尝试删除该心跳文件，回调返回 0 继续遍历。

此回调只负责终止和清理，不保证重启。受管子进程退出后，由后续的 ProgramWatch::Watch() 按配置恢复；不在配置中的进程没有这层重新拉起机制。实现没有检查 fread() 是否读满、文件名 PID 与内容 PID 是否一致、kill() 是否成功。PID 复用或损坏文件可能误杀；删除 record*.db 时也没有等待目标进程确认退出。

## 硬件狗写入的两个字节

Watchdog::Open() 和 Watchdog::Feed() 都向 /dev/watchdog 写入字节序列 00 80，长度为 2。0x00 在这里是原始字节，不是字符串结束符；代码不能证明驱动把它们当作 16 位数 0x8000。标准 Linux watchdog 接口通常把写入视为一次喂狗，字节的具体含义仍须核对该设备驱动。打开或写入失败没有阻止主循环继续运行，设备是否真的启用需结合运行日志和驱动确认。
## 对应源码

- `sysconfig/syswatchd/watch.cpp`
  启动过程，调用InitDaemon()变为守护进程、主循环、心跳超时处理。
- sysconfig/syswatchd/program_watch.cpp：子进程启动、PID 监控和恢复策略。
- sysconfig/syswatchd/config_file.cpp：配置解析。
- `sysconfig/syswatchd/watchdog.cpp`
  硬件看门狗访问。
- pub/include/SoftDog.hpp：业务进程的心跳写入接口。
- sysconfig/conf/watchdog.sh：按设备型号生成受管程序清单。

注：以上是源码层面的设计分析。具体设备上的受管进程和硬件狗超时，仍应以设备配置及驱动为准。