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

> 学 Linux 不是一场短跑，是一种生活方式。
>
> 把每天敲命令的时间叠起来，三年后你和今天的自己会是两个人。
>
> 祝学有所成。
