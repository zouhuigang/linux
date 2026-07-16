# Linux 学习指南（中文详细版）

> 适用对象：想系统学习 Linux —— 从命令行入门，到系统编程，再到 Linux 内核开发的同学。
>
> 本文档结合本仓库（Linux 内核源码树）的实际结构，给出一条可执行的学习路径。
> 每一阶段都标注了**目标**、**预计耗时**、**关键资料**、**练习题**和**自检方式**。

---

## 目录

- [0. 学习路线总览](#0-学习路线总览)
- [1. 第一阶段：Linux 基础（命令行 + 工作环境）](#1-第一阶段linux-基础命令行--工作环境)
- [2. 第二阶段：系统管理与运维](#2-第二阶段系统管理与运维)
- [3. 第三阶段：Shell 脚本与文本处理](#3-第三阶段shell-脚本与文本处理)
- [4. 第四阶段：系统编程（C + Linux API）](#4-第四阶段系统编程c--linux-api)
- [5. 第五阶段：进入 Linux 内核](#5-第五阶段进入-linux-内核)
- [6. 第六阶段：内核子系统深入](#6-第六阶段内核子系统深入)
- [7. 第七阶段：参与内核社区](#7-第七阶段参与内核社区)
- [8. 学习方法与心态](#8-学习方法与心态)
- [9. 推荐书单 / 网站 / 工具](#9-推荐书单--网站--工具)
- [10. 常见坑与避雷指南](#10-常见坑与避雷指南)

---

## 0. 学习路线总览

```
            ┌──────────────────────────────────────────────┐
            │     第 7 阶段：参与社区，提交 Patch        │
            └──────────────────────────────────────────────┘
                              ▲
            ┌──────────────────────────────────────────────┐
            │  第 6 阶段：内核子系统（调度/内存/文件/网络） │
            └──────────────────────────────────────────────┘
                              ▲
            ┌──────────────────────────────────────────────┐
            │     第 5 阶段：内核入门（编译、调试、模块）   │
            └──────────────────────────────────────────────┘
                              ▲
            ┌──────────────────────────────────────────────┐
            │  第 4 阶段：系统编程（进程、线程、IO、网络） │
            └──────────────────────────────────────────────┘
                              ▲
            ┌──────────────────────────────────────────────┐
            │     第 3 阶段：Shell + awk/sed + Python      │
            └──────────────────────────────────────────────┘
                              ▲
            ┌──────────────────────────────────────────────┐
            │     第 2 阶段：系统管理（用户/服务/网络）    │
            └──────────────────────────────────────────────┘
                              ▲
            ┌──────────────────────────────────────────────┐
            │       第 1 阶段：命令行 + 文件系统 + 编辑器  │
            └──────────────────────────────────────────────┘
```

**总耗时参考**（按每周投入 10~15 小时计算）：

| 阶段 | 目标 | 预计耗时 |
|------|------|----------|
| 1 | 命令行熟练，能在 Linux 上日常工作 | 2~4 周 |
| 2 | 能自己装系统、配服务、排查网络问题 | 4~8 周 |
| 3 | 会写 Shell 脚本自动化日常任务 | 2~4 周 |
| 4 | 掌握 POSIX/Linux 系统调用，能写网络服务 | 2~3 个月 |
| 5 | 能编译内核、写出 Hello-World 内核模块 | 1~2 个月 |
| 6 | 至少深入一个子系统（调度 / 内存 / 文件 / 网络） | 3~6 个月 |
| 7 | 给 LKML 发出第一个被合并的 patch | 持续投入 |

**心态原则**：不必把每个阶段都"学透"再前进。**80% 的内容掌握 60% 就可以进入下一阶段**，遇到不懂的回头查文档反而效率更高。

---

## 1. 第一阶段：Linux 基础（命令行 + 工作环境）

### 1.1 目标

- 能在 Linux 终端里完成日常操作（不依赖图形界面）；
- 理解 Linux 的文件系统结构；
- 至少会一个命令行编辑器（推荐 `vim` 或 `nano`）。

### 1.2 准备环境

任选其一：

| 方式 | 说明 | 推荐场景 |
|------|------|----------|
| 物理机装 Linux | Ubuntu / Debian / Arch / Fedora | 长期主力 |
| 双系统 | Win + Linux | 想保留 Windows |
| WSL2 | Windows 上的 Linux 子系统 | 轻度学习 |
| 虚拟机 | VirtualBox / VMware / qemu | 试验和折腾 |
| 容器 | Docker / Podman | 想隔离环境 |
| 云服务器 | 阿里云 / 腾讯云 / DigitalOcean | 想顺便练习运维 |

**入门首选 Ubuntu LTS**（22.04 / 24.04），出问题最容易搜到答案。

### 1.3 必须掌握的命令

按主题分组，建议每天练 5~10 个，配合 `man <命令>` 查文档。

**文件与目录**
```
ls cd pwd mkdir rmdir rm cp mv ln touch stat file tree
```

**查看与编辑**
```
cat less more head tail tac wc
vim / nano / emacs
```

**查找**
```
find xargs locate which whereis type
grep egrep fgrep rg(ripgrep)
```

**权限与用户**
```
chmod chown chgrp umask
id whoami who w last
sudo su passwd
```

**进程与系统**
```
ps top htop kill pkill killall pgrep
uname uptime free df du
```

**网络**
```
ip ss ping traceroute mtr dig nslookup curl wget
```

**打包压缩**
```
tar gzip gunzip xz zstd zip unzip
```

**包管理**（按发行版选一个）
```
apt / apt-get     # Debian/Ubuntu
dnf / yum         # Fedora/RHEL/CentOS
pacman            # Arch
zypper            # openSUSE
```

### 1.4 必须理解的概念

- **FHS（Filesystem Hierarchy Standard）**：`/bin /etc /home /var /usr /tmp /proc /sys /dev` 各自的作用；
- **绝对路径 vs 相对路径**、`. ..  ~  -`；
- **stdin / stdout / stderr**，管道 `|`，重定向 `> >> < 2>&1 &> /dev/null`；
- **环境变量**：`PATH HOME SHELL LANG`，`export`、`~/.bashrc`、`~/.profile` 的差异；
- **权限模型**：r/w/x 对文件和目录的意义、setuid/setgid/sticky；
- **软链接 vs 硬链接**；
- **前台 / 后台 / 作业控制**：`&`、`Ctrl-Z`、`fg`、`bg`、`jobs`、`nohup`、`disown`。

### 1.5 练习题（自检）

1. 用一行命令统计当前目录下所有 `.c` 文件的总行数。
2. 找出 `/var/log` 里最近 24 小时内修改过、且大于 1 MB 的文件。
3. 把 `dmesg` 的输出中所有包含 `error` 或 `fail` 的行重定向到 `~/err.log`，**同时**还要能在终端看到。
4. 不退出 `vim`，怎么调一个 shell？怎么把 shell 命令的结果插入到当前文档？
5. 不用 `cp`，用 `tar` 把目录 `A` 完整复制到 `B`。
6. 一个进程占了 100% CPU，怎么快速找到它打开的所有文件？

### 1.6 推荐资料

- 《鸟哥的 Linux 私房菜——基础学习篇》第四版
- The Linux Command Line（William Shotts，有免费 PDF）
- 在线练习：<https://linuxjourney.com/>
- 速查表：<https://devhints.io/>

---

## 2. 第二阶段：系统管理与运维

### 2.1 目标

- 独立完成系统安装、分区、引导修复；
- 配置网络、防火墙、SSH、systemd 服务；
- 能看懂日志，排查"为什么这个服务起不来"。

### 2.2 核心知识点

#### 2.2.1 启动流程
```
BIOS/UEFI → bootloader(GRUB) → kernel → initramfs → systemd(PID 1)
         → /etc/systemd/system/*.target → services
```
建议手动走一遍：装 Arch Linux 是最好的练习（参考 Arch Wiki 的安装指南）。

#### 2.2.2 systemd
- `systemctl start/stop/status/enable/disable/restart`
- `journalctl -u <unit> -f`、`journalctl -b -1`（看上次启动日志）
- `.service / .timer / .socket / .target` 单元类型；
- 自己写一个 `.service`，让某个脚本开机自启。

#### 2.2.3 磁盘与文件系统
- 分区工具：`fdisk gdisk parted lsblk blkid`
- 文件系统：ext4 / xfs / btrfs / f2fs 的区别和选择；
- LVM、RAID、加密（LUKS）；
- 挂载与 `/etc/fstab`；
- `mount --bind`、`mount --rbind`、命名空间挂载。

#### 2.2.4 网络
- IPv4/IPv6 基础、子网掩码、路由；
- `ip addr / ip route / ip link`（取代旧的 `ifconfig route`）；
- `nmcli`（NetworkManager）和 `systemd-networkd`；
- 防火墙：`nftables`（新）和 `iptables`（旧），`ufw / firewalld`；
- 抓包：`tcpdump`、`wireshark`；
- DNS：`/etc/resolv.conf`、`systemd-resolved`；

#### 2.2.5 SSH 与远程
- 公私钥认证、`~/.ssh/config`、`ssh-agent`、`ssh -J`（跳板机）；
- `scp / rsync / sftp`；
- 端口转发（`-L / -R / -D`）。

#### 2.2.6 容器与虚拟化
- 至少会 `docker` 或 `podman` 基本操作（build/run/exec/logs/compose）；
- 了解 cgroup、namespace 的作用（这是后面学内核的引子）；
- KVM/qemu 知道是什么、为什么 Linux 内核开发离不开它。

### 2.3 实战项目

在自己的 Linux 上跑通：

1. 装一台 nginx + 一个 Python/Go 后端 + PostgreSQL 的 Web 站，配 HTTPS（Let's Encrypt）；
2. 用 systemd 把这个站点做成服务，开机自启、崩溃自动重启；
3. 配置 SSH 公私钥登录，禁用密码登录、禁用 root 远程登录；
4. 用 `tcpdump` 抓一次 HTTPS 握手，对照 TLS 流程看抓包结果；
5. 在 qemu 里启动一台只有 4 MB 内存的精简 Linux。

### 2.4 推荐资料

- ArchWiki（堪称 Linux 知识金矿）：<https://wiki.archlinux.org/>
- 《Linux 系统管理技术手册》（俗称紫皮书）
- Red Hat 官方文档（即使你不用 RHEL 也值得读）

---

## 3. 第三阶段：Shell 脚本与文本处理

### 3.1 目标

- 能写中等复杂度的 Shell 脚本（带函数、错误处理、参数解析）；
- 熟练使用 `awk / sed / grep / cut / sort / uniq / tr / xargs`；
- 知道 Shell 的边界 —— 什么时候应该改用 Python。

### 3.2 Bash 进阶要点

- `set -euo pipefail`、`trap` 信号处理；
- `[[ ]]` 与 `[ ]` 的差别、`(( ))` 算术、`$(...) ` 与反引号；
- 数组、关联数组、参数扩展（`${var:-default}`、`${var//pattern/repl}`）；
- here-doc / here-string；
- `getopts` 解析参数（更复杂用 Python 的 argparse）。

### 3.3 awk / sed 一定要会

至少能不查文档写出：

- 用 awk 按列求和、按列分组求平均；
- 用 sed 把日志里所有 `error_code=\d+` 改成 `error_code=XXX`；
- 用一行管道找出访问日志中 QPS 最高的 IP top 10。

### 3.4 练习

把你日常重复的操作写成脚本，至少 5 个，比如：

1. 自动备份 `~/` 下指定目录到远程（`rsync + ssh`）；
2. 监控某个进程，挂掉自动重启并发送通知；
3. 批量重命名一堆文件，按 EXIF 时间命名；
4. 把 git 仓库里超过 10 MB 的历史文件找出来。

---

## 4. 第四阶段：系统编程（C + Linux API）

> 这一阶段是从"会用 Linux"到"理解 Linux"的分水岭。**没有这一步就跳进内核，会非常痛苦**。

### 4.1 前置：C 语言

如果 C 不熟，先补：

- 指针、数组、字符串、结构体、union、bit-field；
- malloc / free，内存生命周期；
- 函数指针；
- 编译/链接过程（`gcc -E / -S / -c / -o`），静态库 `.a` 与动态库 `.so`；
- Makefile 基础。

参考：《C 程序设计语言》（K&R）、《C 和指针》、《C 专家编程》。

### 4.2 Linux 系统调用与 libc

按主题循序渐进：

#### 4.2.1 文件 I/O
```
open close read write lseek pread pwrite
fcntl dup dup2 pipe
stat fstat lstat
mmap munmap
```

#### 4.2.2 进程
```
fork vfork clone execve _exit wait waitpid
getpid getppid setsid setpgid
```
**重点**：理解 `fork + exec` 的组合是 Unix 进程模型的精髓。

#### 4.2.3 信号
```
signal sigaction kill raise alarm sigprocmask sigsuspend
```
理解可重入函数（async-signal-safe）的概念。

#### 4.2.4 线程（POSIX threads）
```
pthread_create pthread_join pthread_mutex_* pthread_cond_*
__thread / TLS
```

#### 4.2.5 进程间通信（IPC）
- 管道（pipe / FIFO）
- 共享内存（System V / POSIX / mmap）
- 信号量、消息队列
- Unix 域 socket

#### 4.2.6 网络编程
```
socket bind listen accept connect send recv
getaddrinfo
```
- TCP 三次握手 / 四次挥手；
- I/O 多路复用：`select → poll → epoll`，以及 `io_uring`（参见本仓库 `io_uring/` 目录）；
- 非阻塞 I/O、边缘触发 vs 水平触发。

### 4.3 实战项目（建议都写一遍）

1. **简易 Shell**：实现内置 `cd / pwd / exit`，支持管道、重定向、`&` 后台；
2. **HTTP 服务器**：单进程多路复用版（epoll）、多线程版、多进程版，对比性能；
3. **键值数据库 mini-redis**：内存哈希表 + epoll，支持 GET/SET/DEL；
4. **文件同步工具 mini-rsync**：基于 mmap + 差分；
5. **协程库**：用 `ucontext` 或 setjmp/longjmp 实现简单的协程调度。

### 4.4 推荐资料

- 《UNIX 环境高级编程》（APUE）—— 强烈推荐通读
- 《Linux/UNIX 系统编程手册》（TLPI，作者 Michael Kerrisk）
- 《UNIX 网络编程》卷一（UNP）
- `man 2 <syscall>`、`man 3 <libc-function>` 永远是第一手资料

---

## 5. 第五阶段：进入 Linux 内核

### 5.1 心理准备

Linux 内核大约有 **3000 万行代码**，没有人通读过。学习方法是"**点切入，面拓展**"：选一个感兴趣的子系统深入，其它的概念性了解即可。

### 5.2 内核源码树速览

打开本仓库根目录，你会看到（结合本仓库实际结构）：

| 顶层目录 | 作用 |
|----------|------|
| `arch/` | 各 CPU 架构相关代码（x86、arm64、riscv、loongarch、nios2 等） |
| `block/` | 块设备 I/O 层 |
| `certs/` | 内核签名相关证书 |
| `crypto/` | 内核加密 API |
| `drivers/` | 设备驱动（占代码量一半以上） |
| `fs/` | 文件系统（ext4、xfs、btrfs、overlayfs、ksmbd 等） |
| `include/` | 公共头文件 |
| `init/` | 内核启动相关（`main.c` 里有 `start_kernel()`） |
| `io_uring/` | io_uring 子系统 |
| `ipc/` | System V IPC（消息队列、信号量、共享内存） |
| `kernel/` | 内核核心：调度、信号、time、cgroup、sched_ext、tracing 等 |
| `lib/` | 内核内部用的库函数（链表、红黑树、字符串等） |
| `mm/` | 内存管理 |
| `net/` | 网络栈（socket、TCP/IP、netfilter、各种协议） |
| `rust/` | 内核 Rust 支持 |
| `samples/` | 各种内核 API 的示例代码（学习宝藏） |
| `scripts/` | 构建和辅助脚本 |
| `security/` | LSM 框架与 SELinux/AppArmor 等 |
| `sound/` | 音频子系统 |
| `tools/` | 用户态工具（`perf`、`bpf`、`turbostat` 等） |
| `usr/` | 内核内嵌 initramfs 相关 |
| `virt/` | 虚拟化（KVM 主框架） |
| `Documentation/` | 官方文档（含 `translations/zh_CN/` 中文翻译） |

**第一站推荐**：`Documentation/translations/zh_CN/`（中文）和 `Documentation/process/`（贡献流程）。

### 5.3 编译你自己的内核

以本仓库根目录为例：

```bash
# 1. 装好编译依赖（Debian/Ubuntu 示例）
sudo apt install build-essential bc bison flex libssl-dev libelf-dev \
    libncurses-dev pahole rsync zstd

# 2. 用当前发行版的配置作为起点
cp /boot/config-$(uname -r) .config
make olddefconfig            # 把新加的 CONFIG_ 项用默认值填上

# 3. 精简配置（很重要，不然能编一上午）
make localmodconfig          # 只保留当前实际加载的模块
# 或者
make tinyconfig              # 极小配置，配合 qemu 启动

# 4. 编译
make -j$(nproc)

# 5. 装到本机（谨慎！建议先用 qemu 跑）
sudo make modules_install
sudo make install
sudo update-grub             # Debian/Ubuntu

# 6. 用 qemu 跑（推荐学习方式）
qemu-system-x86_64 -kernel arch/x86/boot/bzImage \
    -append "console=ttyS0 root=/dev/sda" \
    -initrd /boot/initrd.img-$(uname -r) \
    -nographic
```

第一次成功在 qemu 里看到 `Hello from your own kernel` 的瞬间是个仪式感时刻。

### 5.4 第一个内核模块

新建一个目录 `~/hello_mod/hello.c`：

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>

static int __init hello_init(void)
{
    pr_info("hello: world (from a kernel module)\n");
    return 0;
}

static void __exit hello_exit(void)
{
    pr_info("hello: bye\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("you");
MODULE_DESCRIPTION("hello world");
```

`Makefile`：

```makefile
obj-m += hello.o
KDIR ?= /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

加载/卸载/查看：

```bash
make
sudo insmod hello.ko
dmesg | tail
sudo rmmod hello
```

**练习**：把上面的模块改成创建一个 `/proc/hello` 文件，读它返回当前时间。

### 5.5 内核调试与观测

| 场景 | 工具 |
|------|------|
| 打印日志 | `pr_info / pr_err / dev_dbg`，`dmesg`，`/sys/kernel/debug/dynamic_debug/control` |
| 在 qemu 里调试 | `qemu -s -S` + `gdb vmlinux`，`target remote :1234` |
| 性能分析 | `perf`（在本仓库 `tools/perf/`） |
| 跟踪 | `ftrace`（`/sys/kernel/debug/tracing/`）、`trace-cmd`、`bpftrace` |
| 动态注入 | eBPF（`tools/bpf/`、`samples/bpf/`） |
| 死锁 | lockdep（`CONFIG_PROVE_LOCKING=y`） |
| 内存 | KASAN、KFENCE、kmemleak |
| 崩溃分析 | `crash` + vmcore、kdump |

### 5.6 推荐资料

- 《Linux Kernel Development》—— Robert Love（薄、好读，入门首选）
- 《Understanding the Linux Kernel》—— Bovet & Cesati（经典但偏旧）
- 《Linux Device Drivers》第 3 版（LDD3）—— 写驱动必读
- 《深入理解 Linux 内核》《深入 Linux 内核架构》
- 本仓库 `Documentation/process/howto.rst` 与 `Documentation/translations/zh_CN/process/`
- LWN.net：每周的内核新闻（<https://lwn.net/>）

---

## 6. 第六阶段：内核子系统深入

挑 **1 个** 主线深入，2~3 个辅线了解即可。

### 6.1 进程调度（`kernel/sched/`）
- task_struct、run queue、CFS / EEVDF；
- 优先级、nice、CPU 亲和性；
- 实时调度类、deadline 调度；
- sched_ext（本仓库 `kernel/sched/ext.c`，新的可扩展调度框架）；
- 上下文切换的汇编路径（在 `arch/<arch>/`）。

### 6.2 内存管理（`mm/`）
- 物理 / 虚拟地址、页表、TLB；
- 伙伴系统（buddy allocator）、slab/slub/slob；
- 缺页异常路径（`do_page_fault`）；
- 反向映射（rmap）、page cache、swap；
- THP（透明大页）、内存压缩、OOM killer；
- cgroup v2 的 memory 控制器。

### 6.3 文件系统与块设备（`fs/`、`block/`）
- VFS 抽象（`super_block / inode / dentry / file`）；
- ext4 是怎么把 inode 存到磁盘上的；
- 写一个最简单的 in-memory 文件系统（参考 `fs/ramfs/`）；
- bio 层、blk-mq；
- io_uring（本仓库 `io_uring/`）。

### 6.4 网络栈（`net/`）
- skbuff（`include/linux/skbuff.h`）；
- 收包路径：NIC → NAPI → softirq → 协议栈 → socket 缓冲区；
- 发包路径与 qdisc；
- netfilter / nftables 钩子点；
- XDP / eBPF 网络。

### 6.5 同步原语（`kernel/locking/`）
- atomic、memory barrier；
- spinlock、rwlock、seqlock；
- mutex、rwsem、completion；
- RCU（重点，难点）；
- per-CPU 变量。

### 6.6 设备驱动（`drivers/`）
按子系统：字符设备 → 块设备 → 网络设备 → I2C/SPI → PCI → USB → DRM/GPU。
**首推**：先写一个字符设备驱动（实现 open/read/write/ioctl/release），再去看 `drivers/char/` 里现成的小驱动。

### 6.7 虚拟化（`virt/kvm/` + `arch/*/kvm/`）
- 如果对虚拟化感兴趣，KVM 是性价比最高的入口；
- 配合 qemu 学，能看见硬件辅助虚拟化（VT-x / SVM）是怎么工作的。

---

## 7. 第七阶段：参与内核社区

> 不一定要成为内核维护者，但**至少提交过一个被合并的 patch** 会让你对开源协作有彻底不同的理解。

### 7.1 必读文档（本仓库内）
- `Documentation/process/howto.rst`
- `Documentation/process/submitting-patches.rst`
- `Documentation/process/coding-style.rst`
- `Documentation/process/email-clients.rst`（邮件客户端配置，**别用 HTML 邮件**）
- 中文翻译：`Documentation/translations/zh_CN/process/`

### 7.2 找一个"第一个 patch"
- `Documentation/process/coding-style.rst` 风格检查跑 `scripts/checkpatch.pl`，能发现一堆 warning，从修复这些开始；
- `drivers/staging/` 里有大量需要清理的代码（社区欢迎新人在这里练手）；
- 拼写错误、注释错误、过时文档；
- 用 `grep -rn TODO` 或 `FIXME` 找小任务。

### 7.3 标准流程
```
git checkout -b fix-xxx
# 改动 ...
./scripts/checkpatch.pl --strict -g HEAD
git commit -s             # -s 加 Signed-off-by 是必须的
./scripts/get_maintainer.pl -f <修改的文件>   # 找收件人
git format-patch -1
git send-email --to=<maintainer> --cc=<list> 0001-xxx.patch
```
等待 review，根据反馈出 v2、v3 …… 直到被合并。

### 7.4 礼仪
- 邮件用纯文本；
- 不要 top-post（回复要内联）；
- 一封邮件一个 patch（系列用 `--cover-letter`）；
- 改完发 v2 时用 `--in-reply-to` 接到 v1 线程上；
- 维护者通常很忙，**两周没回再 ping 一次**，不要刷邮件。

---

## 8. 学习方法与心态

### 8.1 学习节奏

- **每天 1 小时**胜过每周突击 7 小时；
- 学新东西的同时**写**：博客、读书笔记、给自己讲解的图；
- 卡住超过 2 小时就放下，去运动 / 睡觉，明天再看；
- 不要追求"完全搞懂再继续"，**留一些模糊的接口在脑子里也是种能力**。

### 8.2 调试是最快的学习方式

```
"在源码里看 10 遍 schedule()，不如打一次断点跟一遍。"
```
任何看不懂的代码路径，能用 ftrace/gdb/kgdb/printk 把它跑起来 trace 一遍，理解会跃升一个台阶。

### 8.3 阅读源码的技巧
- 用 `vim + ctags/cscope`、`emacs + lsp`、`VS Code + clangd` 或在线工具 <https://elixir.bootlin.com/>；
- 看一个函数先看它**被谁调用** —— 比看它内部细节更能建立全局观；
- 留意 `Documentation/` 下对应子系统的文档，往往是设计者本人写的。

### 8.4 提问的艺术
社区提问遵循 [Smart Questions](http://www.catb.org/~esr/faqs/smart-questions.html) 的原则：
- 先 Google / 翻文档 / 看源码；
- 提问时说明：**做了什么、期望什么、实际发生什么、自己怀疑哪里**；
- 给出**最小可复现样例**。

---

## 9. 推荐书单 / 网站 / 工具

### 9.1 书
1. 《鸟哥的 Linux 私房菜》—— 入门
2. 《Linux 命令行与 Shell 脚本编程大全》—— 脚本
3. 《UNIX 环境高级编程》(APUE) —— 系统编程必读
4. 《Linux/UNIX 系统编程手册》(TLPI) —— 比 APUE 更新更全
5. 《UNIX 网络编程》卷一 (UNP) —— 网络编程
6. 《计算机系统：程序员的视角》(CSAPP) —— 体系结构基础
7. 《Linux Kernel Development》—— 内核入门最薄最好读
8. 《Linux Device Drivers》第 3 版 (LDD3) —— 驱动开发
9. 《深入理解 Linux 网络技术内幕》—— 网络栈
10. 《Linux 内核设计与实现》（同 7，中文版）

### 9.2 在线资源
- **官方文档**：本仓库 `Documentation/` 与 <https://docs.kernel.org/>
- **源码在线浏览**：<https://elixir.bootlin.com/linux/latest/source>
- **内核新闻**：<https://lwn.net/>（订阅周报，强烈推荐）
- **邮件列表归档**：<https://lore.kernel.org/>
- **ArchWiki**：<https://wiki.archlinux.org/>
- **man 在线**：<https://man7.org/>（作者就是 TLPI 作者）
- **eBPF 学习**：<https://ebpf.io/>

### 9.3 工具
- 终端：tmux / screen / zellij；
- Shell：bash / zsh + zsh-autosuggestions；
- 编辑器：vim / neovim / emacs / VS Code + clangd；
- 代码索引：cscope、global、ripgrep、fd；
- 内核构建辅助：`ccache`（编译加速）、`pahole`（结构体布局）；
- 调试：gdb、crash、bpftrace、perf、ftrace、trace-cmd；
- 虚拟化：qemu-system-* / virt-manager / libvirt。

---

## 10. 常见坑与避雷指南

| 坑 | 表现 | 建议 |
|----|------|------|
| 装系统折腾过度 | 一周都在调主题、字体、状态栏 | 时间盒：花一天搞完，差不多就行 |
| 编辑器战争 | 还没开始学就纠结 vim/emacs/vscode | 选一个用 1 个月再说，三个都会最理想 |
| 死磕鸟哥四五遍 | 同一本入门书看好几遍 | 看完一遍就上手，不懂的去查不要从头读 |
| 跳过 C 直接读内核 | 看 5 分钟就头晕 | 老老实实先把 APUE/TLPI 啃一半 |
| 在主机上 `make modules_install` 又装错配置 | 系统起不来 | 始终先在 qemu 里验证，或者保留旧内核能在 GRUB 切换 |
| 用 root 干活 | 删库跑路 | 普通用户 + sudo，重要操作 `--dry-run` 一次 |
| 抄命令不看 man | 出问题不知所云 | 至少把高频命令的 man 读一遍主要选项 |
| 内核改完不跑 checkpatch | patch 被维护者打回 | `scripts/checkpatch.pl` 是发 patch 前的肌肉记忆 |
| 用 HTML 邮件发 patch | 直接被忽略 | 用 `git send-email`，或配置 mutt / aerc |
| 学了一堆没项目 | 简历空白，面试讲不出 | 每阶段都至少留 1 个 GitHub 上能展示的项目 |

---

## 附录 A：30 天最小入门计划

如果时间紧，按这个表走：

| 天 | 内容 |
|----|------|
| 1-3 | 装 Linux（虚拟机或 WSL2），跑通基本命令 |
| 4-7 | 文件系统结构、权限、管道、重定向、vim 基础 |
| 8-10 | 包管理、systemd、SSH、网络命令 |
| 11-14 | Bash 脚本：变量、循环、条件、函数、`set -euo pipefail` |
| 15-18 | C 语言复习：指针、结构体、Makefile |
| 19-22 | 系统调用：open/read/write、fork/exec、pipe |
| 23-25 | 网络编程：写一个 echo server（select/epoll 各一遍） |
| 26-28 | 编译一次 Linux 内核（最小配置 + qemu 启动） |
| 29-30 | 写并加载一个 hello world 内核模块；写一篇学习总结 |

---

## 附录 B：本仓库特别推荐先看的目录

- `Documentation/translations/zh_CN/` —— 中文文档；
- `Documentation/process/` —— 社区流程；
- `samples/` —— 各种 API 的官方示例；
- `tools/` —— `perf`、`bpf`、`testing/selftests/`；
- `init/main.c` —— 内核启动入口，建议作为"第一篇看的内核源码"；
- `kernel/sched/core.c` —— `schedule()` 主调度函数。

---

## 附录 C：Linux 网络栈深入

> 把"一个数据包从网线到 socket"这条路完整跟一遍，比读 10 本网络书都管用。

### C.1 整体地图

```
                    用户态 (User space)
       ┌──────────────────────────────────────────┐
       │  应用     read/write/send/recv/sendmsg   │
       │  ↑                                       │
       │  socket fd ←─ getsockopt/setsockopt      │
       └──────────────────┬───────────────────────┘
                          │ system call (sys_recvmsg / sys_sendmsg)
       ━━━━━━━━━━━━━━━━━━━┿━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                          ▼                       内核态 (Kernel)
       ┌──────────────────────────────────────────┐
       │  BSD socket 层  (net/socket.c)           │
       │      ↑↓                                   │
       │  协议族 family  (AF_INET / AF_INET6 / AF_PACKET / AF_UNIX …)
       │      ↑↓                                   │
       │  传输层 TCP/UDP/SCTP  (net/ipv4, net/ipv6)
       │      ↑↓                                   │
       │  IP 层 + Netfilter / routing             │
       │      ↑↓                                   │
       │  邻居/ARP/NDISC                          │
       │      ↑↓                                   │
       │  qdisc (TX) / GRO+RPS+RFS (RX)           │
       │      ↑↓                                   │
       │  网卡驱动 (drivers/net/ethernet/...)     │
       └──────────────────┬───────────────────────┘
                          │ DMA / 中断 / Ring buffer
       ━━━━━━━━━━━━━━━━━━━┿━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                          ▼                       硬件
                       NIC (网卡)
                          │
                        线缆 / 光纤 / Wi-Fi
```

源码位置一览：

| 层 | 主要源码（本仓库） |
|----|--------------------|
| socket 系统调用 | `net/socket.c` |
| 协议族注册 | `net/core/sock.c`、各 `net/<family>/af_<x>.c` |
| sk_buff | `include/linux/skbuff.h`、`net/core/skbuff.c` |
| 收包核心 | `net/core/dev.c`（`__netif_receive_skb_core` 等） |
| TCP | `net/ipv4/tcp*.c`、`net/ipv4/tcp_input.c`、`tcp_output.c` |
| UDP | `net/ipv4/udp.c` |
| IP | `net/ipv4/ip_input.c`、`ip_output.c`、`route.c` |
| netfilter | `net/netfilter/` |
| qdisc / TC | `net/sched/` |
| 邻居子系统 | `net/core/neighbour.c`、`net/ipv4/arp.c` |
| eBPF/XDP | `net/core/filter.c`、`net/xdp/` |

### C.2 关键数据结构

#### `struct sk_buff`（**skb**，整个网络栈的"数据包对象"）
- 数据包在内核里**几乎不复制**，靠 skb 头部的指针 `head/data/tail/end` 划分缓冲区域；
- 协议栈每经过一层就 `skb_pull` / `skb_push` 移动 `data` 指针来"看到"对应层的头；
- 重要字段：`dev`（哪块网卡）、`sk`（关联的 socket）、`protocol`、`cb[48]`（per-layer 私有数据）、`hash`、`mark`、`priority`。

#### `struct sock` / `struct tcp_sock` / `struct udp_sock`
- `sock` 是内核里的 socket 表示（用户态那个 fd 在内核对应一个 `struct socket`，里面 `sk` 指向 `struct sock`）；
- TCP 把 `sock` 嵌进 `inet_connection_sock`、再嵌进 `tcp_sock`，体现"is-a"的层次。

#### `struct net_device`
- 一块网卡（含虚拟网卡，如 `lo`、`veth`、`tun/tap`、`bridge`、`vxlan`）；
- 关键回调：`ndo_start_xmit`（发包入口）、`ndo_open / ndo_stop`。

#### `struct net`
- 一个**网络命名空间**（network namespace）。容器之所以能有独立的网络栈，就是因为大多数全局表（路由、netfilter 规则、socket 哈希、`/proc/net`）都按 `struct net` 切分。

### C.3 收包路径（RX）—— 一步步追踪

1. **网卡 DMA 写到 RX ring buffer**，触发硬中断；
2. 驱动的硬中断 handler 关闭网卡中断，**调度 NAPI poll**（`napi_schedule`）；
3. 软中断 `NET_RX_SOFTIRQ` 在 `ksoftirqd` 或当前 CPU 上跑 `net_rx_action`；
4. 它调用驱动的 `poll`（如 `ixgbe_poll`），从 ring 里取出报文构造 skb，再调 `napi_gro_receive`；
5. **GRO**（Generic Receive Offload）把多个相邻的 TCP 段合成一个大 skb，减少协议栈调用次数；
6. **RPS/RFS** 把 skb hash 到合适的 CPU，跨核处理减小热点；
7. `__netif_receive_skb_core` 派发到对应 `packet_type`（按 `skb->protocol`）；
8. IPv4 包走 `ip_rcv → ip_rcv_finish → ip_local_deliver → ip_local_deliver_finish`，中间穿过 netfilter `PREROUTING / LOCAL_IN` 钩子；
9. 传输层 `tcp_v4_rcv` / `udp_rcv`；
10. TCP 通过 hash 表找到对应 `sock`，进入 `tcp_v4_do_rcv → tcp_rcv_established`，把数据塞进 `sk->sk_receive_queue`；
11. 唤醒在 `recv` / `epoll` 上等待的进程。

**练习**：用 `bpftrace -e 'kprobe:tcp_v4_rcv { @[comm] = count(); }'` 看看现在哪些进程在收 TCP 包。

### C.4 发包路径（TX）

1. 应用 `send/write` → `sys_sendmsg` → `inet_sendmsg` → `tcp_sendmsg`；
2. TCP 把用户数据拷到 skb 的 `sk_write_queue`，按 MSS 切片，等待发送时机（Nagle、cwnd、发送窗口）；
3. `tcp_write_xmit → tcp_transmit_skb` 构造 TCP 头，调 `ip_queue_xmit`；
4. IP 层查路由（`ip_route_output_key`）、加 IP 头、过 netfilter `LOCAL_OUT / POSTROUTING`；
5. 邻居子系统补 MAC 头（如需 ARP/NDISC，先广播解析）；
6. 进 qdisc（`__dev_queue_xmit`），按 TC 规则可能排队、整形、丢弃；
7. 调驱动 `ndo_start_xmit`，描述符放回 TX ring；
8. 网卡 DMA 读走、上线。

### C.5 必须理解的"全栈"概念

| 概念 | 一句话 |
|------|--------|
| **NAPI** | 把"每包一中断"变成"一次中断 + 主动 poll"，高吞吐下降负载 |
| **GRO / GSO / TSO** | 把多个小包在协议栈里当成一个大包处理（GRO 收 / GSO 发软件 / TSO 发硬件） |
| **RSS** | 网卡硬件按 hash 把不同流分到不同 RX 队列 |
| **RPS / RFS** | 软件版本的 RSS / 把流"亲和"到处理对应 socket 的 CPU |
| **XPS** | 发送方向把不同 CPU 绑到不同 TX 队列 |
| **Checksum offload** | 校验和算交给硬件 |
| **SO_REUSEPORT** | 多个进程绑同一端口，内核按流 hash 分发，避免惊群 |
| **TCP_CORK / TCP_NODELAY** | 是否聚合小包（关 Nagle 与否） |
| **TFO（TCP Fast Open）** | 利用 cookie 在 SYN 里就带数据，省一个 RTT |
| **MPTCP** | 多路径 TCP（内核已内置） |
| **BBR / CUBIC** | 拥塞控制算法，`sysctl net.ipv4.tcp_congestion_control` |

### C.6 Netfilter / nftables 钩子点

收发包路径上有 5 个钩子（在 `include/uapi/linux/netfilter.h`）：

```
       PREROUTING   →   ROUTING   →   FORWARD   →   POSTROUTING
                            ↓                            ↑
                         LOCAL_IN                    LOCAL_OUT
                            ↓                            ↑
                          本机进程                    本机进程
```

- iptables / nftables 的规则就挂在这些钩子上；
- conntrack（连接跟踪）也是 netfilter 模块，是 NAT、状态防火墙、容器网络的基础；
- 现代发行版优先用 `nftables`（命令 `nft`），iptables 命令通常被翻译成 nft 规则。

### C.7 流量控制（TC / qdisc）

- qdisc 挂在 `net_device` 的发送方向（也有 ingress qdisc）；
- 经典 qdisc：`pfifo_fast`、`tbf`、`htb`、`sfq`、`fq`、`fq_codel`、`cake`；
- 用 `tc qdisc add dev eth0 root cake bandwidth 100mbit` 这种命令能直接限速/整形；
- TC + eBPF（`tc-bpf`）能写自定义分类器/动作。

### C.8 容器网络

容器网络本质就是"用 namespace + veth + bridge/iptables/eBPF 拼出来的"：

```
 容器 A netns        容器 B netns           host netns
   eth0(veth)         eth0(veth)         veth-a   veth-b
     │                  │                   │        │
     └──── pair ────────┘   ←──── pair ─────┴────┐   │
                                                  │   │
                                              docker0 (bridge)
                                                  │
                                                eth0
```

- `veth` 是一对虚拟网卡，一端在容器 netns，一端在 host；
- `docker0` / `cni0` 是 Linux bridge；
- Pod 之间跨主机靠 overlay（VXLAN / Geneve / IPIP）或路由（calico BGP）；
- Service 负载均衡过去是 iptables/IPVS，现在大量在转向 eBPF（Cilium）。

### C.9 网络性能观测速查

| 指标 | 工具 |
|------|------|
| 吞吐 / 带宽 | `iperf3`、`netperf` |
| 重传 / 拥塞 | `ss -tin`（看 `cwnd / rtt / retrans`）、`tcpretrans` (bcc) |
| 队列 | `tc -s qdisc`、`ethtool -S eth0` |
| 软中断热点 | `mpstat -P ALL 1`、`/proc/softirqs` |
| 协议栈延迟 | `tcpdump` + 时间戳、`bpftrace`、`tcplife` (bcc) |
| 丢包 | `dropwatch`、`/proc/net/snmp`、`nstat`、`ethtool -S` |
| 连接表 | `ss -s`、`conntrack -L` |
| 系统级 | `bpftrace`、`perf top -e 'net:*'` |

### C.10 网络方向的实操路线

1. **抓一次完整 TCP 三次握手**：在两台机器之间 `tcpdump -i any -w handshake.pcap port 12345`，对照 wireshark 看 SYN/SYN-ACK/ACK 标志位、`seq/ack`、窗口缩放、SACK；
2. **写一个最小 echo server**，分别用 `select / poll / epoll(LT) / epoll(ET) / io_uring` 实现一遍，`wrk` 压测对比；
3. **手搓一个网桥环境**：
   ```
   ip netns add ns1 && ip netns add ns2
   ip link add veth1 type veth peer name veth1b
   ip link add veth2 type veth peer name veth2b
   ip link set veth1 netns ns1
   ip link set veth2 netns ns2
   ip link add br0 type bridge
   ip link set veth1b master br0 && ip link set veth2b master br0
   ip link set br0 up && ip link set veth1b up && ip link set veth2b up
   ip netns exec ns1 ip addr add 10.0.0.1/24 dev veth1 && ip netns exec ns1 ip link set veth1 up
   ip netns exec ns2 ip addr add 10.0.0.2/24 dev veth2 && ip netns exec ns2 ip link set veth2 up
   ip netns exec ns1 ping 10.0.0.2
   ```
4. **拥塞控制对比**：在两台机器中间用 `tc netem` 注入丢包/延迟，分别切 `cubic / bbr` 看 throughput 曲线；
5. **trace 一个 SYN 包从网卡到 `accept` 返回**：用 `bpftrace` 在 `__netif_receive_skb_core`、`tcp_v4_rcv`、`tcp_v4_do_rcv`、`tcp_conn_request`、`inet_csk_accept` 各打一个 kprobe，打印时间戳。

### C.11 推荐资料（网络方向）

- 《Understanding Linux Network Internals》—— Christian Benvenuti（旧但仍是地图级好书）
- 《深入理解 Linux 网络技术内幕》
- 《TCP/IP 详解》卷一、卷二
- 《Computer Networks: A Systems Approach》
- LWN 网络归档：<https://lwn.net/Kernel/Index/#Networking>
- Cloudflare / Cilium / Meta 的网络工程博客
- 本仓库 `Documentation/networking/`

---

## 附录 D：eBPF 完整指南

> eBPF 让你**在内核里安全地跑用户写的代码**，是过去十年 Linux 最重要的演进之一。
> 从可观测性、网络、安全、调度（sched_ext）到 Android 性能分析，eBPF 无处不在。

### D.1 eBPF 是什么 / 不是什么

**是什么**：
- 一个内核里的虚拟机（64-bit RISC 风格指令集 + 11 个寄存器）；
- 一个**验证器**（verifier），加载前静态分析确保程序不会崩溃、不会死循环、不会越界访问；
- 一个 JIT，把 eBPF 字节码编译成原生指令（x86/arm64/riscv 都支持）；
- 一组**钩子点**：从 syscall、kprobe、tracepoint，到 XDP、TC、cgroup、socket、LSM、struct_ops（如 sched_ext）。

**不是什么**：
- 不是 Linux 内核模块的替代（不能任意改内核数据结构）；
- 不是图灵完备的通用语言（有指令数上限、循环受限）；
- 不是"魔法"——任何 eBPF 程序都要通过 verifier 才能加载。

### D.2 主要程序类型（按用途分）

| 类型 | 钩子点 | 典型场景 |
|------|--------|----------|
| `BPF_PROG_TYPE_KPROBE` | 任意内核函数入口/返回 | 函数追踪、性能分析 |
| `BPF_PROG_TYPE_TRACEPOINT` | 静态 tracepoint | 比 kprobe 稳定的追踪 |
| `BPF_PROG_TYPE_RAW_TRACEPOINT` | tracepoint 原始入口 | 性能更高的 trace |
| `BPF_PROG_TYPE_PERF_EVENT` | perf 事件 | 采样型 profiling（火焰图） |
| `BPF_PROG_TYPE_XDP` | 网卡驱动收包最早期 | DDoS 防御、load balancer（Cilium、Katran） |
| `BPF_PROG_TYPE_SCHED_CLS` (tc-bpf) | TC ingress/egress | 容器网络、QoS |
| `BPF_PROG_TYPE_SOCK_OPS` | TCP 状态机回调 | 调 TCP 参数、Sidecar 加速 |
| `BPF_PROG_TYPE_CGROUP_*` | cgroup 边界 | 容器级的网络/系统调用过滤 |
| `BPF_PROG_TYPE_LSM` | LSM 钩子 | 安全策略（KRSI） |
| `BPF_PROG_TYPE_STRUCT_OPS` | 实现内核 vtable | sched_ext（用 eBPF 写调度器） |
| `BPF_PROG_TYPE_LIRC_MODE2` | 红外遥控 | （奇怪但真的有） |

### D.3 BPF maps —— 用户态 ↔ 内核态的桥

| Map 类型 | 用途 |
|----------|------|
| `BPF_MAP_TYPE_HASH` / `LRU_HASH` | 通用哈希表 |
| `BPF_MAP_TYPE_ARRAY` | 定长数组（常用作 per-CPU 计数器索引） |
| `BPF_MAP_TYPE_PERCPU_*` | 每 CPU 一份，免锁累加 |
| `BPF_MAP_TYPE_RINGBUF` | 内核 → 用户态高效事件流（**首选**） |
| `BPF_MAP_TYPE_PERF_EVENT_ARRAY` | 老的 perf buffer，ringbuf 出来前用这个 |
| `BPF_MAP_TYPE_LPM_TRIE` | 最长前缀匹配（IP 路由表用） |
| `BPF_MAP_TYPE_SOCK*` | 存 socket，做 socket-level redirect |
| `BPF_MAP_TYPE_CPUMAP` / `DEVMAP` | XDP 重定向到 CPU / 网卡 |

### D.4 工具链怎么选

按"易用性 → 性能 / 灵活性"递增：

1. **bpftrace** —— "eBPF 的 awk"，单行命令就能 trace，**学习首选**；
2. **BCC**（python 包装 + 内联 C）—— 老牌但已被认为是过渡方案；
3. **libbpf + CO-RE** —— 现代标准。C 写 eBPF 程序，编一次到处跑（Compile Once, Run Everywhere）；
4. **ebpf-go**（Cilium 的库）/ **aya**（Rust）/ **libbpf-rs** —— 各语言的 libbpf 绑定；
5. **bpftool** —— 内核自带（在本仓库 `tools/bpf/bpftool/`），调试/dump map/inspect program 必备。

### D.5 第一个 eBPF 程序（bpftrace 版）

```bash
sudo apt install bpftrace          # 或 dnf install bpftrace
# 1. 谁在打开文件？
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'

# 2. 哪些进程在 fork？
sudo bpftrace -e 'tracepoint:sched:sched_process_fork { @[comm] = count(); }'

# 3. TCP 重传次数 Top
sudo bpftrace -e 'kprobe:tcp_retransmit_skb { @[comm] = count(); }'

# 4. 每个进程的 read 字节数直方图
sudo bpftrace -e 'tracepoint:syscalls:sys_exit_read /args->ret > 0/ { @[comm] = hist(args->ret); }'
```

这几条够你解决工作中 80% 的"性能/行为不明"问题。

### D.6 第一个 libbpf + CO-RE 程序

最小骨架（统计每个进程的 `execve` 次数）：

`hello.bpf.c`：

```c
#include "vmlinux.h"                 // 用 bpftool 生成
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_tracing.h>

struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __type(key, u32);                // pid
    __type(value, u64);              // count
    __uint(max_entries, 10240);
} exec_count SEC(".maps");

SEC("tracepoint/syscalls/sys_enter_execve")
int handle_execve(struct trace_event_raw_sys_enter *ctx)
{
    u32 pid = bpf_get_current_pid_tgid() >> 32;
    u64 *v = bpf_map_lookup_elem(&exec_count, &pid);
    u64 one = 1;
    if (v) __sync_fetch_and_add(v, 1);
    else   bpf_map_update_elem(&exec_count, &pid, &one, BPF_ANY);
    return 0;
}

char LICENSE[] SEC("license") = "GPL";
```

`hello.c`（用户态 loader 极简版，省去骨架代码 `.skel.h`）：

```c
#include <bpf/libbpf.h>
#include "hello.skel.h"

int main(void) {
    struct hello_bpf *skel = hello_bpf__open_and_load();
    hello_bpf__attach(skel);
    printf("Press Ctrl-C to stop.\n");
    pause();
    hello_bpf__destroy(skel);
    return 0;
}
```

构建步骤：

```bash
# 1. 装依赖
sudo apt install clang llvm libbpf-dev linux-tools-common

# 2. 生成 vmlinux.h（描述当前内核类型布局）
bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h

# 3. 编 eBPF 程序为字节码 .o
clang -g -O2 -target bpf -D__TARGET_ARCH_x86 -c hello.bpf.c -o hello.bpf.o

# 4. 生成 skeleton 头
bpftool gen skeleton hello.bpf.o > hello.skel.h

# 5. 编用户态 loader
clang hello.c -lbpf -o hello

# 6. 跑
sudo ./hello
```

### D.7 XDP / TC eBPF（网络方向）

#### XDP（**最早**的钩子点，在网卡驱动里）
```c
SEC("xdp")
int drop_udp(struct xdp_md *ctx) {
    void *data     = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > data_end) return XDP_PASS;
    if (eth->h_proto != bpf_htons(ETH_P_IP)) return XDP_PASS;

    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > data_end) return XDP_PASS;
    if (ip->protocol == IPPROTO_UDP) return XDP_DROP;
    return XDP_PASS;
}
char _license[] SEC("license") = "GPL";
```
- 加载：`ip link set dev eth0 xdp obj drop_udp.o sec xdp`；
- 返回值：`XDP_PASS / XDP_DROP / XDP_TX / XDP_REDIRECT`；
- 性能：在 10G/100G 网卡上能跑到接近线速（>10Mpps），常用于 DDoS 防御与 L4 负载均衡（Katran、Cilium）。

#### TC eBPF（在 qdisc 层）
- 比 XDP 晚但比 socket 层早；
- 适合做容器网络、QoS；
- Cilium 的核心数据路径就是 tc-bpf。

### D.8 eBPF 在哪些"大事"里被用到

- **可观测性**：Pixie、Parca、Pyroscope、Datadog、Falco、tetragon；
- **容器网络**：Cilium（替代 kube-proxy 的事实标准）；
- **L4 负载均衡**：Facebook Katron、Cloudflare Unimog；
- **安全**：tetragon、KRSI（基于 BPF 的 LSM）；
- **调度**：本仓库 `kernel/sched/ext.c`（sched_ext）—— 让用户在用户态/eBPF 里写调度器；
- **存储 / IO**：fs-verity、io_uring + bpf 试验性方向；
- **Android**：tracing、网络计费、热修补。

### D.9 eBPF 安全模型怎么保证不崩内核

每一段 eBPF 程序加载时要过 **verifier**：

1. 控制流图分析 → 不能有"未被验证"的边；
2. 类型/范围跟踪 → 任何内存访问都必须证明"在合法区间"；
3. 循环受限 → 老内核完全不允许循环，新内核支持 `bpf_loop` 和有界循环；
4. 指令数上限 → 防止永远跑不完；
5. helper 调用白名单 → 只能调内核暴露给 eBPF 用的 `bpf_*` 辅助函数。

通过验证之后，JIT 把字节码编译成本地指令，附加到钩子上。

### D.10 调试 eBPF 的常用招

| 招 | 命令 |
|----|------|
| 看程序日志 | `cat /sys/kernel/debug/tracing/trace_pipe`（配合 `bpf_printk()`） |
| 看加载的所有 prog | `sudo bpftool prog list` |
| 看 prog 字节码 / JIT | `sudo bpftool prog dump xlated id <id>` / `dump jited id <id>` |
| 看 map 内容 | `sudo bpftool map dump id <id>` |
| 解释 verifier 报错 | 仔细读 verifier log（开 `BPF_LOG_LEVEL=2`），通常错在"指针没检查范围" |
| BTF 缺失 | 装 `linux-image-*-dbgsym` 或自己编内核开 `CONFIG_DEBUG_INFO_BTF=y` |

### D.11 实战路线（eBPF）

1. **第 1 周**：bpftrace 写 10 个单行脚本，覆盖：syscall 计数、文件打开、TCP 重传、CPU 调度延迟；
2. **第 2 周**：用 libbpf + CO-RE 写一个统计 `execve` 的小工具，用户态打印 top-10；
3. **第 3 周**：写一个 XDP 程序做 IP 黑名单（HASH map 存黑名单 IP）；
4. **第 4 周**：用 tc-bpf 在两个 veth 上做"按字节数限速"或"丢 1% 的包"；
5. **第 5 周**：读一个真实项目的 eBPF 代码，推荐：
   - `samples/bpf/`（本仓库内）
   - `tools/bpf/bpftool/`（本仓库内）
   - <https://github.com/iovisor/bcc/tree/master/libbpf-tools>
   - <https://github.com/cilium/cilium>（重量级，挑一个小数据路径看）

### D.12 推荐资料（eBPF）

- 官网 / 文档：<https://ebpf.io/> 和 <https://docs.kernel.org/bpf/>
- 《Learning eBPF》—— Liz Rice（**目前最好的入门书**，有中文版）
- 《BPF Performance Tools》—— Brendan Gregg（性能分析圣经）
- 《Linux Observability with BPF》—— David Calavera 等
- 教程：<https://github.com/eunomia-bpf/bpf-developer-tutorial>（中英文，循序渐进）
- libbpf-bootstrap：<https://github.com/libbpf/libbpf-bootstrap>（CO-RE 工程模板）
- 本仓库：`samples/bpf/`、`tools/bpf/`、`Documentation/bpf/`、`net/core/filter.c`、`kernel/bpf/`

### D.13 常见坑

| 坑 | 排查 |
|----|------|
| `R1 unbounded memory access` | 访问前忘了检查 `data + n > data_end` |
| `helper call is not allowed in probe` | 这个 helper 在你的程序类型下不可用，查 `bpf_helpers.h` |
| BTF 缺失（CO-RE 失败） | 内核没开 `CONFIG_DEBUG_INFO_BTF`，换内核或装 dbgsym |
| 老内核不支持 ringbuf | 退回 `PERF_EVENT_ARRAY` |
| XDP 加不上去 | 驱动没实现 native XDP，回落 generic 模式或换网卡 |
| `bpf_printk` 没输出 | 看 `/sys/kernel/debug/tracing/trace_pipe`，不是 dmesg |
| 程序加载后 CPU 飙高 | 钩点选错（如 kprobe 挂到了热路径），换 tracepoint 或加采样 |

---

> 学 Linux 不是一场短跑，是一种生活方式。
>
> 把每天敲命令的时间叠起来，三年后你和今天的自己会是两个人。
>
> 祝学有所成。
