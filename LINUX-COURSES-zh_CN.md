# Linux 内核入门微课（5 节，零基础友好）

> 这份文档是给**操作系统新手**写的。
> 每节课只啃**几行真实的内核代码**，配图和"动手实验"，半小时就能看完一节。
> 所有代码片段都来自本仓库（Linux 内核源码），文末标了文件路径和行号，你可以打开对照。

**先决条件**：会 C 语言的指针 + 结构体；其它都不需要。

**学习顺序**（由浅入深）：

| # | 课程 | 难度 | 预计耗时 |
|---|------|------|----------|
| 1 | 内核启动时的"第一句话" | ★ | 20 min |
| 2 | `container_of` —— 内核最巧妙的一个宏 | ★★ | 30 min |
| 3 | 侵入式链表 `list_head` | ★★★ | 45 min |
| 4 | 解剖一个最简单的系统调用 `getpid` | ★★★ | 30 min |
| 5 | 写一个 `/dev/null` 那样的字符设备 | ★★★★ | 60 min |

---

## 课程 1：内核启动时说的"第一句话"

> 目标：知道 Linux 启动后第一个打印是怎么来的，从此看懂 `dmesg`。

### 1.1 故事

电脑开机时，先是 BIOS/UEFI，然后是 GRUB，最后控制权交给 Linux 内核。
内核入口函数叫 `start_kernel()`。它在最开始就要打印一行欢迎语 —— 这就是 `dmesg` 第一行那条 `Linux version 7.1.0-rc5 ...`。

我们一起看这一行到底是怎么来的。

### 1.2 真实代码（本仓库 `init/main.c:1017`）

```c
void start_kernel(void)
{
    char *command_line;
    char *after_dashes;

    set_task_stack_end_magic(&init_task);
    smp_setup_processor_id();
    debug_objects_early_init();
    init_vmlinux_build_id();

    cgroup_init_early();

    local_irq_disable();
    early_boot_irqs_disabled = true;

    boot_cpu_init();
    page_address_init();
    pr_notice("%s", linux_banner);     // ← 就是这一行！
    setup_arch(&command_line);
    ...
```

### 1.3 一行一行讲

| 代码 | 含义 |
|------|------|
| `void start_kernel(void)` | 内核 C 代码的入口（之前是汇编做的早期 CPU 初始化） |
| `local_irq_disable()` | "禁中断"，启动早期还没建好中断处理，乱来要崩 |
| `boot_cpu_init()` | 标记当前 CPU"已上线" |
| `pr_notice("%s", linux_banner)` | **关键**：打印那条 banner |
| `setup_arch(&command_line)` | 体系结构相关的初始化（x86/arm64 等各自的实现） |

`pr_notice` 不是 `printf`，它是**内核版的 printf**，叫 `printk`。区别：

- 不能打印到屏幕的 stdout（启动早期还没文件系统、没 tty）；
- 写到一个**内核环形缓冲区**（ring buffer）；
- 用户态用 `dmesg` 命令读这个缓冲区。

### 1.4 `printk` 的"日志级别"

`pr_notice` 是 `printk(KERN_NOTICE ...)` 的简写。内核日志一共 8 级（数字越小越严重）：

| 宏 | 数字 | 含义 |
|----|------|------|
| `pr_emerg` | 0 | 系统挂了 |
| `pr_alert` | 1 | 必须立即处理 |
| `pr_crit` | 2 | 严重错误 |
| `pr_err` | 3 | 普通错误 |
| `pr_warn` | 4 | 警告 |
| `pr_notice` | 5 | 正常但重要 |
| `pr_info` | 6 | 信息 |
| `pr_debug` | 7 | 调试（默认不打印） |

### 1.5 动手实验

在你的 Linux 上（不需要重新编译内核）：

```bash
# 1. 看启动 banner（第一行就是 start_kernel 里打印的那条）
sudo dmesg | head -1

# 2. 用 printk 等价物：往内核日志写一条
echo "<5>hello from userland" | sudo tee /dev/kmsg
sudo dmesg | tail -1

# 3. 看 8 种级别
for i in 0 1 2 3 4 5 6 7; do
    echo "<$i>level $i message" | sudo tee /dev/kmsg
done
sudo dmesg | tail -8
```

### 1.6 你将看见的"啊哈"

> 原来 `dmesg` 里那一堆 `[    0.000000] Linux version ...` 不是被谁打到屏幕的，
> 是内核自己写到一个"小本本"里、用户态再去翻这个小本本。

---

## 课程 2：`container_of` —— 内核最巧妙的一个宏

> 目标：看懂内核里出现频率最高的一个宏，理解"侵入式数据结构"的精髓。

### 2.1 故事

C 里有一个普通的小问题：

> 我有一个结构体 `struct task { int pid; struct list_head list; ... }`，
> 现在我手里只有 `list` 字段的指针，怎么拿到外层 `struct task` 的指针？

直观答案是"算偏移量"。`container_of` 就是把这个算法**包成一个宏**，让所有人都能复用。

### 2.2 真实代码（本仓库 `include/linux/container_of.h:19`）

```c
#define container_of(ptr, type, member) ({              \
    void *__mptr = (void *)(ptr);                       \
    static_assert(__same_type(*(ptr), ((type *)0)->member) || \
                  __same_type(*(ptr), void),            \
                  "pointer type mismatch in container_of()"); \
    ((type *)(__mptr - offsetof(type, member))); })
```

看起来劝退？拆开看其实只有 3 件事：

1. **抹掉常量性**：先把 `ptr` 转成 `void *`，方便做算术；
2. **类型自检**：用 `static_assert` 在**编译时**确认你传的 `ptr` 类型确实是 `type` 里 `member` 那个字段的类型；
3. **真正的核心**：`__mptr - offsetof(type, member)`。

### 2.3 核心一行画图

假设结构体长这样：

```
struct task {        内存布局：
    int pid;         ┌─────────────────┐  ← 这里才是 struct task 的起点（要返回的）
    char name[16];   │ pid (4 字节)    │
    struct list_head │ name[16]        │
        list;        ├─────────────────┤  ← 这里是 list 的起点（你手里有的）
};                   │ list_head (16B) │
                     └─────────────────┘
```

`offsetof(struct task, list)` 在编译时算出 `list` 字段相对于结构体首地址的**偏移量**（这里是 4 + 16 = 20 字节）。

那么：
```
struct task 的指针 = list 的指针 - 20
```

完事。

### 2.4 自己写一个简化版（不带类型自检）

```c
#include <stddef.h>   // offsetof
#define my_container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

### 2.5 动手实验（用户态 C 程序就能跑）

新建 `container_of_demo.c`：

```c
#include <stdio.h>
#include <stddef.h>

struct task {
    int pid;
    char name[16];
    int age;
};

#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))

int main(void) {
    struct task t = { .pid = 42, .name = "alice", .age = 30 };
    int *age_ptr = &t.age;                       // 假装我只知道这个

    struct task *back = container_of(age_ptr, struct task, age);
    printf("pid=%d name=%s\n", back->pid, back->name);
    return 0;
}
```

编译运行：
```bash
gcc container_of_demo.c -o demo && ./demo
# pid=42 name=alice
```

### 2.6 你将看见的"啊哈"

> 原来内核里那种 "把一个 list_head 挂到结构体里，然后能从 list_head 反查回结构体" 的魔法，
> 就是简单的指针减偏移，没有任何黑魔法。

接下来这就是侵入式链表能成立的基础。

---

## 课程 3：侵入式链表 `list_head`

> 目标：看懂 Linux 内核里**最常用的数据结构**，并能自己用一遍。

### 3.1 什么是"侵入式"链表

**普通**（非侵入式）链表节点（你在 C 课本里看过）：

```c
struct list_node {
    void *data;            // ← 存数据
    struct list_node *next;
};
```

**侵入式**链表，反过来：**节点指针塞到数据里**：

```c
struct task {
    int pid;
    struct list_head list;   // ← 一个数据结构想上链，就嵌一个 list_head
};
```

好处：

- 同一个 `struct task` 可以同时上**好几条链表**（嵌好几个 `list_head` 就行）；
- 链表代码可以做成**完全类型无关**的，所有类型都用同一份；
- 不需要给每个节点单独 `malloc`。

### 3.2 真实代码 1：`struct list_head` 与初始化

```c
struct list_head {
    struct list_head *next, *prev;
};
```

只有两个指针 —— 一个双向**循环**链表。

```c
#define LIST_HEAD_INIT(name) { &(name), &(name) }
#define LIST_HEAD(name) \
    struct list_head name = LIST_HEAD_INIT(name)

static inline void INIT_LIST_HEAD(struct list_head *list)
{
    WRITE_ONCE(list->next, list);
    WRITE_ONCE(list->prev, list);
}
```

空链表 = "自己指向自己"。后续 `list_empty()` 就是看 `head->next == head`。

### 3.3 真实代码 2：插入和删除（本仓库 `include/linux/list.h`）

```c
static inline void __list_add(struct list_head *new,
                              struct list_head *prev,
                              struct list_head *next)
{
    if (!__list_add_valid(new, prev, next))
        return;

    next->prev = new;
    new->next = next;
    new->prev = prev;
    WRITE_ONCE(prev->next, new);
}

static inline void list_add(struct list_head *new, struct list_head *head)
{
    __list_add(new, head, head->next);     // 插到 head 之后 → 表头插入（栈）
}

static inline void list_add_tail(struct list_head *new, struct list_head *head)
{
    __list_add(new, head->prev, head);     // 插到 head 之前 → 表尾插入（队列）
}

static inline void __list_del(struct list_head *prev, struct list_head *next)
{
    next->prev = prev;
    WRITE_ONCE(prev->next, next);
}
```

画图（插入 X 到 A 和 B 之间）：

```
 插入前：    ... ─ A ──→ B ─ ...
                  ←──

 插入后：    ... ─ A ──→ X ──→ B ─ ...
                  ←──    ←──
```

四步赋值正好实现这件事。

### 3.4 真实代码 3：怎么遍历

```c
#define list_entry(ptr, type, member) \
    container_of(ptr, type, member)

#define list_for_each_entry(pos, head, member)                  \
    for (pos = list_first_entry(head, typeof(*pos), member);    \
         !list_entry_is_head(pos, head, member);                \
         pos = list_next_entry(pos, member))
```

注意 `list_entry` 就是 **课程 2 的 `container_of`**！这就是为什么先讲 `container_of`。

### 3.5 真实使用（举几个例子，让你感受多）

打开仓库随便 grep：

```bash
grep -rn "list_for_each_entry" kernel/ | wc -l
```

数千处。整个内核的进程列表、文件描述符列表、网络协议处理链、内存页 LRU、模块列表…… 全部用它。

### 3.6 动手实验（在用户态写一遍）

`list_demo.c`：

```c
#include <stdio.h>
#include <stdlib.h>
#include <stddef.h>

/* 抄一份精简的 list.h —— 内核里那一套，去掉所有装饰 */
struct list_head { struct list_head *next, *prev; };

#define LIST_HEAD_INIT(n) { &(n), &(n) }
#define LIST_HEAD(n) struct list_head n = LIST_HEAD_INIT(n)

static inline void __list_add(struct list_head *nw,
                              struct list_head *p, struct list_head *n) {
    n->prev = nw; nw->next = n; nw->prev = p; p->next = nw;
}
static inline void list_add_tail(struct list_head *nw, struct list_head *h) {
    __list_add(nw, h->prev, h);
}
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
#define list_entry(ptr, type, member) container_of(ptr, type, member)
#define list_for_each_entry(pos, head, member)              \
    for (pos = list_entry((head)->next, typeof(*pos), member); \
         &pos->member != (head);                            \
         pos = list_entry(pos->member.next, typeof(*pos), member))

/* 你自己的"数据" */
struct task { int pid; const char *name; struct list_head list; };

int main(void) {
    LIST_HEAD(all_tasks);
    struct task a = { 1, "init",   {0} };
    struct task b = { 42, "alice", {0} };
    struct task c = { 99, "bob",   {0} };

    list_add_tail(&a.list, &all_tasks);
    list_add_tail(&b.list, &all_tasks);
    list_add_tail(&c.list, &all_tasks);

    struct task *t;
    list_for_each_entry(t, &all_tasks, list)
        printf("pid=%-3d name=%s\n", t->pid, t->name);
    return 0;
}
```

```
$ gcc list_demo.c -o list && ./list
pid=1   name=init
pid=42  name=alice
pid=99  name=bob
```

恭喜，你刚才在 50 行里复刻了 Linux 内核最核心的数据结构。

### 3.7 你将看见的"啊哈"

> 原来 "链表" 在内核里不是被实现了一次，而是**通过 `list_head + container_of` 实现了一次，被所有类型复用**。
> 这是 Linus 当年的得意之作之一。

---

## 课程 4：解剖一个最简单的系统调用 `getpid()`

> 目标：看清楚"用户态 `getpid()` 一路下沉到内核里是哪一行代码"。

### 4.1 故事

你写过：
```c
#include <unistd.h>
int main() { printf("%d\n", getpid()); }
```

`getpid()` 是 libc 的函数，但它真正的返回值由内核给。**内核里这个函数长什么样？**

### 4.2 真实代码（本仓库 `kernel/sys.c:999`）

```c
/**
 * sys_getpid - return the thread group id of the current process
 *
 * Note, despite the name, this returns the tgid not the pid.  ...
 * This is SMP safe as current->tgid does not change.
 */
SYSCALL_DEFINE0(getpid)
{
    return task_tgid_vnr(current);
}
```

就这么短？对，就这么短。

### 4.3 三个关键词

#### ① `SYSCALL_DEFINE0`
- 一个宏，展开后产生 `sys_getpid` 这个函数，**并且**把它注册到系统调用表里；
- 末尾的 `0` 表示有 0 个参数（`SYSCALL_DEFINE1/2/3` 是 1/2/3 个参数）；
- 这套宏的存在是为了统一处理：参数校验、tracing、不同架构的调用约定。

#### ② `current`
- 永远指向"当前正在 CPU 上跑的那个进程"的 `struct task_struct *`；
- 在不同架构上实现不同，但都做一件事：从当前线程的栈/寄存器里反查 `task_struct`；
- 例如 `arch/x86/include/asm/current.h`：`#define current get_current()`。

#### ③ `task_tgid_vnr(current)`
- `tgid`：thread group id —— 一个进程组里所有线程共享的"进程号"；
- `vnr`：**v**irtual **n**umber —— 在当前 **PID namespace** 里看到的编号（容器内的 PID 而不是宿主机看到的真实 PID）；
- 综合起来就是"在当前命名空间里，当前线程所属进程组的进程号"。

### 4.4 完整的"用户态 → 内核"路径

```
   用户进程 C 代码
         getpid();
            │
   libc 的 getpid()                          ← user space
         syscall(SYS_getpid)
            │
   ────── 系统调用陷阱（trap / syscall 指令） ──────
            │
   架构入口（x86_64：entry_SYSCALL_64）        ← kernel space
   保存寄存器 / 切换到内核栈
            │
   按系统调用号查 syscall table
            │
   sys_getpid()      ← 我们刚才看的代码
         return task_tgid_vnr(current);
            │
   架构出口 / 恢复寄存器 / sysret
            │
   返回值在 rax 寄存器里 → 回到 libc → 回到你的 main()
```

### 4.5 动手实验

#### 实验 A：用 `strace` 看 `getpid` 真的发生了一次

```bash
echo 'int main(){return getpid();}' > t.c
echo '#include <unistd.h>' | cat - t.c > t2.c && mv t2.c t.c
gcc t.c -o t
strace -e getpid ./t
# 输出：getpid()                                = 12345
```

#### 实验 B：用 `bpftrace` 看 `sys_getpid` 进内核的瞬间

```bash
sudo bpftrace -e 'kprobe:__x64_sys_getpid { printf("%s called getpid\n", comm); }' &
./t
# bash called getpid
# t called getpid
```

#### 实验 C：直接看自己进程的 task_struct
```bash
ls /proc/self/                  # 内核给每个进程造了一个目录
cat /proc/self/status | head    # 这里的字段大部分来自 task_struct
```

### 4.6 你将看见的"啊哈"

> 原来"用户态函数"和"内核函数"中间，只隔了一个 `syscall` 指令；
> 而 "进程号是多少" 这种听起来很玄的事，本质上就是返回结构体里的一个 int。

---

## 课程 5：写一个 `/dev/null` 那样的字符设备

> 目标：自己写一个内核模块，注册一个 `/dev/mynull`，行为和 `/dev/null` 一样：
> - 读返回 0 字节；
> - 写丢掉，但回报"写成功"。
> 这是入门字符设备驱动的最小例子。

### 5.1 先看真品（本仓库 `drivers/char/mem.c`）

`/dev/null` 在内核里就是两个函数：

```c
static ssize_t read_null(struct file *file, char __user *buf,
                         size_t count, loff_t *ppos)
{
    return 0;                  // 读 0 字节 → 用户读到 EOF
}

static ssize_t write_null(struct file *file, const char __user *buf,
                          size_t count, loff_t *ppos)
{
    return count;              // 谎称"全部写成功"，但什么都不做
}
```

注册到一组 `file_operations`：

```c
static const struct file_operations null_fops = {
    .llseek      = null_lseek,
    .read        = read_null,
    .write       = write_null,
    ...
};
```

`file_operations` 是一张**回调表**：每一类设备只要填好"读/写/打开/关闭"等回调，VFS 就会在对应系统调用发生时调你的函数。

### 5.2 自己写一个 `/dev/mynull`

#### `mynull.c`

```c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/miscdevice.h>
#include <linux/uaccess.h>

static ssize_t mynull_read(struct file *f, char __user *buf,
                           size_t count, loff_t *ppos)
{
    return 0;                  // 永远返回 0：EOF
}

static ssize_t mynull_write(struct file *f, const char __user *buf,
                            size_t count, loff_t *ppos)
{
    return count;              // 假装写成功，啥都不做
}

static const struct file_operations mynull_fops = {
    .owner = THIS_MODULE,
    .read  = mynull_read,
    .write = mynull_write,
    .llseek = no_llseek,
};

static struct miscdevice mynull_dev = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "mynull",          // 自动创建 /dev/mynull
    .fops  = &mynull_fops,
    .mode  = 0666,              // 谁都能读写（仅做演示）
};

static int __init mynull_init(void)
{
    int ret = misc_register(&mynull_dev);
    pr_info("mynull: loaded, ret=%d\n", ret);
    return ret;
}

static void __exit mynull_exit(void)
{
    misc_deregister(&mynull_dev);
    pr_info("mynull: unloaded\n");
}

module_init(mynull_init);
module_exit(mynull_exit);
MODULE_LICENSE("GPL");
MODULE_AUTHOR("you");
MODULE_DESCRIPTION("A toy /dev/null clone");
```

#### `Makefile`

```makefile
obj-m += mynull.o
KDIR ?= /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

### 5.3 编译、加载、玩

```bash
sudo apt install build-essential linux-headers-$(uname -r)   # 装内核头
make
sudo insmod mynull.ko
dmesg | tail -1                               # mynull: loaded, ret=0
ls -l /dev/mynull                             # 系统自动建了这个设备节点
echo hello > /dev/mynull                      # 写：石沉大海
cat /dev/mynull                               # 读：立即 EOF
sudo rmmod mynull
dmesg | tail -1                               # mynull: unloaded
```

### 5.4 这里面发生了什么

1. `misc_register` 把你注册成一个 **misc 字符设备**（主设备号固定为 10，次设备号动态分配）；
2. udev 看见新设备就**自动**在 `/dev/` 下建一个节点 `/dev/mynull`；
3. 用户写 `echo hello > /dev/mynull` 时：
   - shell 调 `open("/dev/mynull", O_WRONLY)`；
   - 内核 VFS 找到对应 inode，inode 里记着 `mynull_fops`；
   - shell 调 `write(fd, "hello\n", 6)`；
   - VFS 调 `mynull_fops.write` → 我们的 `mynull_write` → 返回 6；
   - 用户态认为"成功写了 6 字节"，但内核什么都没干。

### 5.5 升级练习（按难度递增）

1. **改造成"反转设备"**：写进去什么内容，下次读出来是反转后的字符串（要存到 buffer 里）；
2. **增加 `ioctl`**：让用户通过 `ioctl` 清空 buffer；
3. **每个 open 独立 buffer**：用 `f->private_data` 存每个文件句柄自己的状态；
4. **可阻塞读**：buffer 空时 `read` 阻塞，等到有人 `write` 才唤醒（用 `wait_queue_head_t`）；
5. **支持 `epoll`**：实现 `.poll` 回调。

走完这 5 步，你已经入门字符设备驱动开发了。

### 5.6 你将看见的"啊哈"

> 原来 Linux 里的"一切皆文件"不是抽象的口号，是因为**每种设备都注册了 `file_operations`，VFS 替它"翻译"成熟悉的 `read/write/open/close`**。
> 写驱动 = 实现这些回调。

---

## 总结：5 节课你学到了什么

| 课 | 一句话收获 |
|----|------------|
| 1 | 内核日志不打到屏幕，写到环形缓冲区，`dmesg` 去读它 |
| 2 | `container_of` = 指针减偏移，是侵入式数据结构的基石 |
| 3 | 全内核的链表都是同一份 `list_head` 代码 + `container_of` 复用 |
| 4 | 系统调用 = `current` 指针 + 一个普通的 C 函数 |
| 5 | 字符设备 = 一组 `file_operations` 回调 + 一个 `register` 调用 |

### 下一步路线

- 把课程 5 的"升级练习"刷掉至少 3 个；
- 选一个真实子系统看，推荐顺序：
  1. `drivers/char/mem.c`（`/dev/null /zero /full /random`，都是入门好读的实现）
  2. `fs/proc/` 任何一个 proc 文件的实现
  3. `kernel/sched/core.c::schedule()`
  4. `net/ipv4/tcp_input.c::tcp_rcv_established`
- 配合主文档 `LEARN-LINUX-zh_CN.md` 的阶段 5、6 系统推进。

### 仓库里对应的源码地址

| 课 | 文件 | 关键行 |
|----|------|--------|
| 1 | `init/main.c` | 1017 起：`start_kernel` |
| 2 | `include/linux/container_of.h` | 19 起 |
| 3 | `include/linux/list.h` | 43、154、175、189、818 |
| 4 | `kernel/sys.c` | 999 起：`SYSCALL_DEFINE0(getpid)` |
| 5 | `drivers/char/mem.c` | 415、421（`read_null/write_null`）、660（`null_fops`） |

---

> 学内核不是难，是路径不清。
> 这 5 节是路径里"最容易被点亮的几个灯泡"，请按顺序走一遍，
> 你会发现内核源码并没有想象中那么吓人。
