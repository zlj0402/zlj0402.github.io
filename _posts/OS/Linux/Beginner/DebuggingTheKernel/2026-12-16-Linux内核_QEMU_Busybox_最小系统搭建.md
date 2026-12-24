---
title: "Linux 内核 + QEMU + busybox 最小系统搭建 & GDB 联调"
date: 2026-12-16 10:00:00 +0800
categories: [LinuxKernel, KernelBeginner]
tag: [LinuxKernel, KernelBeginner]
permalink: /posts/OS/Linux/Beginner/DebuggingTheKernel/最小系统搭建
---

* TOC
{:toc}

---

路径约定（命令里的 `~` 均指 `/home/zlj`）：

| 内容 | 路径 |
| --- | --- |
| 内核源码 | `/home/zlj/Codes/lk/linux-5.15.99` |
| 内核构建输出目录 | `/home/zlj/build/linux-5.15.99` |
| initramfs 工作目录 | `/home/zlj/vm/initramfs` |

---

## 1. 安装依赖

```bash
sudo apt update
sudo apt install -y \
  build-essential libncurses-dev bison flex libssl-dev libelf-dev \
  git bc dwarves zstd libdw-dev \
  qemu-system-x86 gdb busybox-static cpio
```

确认工具齐全：

```bash
which busybox cpio qemu-system-x86_64 gdb
```


## 2. 获取并编译内核

> 内核代码获取，参考 [编译 & 更换 Linux 内核 -- 第 1 部分](/posts/OS/Linux/Beginner/CompilingTheKernel#1-获取内核源码)；
{: .prompt-info}
> 建议出树构建，参考 [编译 & 更换 Linux 内核 -- 5.4 节](/posts/OS/Linux/Beginner/CompilingTheKernel#54-低配云服务器出树构建与调试ebpf-版编译)；
{: .prompt-info}

```bash
cd /home/zlj/Codes/lk
tar xvf linux-5.15.99.tar.xz
cd linux-5.15.99
# .config 文件会生成在 /home/zlj/build/linux-5.15.99 目录下
make O=~/build/linux-5.15.99 defconfig

# 全量调试信息 + BTF + eBPF + ftrace 配置
# 注意：DEBUG_INFO_BTF 依赖 !DEBUG_INFO_REDUCED，所以 REDUCED 必须关
./scripts/config --file ~/build/linux-5.15.99/.config \
  -d DEBUG_INFO_REDUCED \
  -e DEBUG_KERNEL -e DEBUG_INFO -e GDB_SCRIPTS \
  -e DEBUG_INFO_BTF -e DEBUG_INFO_BTF_MODULES \
  -e BPF_SYSCALL -e BPF_JIT -e BPF_EVENTS \
  -e FUNCTION_TRACER -e FUNCTION_GRAPH_TRACER -e FTRACE_SYSCALLS
# ./scripts/config --file ... -e/-d ... 直接改了 .config 文本，绕过了 Kconfig 的依赖校验
# 以修改后的 .config 为基础，保留有效项、重新解析依赖，不交互
make O=~/build/linux-5.15.99 olddefconfig

# 确认配置生效（REDUCED 应显示 is not set）
grep -E '^CONFIG_(DEBUG_INFO|DEBUG_INFO_BTF|GDB_SCRIPTS|BPF_SYSCALL|BPF_JIT|BPF_EVENTS|FUNCTION_TRACER|FUNCTION_GRAPH_TRACER|FTRACE_SYSCALLS)' ~/build/linux-5.15.99/.config
grep 'DEBUG_INFO_REDUCED' ~/build/linux-5.15.99/.config

# 2 GiB 内存下 -j1 最稳；机器空闲、swap 充足时可试 -j2
nice -n 10 make O=~/build/linux-5.15.99 -j1 bzImage
nice -n 10 make O=~/build/linux-5.15.99 -j1 modules   # 需要模块实验时
```

如果你的源码是用 git 获取的，把 `tar` 那步换成对应的 `git clone` 即可，后面的步骤不变。

产物：

- `/home/zlj/build/linux-5.15.99/arch/x86/boot/bzImage`：QEMU 启动用。
  - `bzImage`（big zImage）是 x86 的压缩内核镜像，主体 gzip 压缩、启动时自解压，`qemu-system-x86_64 -kernel` 可直接加载它，无需 GRUB
- `/home/zlj/build/linux-5.15.99/vmlinux`：GDB 用。
  - `vmlinux` 是未压缩的 ELF 格式内核镜像，包含符号表和调试信息，GDB 可直接加载它，无需 `System.map`

## 3. 制作 initramfs

### 3.1 准备 initramfs 目录结构

```bash
VM=~/vm
ROOT=$VM/initramfs
IMG=$VM/initramfs.cpio.gz

mkdir -p "$VM"
rm -rf "$ROOT"
mkdir -p "$ROOT"/{bin,proc,sys,dev,root}
```
+ `bin/`：存放 3.2 节 拷进来的 busybox 及各命令软链接，init 里的 PATH 会指向它。
+ `root/`：作为 `HOME=/root` 的家目录，交互 shell 里 `~` 展开、`cd ~` 会用到。
+ `proc/`、`sys/`、`dev/`：作为[挂载](#51-挂载概念)点。[内核启动 initramfs 时](#52-内核启动-initramfs)不会自动挂载 proc/sysfs/devtmpfs，需要 init 脚本自己 mount，而 mount 的目标目录必须预先存在，否则挂载失败。
+ 后续 init 脚本中 `mkdir -p /dev/pts` 是在 /dev 挂上 devtmpfs 之后才建的（挂上后 /dev 看到的是 devtmpfs 的内容，原目录被遮住），所以不在这里创建。

### 3.2 拷贝 busybox 并创建软链接

```bash
cp /usr/bin/busybox "$ROOT/bin/busybox"

for a in $(/usr/bin/busybox --list); do
  [ "$a" = busybox ] && continue
  ln -sf busybox "$ROOT/bin/$a"
done
```
> `ln -s` 创建软链接，`-f` 强制覆盖已存在的同名文件。
> ```bash
> ln -s <目标文件或目录> <符号链接名称>
> ```
> 符号链接是一种特殊类型的文件，它包含指向另一个文件或目录的**引用**。

+ 所以 `ln -sf busybox "$ROOT/bin/$a"` 的意思是：在 `$ROOT/bin/` 下创建一个名为 `$a` 的符号链接，指向 `busybox` 可执行文件。
+ 循环的效果是：在 `$ROOT/bin/` 下创建一堆软链接，名字就是 busybox 支持的命令名（如 `ls`、`cat`、`echo` 等），都指向同一个 `busybox` 二进制。
+ 这样，当你<span style="text-decoration: underline; text-decoration-color: red;">在 initramfs 中</span>运行 `$a` 命令时，实际上会调用 `busybox`，并根据 `$a` 的名称执行相应的功能。

<details markdown="1">
<summary>📖 为什么说 "在 initramfs 中"，而不是说 "在新启动的最小系统中"</summary>
因为这套最小系统最终就是以 initramfs 作为根文件系统在运行，没有切换根：

  + 普通发行版的 `initramfs` 只是临时环境：先解包、加载驱动、挂上磁盘上的 `ext4`，再 `switch_root / pivot_root` 切到真实根，之后 `initramfs` 就被卸载了。
  + 你的 QEMU 系统没有磁盘根，启动参数也没有 `root=`，`/init` 也不做 `switch_root`。`rootfs` 解包出来的那棵内存目录树就是最终的 `/`。
  + 所以“在 `initramfs` 中运行”和“在新启动的最小系统中运行”指的是同一个环境：`initramfs` 就是它的根文件系统（整个运行环境）。

因此，下文说“在 `initramfs` 中运行”，指的就是在启动后的最小系统（根文件系统就是 `initramfs`）里运行。
</details>

<details markdown="1">
<summary>📖 `/bin` 目录下明明都是指向 `busybox` 的软链接，为什么能执行名称对应的功能</summary>
因为 BusyBox 是**多调用二进制（multi-call binary）**：一个 ELF 可执行文件里编译进了几十上百个小程序（applet），靠 `argv[0]`（**调用时的程序名**）决定运行哪个。

流程大致是：

  1. 执行 `/bin/ls` 时，内核发现它是软链接，解析后加载的是 `busybox` 这个 ELF 文件。
  2. 但传给程序的 `argv[0]` 是调用时使用的路径/名字（这里是 `ls` 或 `/bin/ls`），不是软链接的目标名 `busybox`。
  3. busybox 的 `main()` 取 `basename(argv[0])` 得到 `"ls"`，在内置的 applet 表里查找同名项，找到后调用对应的 `ls_main()`。
  4. 如果是以 `busybox` 这个名字启动的，则把 `argv[1]` 当作子命令名，比如 `busybox ls`。

```
/bin/ls  -> busybox    (argv[0] = "ls")   → busybox 查表 → 运行 ls 的实现
/bin/cat -> busybox    (argv[0] = "cat")  → busybox 查表 → 运行 cat 的实现
busybox ls              (argv[0] = "busybox", argv[1] = "ls") → busybox 查表 → 运行 ls 的实现
```
所以：

  + `/bin/` 下不是每个命令一份独立程序，而是一份 busybox + 一堆软链接，节省空间。
  + 决定功能的不是“可执行文件叫什么”（它永远叫 busybox），而是“以什么名字被调用”。
  + 你把 busybox 复制成 `/bin/foo` 再执行，它会报 `foo: applet not found`，因为表里没有 `foo`；只有 `busybox --list` 里列出的名字才能这样用。
  + 软链接本身只是几字节的路径文本，不复制二进制内容；`ls -l /bin` 可以看到一堆 `xxx -> busybox`。
</details>

<details markdown="1">
<summary>📖 `[ "$a" = busybox ] && continue` 为什么要跳过 busybox</summary>

`busybox --list` 的输出**包含 `busybox` 自己**（它是内置的一个 applet）。如果去掉这行判断，循环会执行：

```bash
ln -sf busybox "$ROOT/bin/busybox"
```

此时 `$ROOT/bin/busybox` 是前面刚拷进去的**普通文件**，而 `ln -f` 会先删掉它，再创建一个指向自身的软链接：

```
/bin/busybox -> busybox
```

这个软链接解析后还是它自己，形成循环（`ELOOP: Too many levels of symbolic links`），导致：

- 真正的 busybox 二进制被删掉了；
- 所有 `xxx -> busybox` 的命令全部失效，因为目标变成了死循环链接。

所以 `[ "$a" = busybox ] && continue` 的作用就是跳过 `busybox` 这个名字，保留 `cp` 拷进来的真二进制文件。等价写法比如：

```bash
busybox --list | grep -vx busybox | while read -r a; do
  ln -sf busybox "$ROOT/bin/$a"
done
```

顺便注意，清单里还会有 `[`、`[[` 这类特殊命令名，用软链接创建没问题，因为 `"$ROOT/bin/$a"` 有引号，不会被 shell 当成通配符或语法。
</details>

### 3.3 写 init 脚本

总步骤：

```bash
cat > "$ROOT/init" <<'EOF'
#!/bin/sh
# 基础环境
export PATH=/sbin:/usr/sbin:/bin:/usr/bin
export HOME=/root

# 伪文件系统（initramfs 下内核不会自动挂，必须自己挂）
mount -t proc     proc     /proc
mount -t sysfs    sysfs    /sys
mount -t devtmpfs devtmpfs /dev

# pty（串口 shell 不强制需要，但一些工具/伪终端会用到）
mkdir -p /dev/pts
mount -t devpts devpts /dev/pts 2>/dev/null

# 调试接口；/sys/kernel/debug 和 /sys/kernel/tracing 这两个挂载点
# 是内核通过 sysfs_create_mount_point 建好的，不需要 mkdir
mount -t debugfs none /sys/kernel/debug 2>/dev/null
mount -t tracefs none /sys/kernel/tracing 2>/dev/null

# eBPF 实验用（内核已开 BPF_SYSCALL，/sys/fs/bpf 也是内核建好的挂载点）
mount -t bpf bpf /sys/fs/bpf 2>/dev/null

# 可写临时目录（rootfs 本身就是内存文件系统，本配置下为 tmpfs）
mkdir -p /tmp

echo "initramfs ready: $(uname -r)"
echo "tracing: /sys/kernel/tracing 或 /sys/kernel/debug/tracing"

# 给交互 shell 控制终端 + job control（PID 1 不是 session leader，先 setsid）
/bin/busybox setsid /bin/busybox cttyhack /bin/sh

# 交互 shell 退出后正常关机，避免内核 panic
echo "shell exited, powering off"
/bin/busybox poweroff -f
EOF

(cd "$ROOT" && find . -print0 | cpio --null -o --format=newc 2>/dev/null | gzip -9) > "$IMG"
ls -lh "$IMG"
```

重新修改 init 文件的话，记得重新打包：

```bash
(cd ~/vm/initramfs && find . -print0 | cpio --null -o --format=newc 2>/dev/null | gzip -9) > ~/vm/initramfs.cpio.gz
```

#### 3.3.1 基础环境
```bash
#!/bin/sh
export PATH=/sbin:/usr/sbin:/bin:/usr/bin
export HOME=/root
```
+ `PATH`：指定命令搜索路径，init 脚本里用到的命令（如 `mount`、`mkdir`、`echo` 等）都是 busybox 提供的，位于 `/bin`，所以 PATH 至少要包含 `/bin`
+ `HOME`：指定当前用户的家目录，交互 shell 里 `~` 展开、`cd ~` 等会用到。3.1 节已经在 initramfs 里创建了 `root/` 目录，这里设为 `/root`（目录不存在的话 `cd ~` 会失败）。
+ `#!/bin/sh`：指定解释器为 `/bin/sh`，在 busybox 下就是 busybox 自带的 ash。

#### 3.3.2 挂载伪文件系统
```bash
# 伪文件系统（initramfs 下内核不会自动挂，必须自己挂）
mount -t proc     proc     /proc
mount -t sysfs    sysfs    /sys
mount -t devtmpfs devtmpfs /dev

# pty（串口 shell 不强制需要，但一些工具/伪终端会用到）
mkdir -p /dev/pts
mount -t devpts devpts /dev/pts 2>/dev/null

# 调试接口；/sys/kernel/debug 和 /sys/kernel/tracing 这两个挂载点
# 是内核通过 sysfs_create_mount_point 建好的，不需要 mkdir
mount -t debugfs none /sys/kernel/debug 2>/dev/null
mount -t tracefs none /sys/kernel/tracing 2>/dev/null

# eBPF 实验用（内核已开 BPF_SYSCALL，/sys/fs/bpf 也是内核建好的挂载点）
mount -t bpf bpf /sys/fs/bpf 2>/dev/null
```

##### 3.3.2.1 mount 命令做了什么

`mount` 命令的参数含义及内核处理流程见 [5.1 挂载概念](#51-挂载概念)。

##### 3.3.2.2 /proc /sys /dev 是三个“虚拟目录节点”吗？

更准确的描述是：

- 它们首先是 **rootfs 里预先创建好的三个普通空目录**（来自于 initramfs 镜像里 `mkdir -p "$ROOT"/{bin,proc,sys,dev,root}`），存在于内存文件系统 rootfs 的目录树里，是普通的目录 inode/dentry。
- 挂载前它们里面是空的，本身不“虚拟”；
- 挂载后它们成为**挂载点**：路径 `/proc` 指向的不再是 rootfs 里那个目录的内容，而是 procfs 实例的根目录。所谓“虚拟”“动态”指的是挂在它们上面的文件系统内容由内核生成/维护，不是挂载点目录本身。

路径解析如何切换到新文件系统、原目录为什么被“遮住”，见 [5.1 挂载概念](#51-挂载概念)。

#### 3.3.3 交互 shell 与控制终端
```bash
# 给交互 shell 控制终端 + job control（PID 1 不是 session leader，先 setsid）
/bin/busybox setsid /bin/busybox cttyhack /bin/sh

# 交互 shell 退出后正常关机，避免内核 panic
echo "shell exited, powering off"
/bin/busybox poweroff -f
```

- `setsid ... cttyhack /bin/sh`：`setsid` 新建会话让子进程成为 session leader；`cttyhack` 打开串口控制台并将其设为控制终端，再 exec `/bin/sh`。效果是 shell 拥有控制终端，Ctrl+C、Ctrl+Z、前后台等 job control 正常工作。
- `echo` + `poweroff -f`：交互 shell 退出后由 PID 1 主动关机。若 PID 1 直接退出，内核会 panic（`Attempted to kill init!`），所以这里用 `poweroff -f` 正常结束。

### 3.4 打包 initramfs

```bash
(cd "$ROOT" && find . -print0 | cpio --null -o --format=newc 2>/dev/null | gzip -9) > "$IMG"
ls -lh "$IMG"
```

- `(cd "$ROOT" && ...)`：在子 shell 内进入根目录，归档路径为 `./init` 等相对路径，且不影响当前目录。
- `find . -print0`：递归列出全部目录/文件/软链接，NUL 分隔文件名。
- `cpio --null -o --format=newc`：读 NUL 分隔的列表，打成内核支持的 newc 格式 cpio 归档（保留权限、属主、软链接等）；`2>/dev/null` 丢弃统计信息。
- `gzip -9` + `> "$IMG"`：最大压缩后写入 `~/vm/initramfs.cpio.gz`，内核解包时自动识别 gzip 并解压。

## 4. 启动 QEMU | GDB 联调

### 4.1 启动 QEMU

+ 一般启动，不调试：
  ```bash
  qemu-system-x86_64 \
    -m 512 -smp 2 -nographic -nic none \
    -kernel ~/build/linux-5.15.99/arch/x86/boot/bzImage \
    -initrd ~/vm/initramfs.cpio.gz \
    -append "console=ttyS0 rdinit=/init nokaslr"
  ```
  看到 `/ #` 提示符就成功了。

### 4.2 启动 QEMU + GDB 调试

#### 4.2.1 GDB 联调前的配置检查

```bash
grep -E '^#? ?CONFIG_(DEBUG_INFO|DEBUG_INFO_REDUCED|GDB_SCRIPTS|RANDOMIZE_BASE)(=| is not set)' \
  ~/build/linux-5.15.99/.config
```

需要的状态：

```
CONFIG_DEBUG_INFO=y
# CONFIG_DEBUG_INFO_REDUCED is not set
CONFIG_GDB_SCRIPTS=y
# CONFIG_RANDOMIZE_BASE is not set
```

- `DEBUG_INFO=y`：完整调试信息；同时确认 `DEBUG_INFO_REDUCED` 未开启，否则调试信息会被裁剪。
- `GDB_SCRIPTS=y`：提供 `lx-*` 等 GDB 辅助脚本（普通断点只依赖 `DEBUG_INFO`）。
- `RANDOMIZE_BASE` 关闭或启动参数带 `nokaslr` 二者之一即可，否则内核运行地址与 `vmlinux` 符号地址对不上。

不满足的话，按 [2. 获取并编译内核](#2-获取并编译内核) 重新配置、编译。

#### 4.2.2 GDB 调试

+ 带 GDB 调试：
  + 终端 1：启动 QEMU，CPU 暂停，等待 GDB attach
     ```bash
     qemu-system-x86_64 \
       -m 512 -smp 2 -nographic -nic none \
       -kernel ~/build/linux-5.15.99/arch/x86/boot/bzImage \
       -initrd ~/vm/initramfs.cpio.gz \
       -append "console=ttyS0 rdinit=/init nokaslr" \
       -s -S
     ```
     + `-s`：在 TCP 1234 端口上监听 GDB 连接
     + `-S`：启动后暂停 CPU，等待 GDB attach

     执行后屏幕上没有任何输出是正常的，QEMU 正停在第一条指令前等你。

  + 终端 2：GDB attach
     ```bash
     gdb ~/build/linux-5.15.99/vmlinux
     (gdb) target remote :1234
     (gdb) break start_kernel
     (gdb) continue
     ```
     GDB 加载 `vmlinux` 时留意开头的输出：

     - `Reading symbols from vmlinux...` 说明带调试信息
     - `(No debugging symbols found in vmlinux)` 说明 `DEBUG_INFO` 没生效，或者改完配置后没有重新编译

     命中后会看到类似：

     ```
     Breakpoint 1, start_kernel () at init/main.c:936
     936	{
     ```

     想停在其它位置，把 `break start_kernel` 换成如 `break kernel_init` 即可。

## 5. 理解搭建过程做了什么

### 5.1 挂载概念
Linux 给用户只呈现**一棵统一的目录树**（这是 VFS，虚拟文件系统层做的抽象）。但每个具体文件系统（ext4 分区、tmpfs、proc、sysfs……）各自是一棵独立的树。**挂载（mount）就是把另一棵树的根，接到当前目录树的某个目录上**。

`mount` 命令的基本语法：

```sh
mount -t <文件系统类型> <源设备/名字> <挂载点目录>
           ▲                 ▲             ▲
     proc/sysfs...    对伪文件系统    rootfs 里已存在的目录
```

`init` 脚本里的三行命令做的就是这件事：

```sh
mount -t proc     proc     /proc
mount -t sysfs    sysfs    /sys
mount -t devtmpfs devtmpfs /dev
```

BusyBox 的 `mount` 核心只有一步：解析参数后调用内核的 `mount(2)` 系统调用。以第一行为例，大致等价于：

```c
mount("proc", "/proc", "proc", 0, NULL);
```

`mount(2)` 的前三个参数依次是**源设备/名字**、**挂载点**、**文件系统类型**。其中 `<源设备/名字>` 对 proc/sysfs/devtmpfs 这类伪文件系统没有实际设备含义，只是一个标签（写 `proc` 是习惯写法，写 `none` 通常也行，内核不会去打开这个“设备”）；真正决定挂上哪个文件系统的是 `-t` 指定的文件系统类型。

三行命令分别挂载的文件系统及效果：

| 命令 | 文件系统类型 | 挂载点 | 挂载后看到什么 |
|---|---|---|---|
| `mount -t proc proc /proc` | procfs | `/proc` | 进程、内核参数等虚拟文件，如 `/proc/cpuinfo`、`/proc/<pid>/status`，读时内核实时生成 |
| `mount -t sysfs sysfs /sys` | sysfs | `/sys` | 设备模型树，如 `/sys/class/...`、`/sys/kernel/...` |
| `mount -t devtmpfs devtmpfs /dev` | devtmpfs | `/dev` | 设备节点 `/dev/console`、`/dev/null`、`/dev/ttyS0` 等，内核注册设备时自动增删 |

内核在 `mount(2)` 里完成的处理大致是：

1. 根据 `文件系统类型` 找到注册的 `file_system_type`（如 `proc_fs_type`、`sysfs_fs_type`、`devtmpfs_fs_type`）；
2. 调用它的 `init_fs_context()` 建立 `fs_context`，再由 `vfs_get_tree()` 调用 `fs_context` 的 `get_tree()`（如 `proc_get_tree()`）创建**文件系统实例**：分配 `super_block`，生成该文件系统的根 inode/dentry；
3. 查找挂载点目录（必须有，否则 `ENOENT`），要求它是个目录，否则 `ENOTDIR`；
4. 创建一个 `vfsmount`，把实例的根接到挂载点上；
5. 之后<span style="text-decoration: underline; text-decoration-color: red;">路径解析走到这个目录时，VFS 会转入新文件系统的树；rootfs 里原目录的内容被遮住</span>。
   <details markdown="1">
   <summary>📖 "路径解析... 原目录内容被遮住"怎么理解</summary>
   意思是：**挂载不是复制文件进去，而是加了一个“换乘点”**。rootfs 里的 `/proc` 目录本身没变，只是路径解析走到它时会切换到 procfs 那棵树。

   <u>**路径解析过程**</u>

   假设现在执行 `cat /proc/cpuinfo`，VFS 会按路径逐段查找：

   1. 从根 `/` 开始——这是 rootfs 的根目录；
   2. 找 `proc` 这一段——在 rootfs 目录树里找到 `/proc` 这个目录；
   3. 发现这个目录上**挂了东西**（有个 `vfsmount` 指向 procfs 实例的根），于是 VFS 把当前位置从“rootfs 的 /proc 目录”切换到“procfs 的根目录”；
   4. 继续找 `cpuinfo`——这次是在 procfs 的目录树里找，procfs 的文件系统实现把它动态生成出来返回。
   ```
   rootfs 目录树                         procfs 实例
   /                                      /
   ├── bin/                               ├── cpuinfo       ← 实际取这里的数据
   ├── proc/  ←── 挂载点 ───vfsmount──→   ├── meminfo
   ├── sys/                               ├── self/
   └── dev/                               └── ...
   ```

    <u>**“被遮住”是什么意思**</u>

   - `/proc` 这个目录在 rootfs 里依然是空的（甚至假设挂了之前里面放了东西），但挂载之后：
   - 通过路径 `/proc` 访问它时，VFS 第 3 步已经切换走了，看到的是 procfs 的根目录内容，**看不到 rootfs 原来的那个空目录**；
   - 原目录并没有被删除，只是“被盖住了”；执行 `umount /proc` 撤掉挂载后，又能看到 rootfs 里原来那个空目录及其内容；
   - 如果在同一个 `/proc` 上再 `mount` 一次别的文件系统，会把 procfs 也盖住（叫 overmount / 叠加挂载），同理 `umount` 一层层揭开。

   <u>**类比**</u>

   就像把另一本书（procfs）垫在翻开的书页（rootfs 的 `/proc` 目录）上面：你翻到那一页读到的都是上面的书，底下那页还在，只是看不见。VFS 的挂载机制就是在目录树上登记这种“这里换一本书”的关系，路径解析经过时自动切换。
   </details>


总结一下：`mount(2)` 为 proc/sysfs/devtmpfs 各创建一个文件系统实例（`super_block` + 根目录），再通过 `vfsmount` 把它挂到 rootfs 上对应的 `/proc`、`/sys`、`/dev` 目录；这三个目录里原有的内容不会被删除，只是被盖住看不见。

### 5.2 内核启动 initramfs
这一节说明内核的 **initramfs 启动流程**：
1. 内核早期创建空 rootfs 作为 `/`；
  > rootfs 是基于内存（ramfs 或 tmpfs）的文件系统实例，不是磁盘分区，也不是 VFS（虚拟文件系统层）；
2. `populate_rootfs()` → `unpack_to_rootfs()` 把 initramfs 镜像（内建或 QEMU `-initrd` 传入的）解压进 rootfs；
3. `kernel_init` 发现根文件系统里有 `/init`，直接 `exec /init`，进入用户态。

这个流程里 kernel 不会自动挂载 proc/sysfs/devtmpfs —— 准确地说：
   + 解包阶段 `unpack_to_rootfs()` 只创建文件和目录，本身不涉及任何挂载；
   + 直到第 3 步 `/init` 运行，由脚本里的 `mount -t proc/sysfs/devtmpfs ...` 显式挂载。
   > proc/sysfs/devtmpfs 是三个伪文件系统（pseudo filesystem）——没有磁盘后端，内容由内核动态生成。

之所以用 "启动 initramfs" 来描述，而不是用 "解压 initramfs 镜像"，是因为内核还有另一条启动路径：如果 initramfs 里没有 `/init`，内核会走 prepare_namespace() 去挂载 `root=` 指定的真实根文件系统；在这条路径上，如果开了 `CONFIG_DEVTMPFS_MOUNT`，内核会自动把 devtmpfs 挂到 `/dev`。所以 "内核不会自动挂载" 是针对 initramfs 的 `/init` 启动路径说的。

## 6. 其他补充

### 6.1 GDB 辅助函数失效

GDB 进入调试后，`$lx_current()` 等辅助函数不可用：
```bash
(gdb) target remote :1234
Remote debugging using :1234
0x000000000000fff0 in exception_stacks ()
(gdb) break kernel_init
Breakpoint 1 at 0xffffffff81cc7e60: file /home/zlj/Codes/lk/linux-5.15.99/init/main.c, line 1502.
(gdb) c
Continuing.

Thread 1 hit Breakpoint 1, kernel_init (unused=0x0 <fixed_percpu_data>) at /home/zlj/Codes/lk/linux-5.15.99/init/main.c:1502
1502    {
(gdb) p $lx_current()
$1 = void
```
> 注意：`$lx_current` 是 GDB 函数，调用必须带括号，即 `$lx_current()`（可加字段，如 `$lx_current().pid`）。
> `$lx_current()` 由内核 GDB 脚本（`scripts/gdb/linux/tasks.py`）提供，返回当前 CPU 上正在运行的进程的 `struct task_struct`（内核进程描述符，本质是 `current` / `current_task` 这个 per-CPU 变量指向的结构体）。

输出 `void` 的原因是脚本没有加载，GDB 启动时其实已经给出了警告：

```text
Reading symbols from /home/zlj/build/linux-5.15.99/vmlinux...
warning: File "/home/zlj/Codes/lk/linux-5.15.99/scripts/gdb/vmlinux-gdb.py" auto-loading has been declined by your `auto-load safe-path' set to "$debugdir:$datadir/auto-load".
To enable execution of this file add
        add-auto-load-safe-path /home/zlj/Codes/lk/linux-5.15.99/scripts/gdb/vmlinux-gdb.py
--Type <RET> for more, q to quit, c to continue without paging--c
line to your configuration file "/home/zlj/.config/gdb/gdbinit".
To completely disable this security protection add
        set auto-load safe-path /
line to your configuration file "/home/zlj/.config/gdb/gdbinit".
For more information about this security protection see the
"Auto-loading safe path" section in the GDB manual.  E.g., run from the shell:
        info "(gdb)Auto-loading safe path"
```

+ 方式 1：写入 `gdbinit`，持久生效

  1. 创建配置目录并编辑（不需要 `sudo`）：
     ```bash
     mkdir -p ~/.config/gdb
     vim ~/.config/gdb/gdbinit
     ```
  2. 写入：
     ```text
     add-auto-load-safe-path /home/zlj/Codes/lk/linux-5.15.99/scripts/gdb/vmlinux-gdb.py
     ```
  3. 重新运行 `gdb ~/build/linux-5.15.99/vmlinux`：启动时不再出现 `auto-loading has been declined` 警告；
     `p $lx_current` 显示 `<internal function lx_current>` 就说明加载成功。
     以后每次启动 GDB 都会自动加载，不用手动 `source`。

+ 方式 2：当前 GDB 会话手动 `source`，一次性生效

  ```text
  (gdb) source /home/zlj/build/linux-5.15.99/vmlinux-gdb.py
  (gdb) p $lx_current
  $1 = <internal function lx_current>
  (gdb) p $lx_current().comm
  $2 = "swapper/0"
  ```
  - 只对当前 GDB 会话有效，重新启动 GDB 后需要再次 `source`。
  - 必须 `source` 构建目录下的 `~/build/linux-5.15.99/vmlinux-gdb.py`（指向源码脚本的软链接）：脚本按自身目录拼出 `scripts/gdb` 加入 `sys.path`，直接 `source` 源码目录的 `scripts/gdb/vmlinux-gdb.py` 会报 `ModuleNotFoundError: No module named 'linux'`。

加载成功的验证：`p $lx_current` 从 `void` 变成 `<internal function lx_current>`；`$lx_current()` 取字段如 `p $lx_current().comm`；`help lx-ps` 能显示 `Dump Linux tasks.` 也可验证。

### 6.2 GDB 调试命令与辅助函数速查

#### 6.2.1 GDB 调试命令 / 函数

##### 6.2.1.1 连接

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `target remote :1234` | 连接 QEMU 的 gdbstub | QEMU 需带 `-s -S` 启动；连上后一般显示 `0x...fff0 in ?? ()` |

##### 6.2.1.2 断点

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `break` / `b` | 下断点 | `break start_kernel`、`b do_one_initcall` |
| `hbreak` | 硬件断点 | `hbreak start_kernel`；软件断点不命中时改用 |
| `tbreak <function>` | 一次性断点 | 命中一次后自动删除 |
| `info breakpoints` | 查看断点列表 | 配合 `delete` 使用 |
| `delete 1` | 删除 1 号断点 | `delete <kernel_execve 的断点号>` |

##### 6.2.1.3 执行

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `continue` / `c` | 继续运行 | 到下一个断点或正常启动 |
| `next` / `n` | 单步，不进函数 | 在 `ret = fn();` 这行按 `n` 会整段执行 `fn()` |
| `step` / `s` | 单步，进入函数 | 想进入 `fn()` 内部用 `s` |
| `finish` | 跑到当前函数返回 | 并显示返回值 |
| `until` | 跑完当前循环 | `until`；或 `until 1306` 跑到指定行 |
| `Ctrl-C` | 让运行中的 guest 停下来 | 停在哪取决于当时哪个 CPU 在跑 |

##### 6.2.1.4 调用栈

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `bt` / `backtrace` | 打印调用栈 | `bt` 全部帧 |
| `bt 5` | 只打印最内层 5 个帧 | `bt -5` 打印最外层 5 个帧；#0 当前函数，#1 调用者 |
| `frame 1` | 切换到 1 号栈帧 | 查看调用者上下文 |

##### 6.2.1.5 源码

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `list` | 看当前源码 | `(gdb) list` |
| `layout src` | 打开 TUI 源码窗口 | 退出用 `Ctrl-X` 再 `A` 或 `tui disable`；花屏按 `Ctrl-L` |
| `layout asm` / `regs` / `split` / `next` / `prev` | 切换 TUI 布局 | `layout asm`、`layout regs`、`layout split` 等 |

##### 6.2.1.6 寄存器

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `info registers rip` | 查看寄存器 | `info registers rip`（RIP）或任意寄存器名 |

##### 6.2.1.7 符号

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `info symbol fn` | 解析 `fn` 这个函数指针的值 | `info symbol fn` |
| `info symbol $pc` | 查看当前 PC 落在哪个符号 + 偏移 | 偏移为 0 时 GDB 省略 `+ 0` |

##### 6.2.1.8 反汇编

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `disassemble fn` | 反汇编函数 | `disassemble fn` |
| `x/10i fn` / `x/10i $pc` / `x/i $pc` | 看指令 | `x/10i fn`、`x/10i $pc`、`x/i $pc` |

##### 6.2.1.9 变量

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `print <变量>` / `p` | 打印变量 | `p init_filename`；优化后可能显示 `<optimized out>` |
| `ptype <变量>` | 查看类型定义 | `ptype <变量>` |
| `info args` | 查看当前函数参数 | 局部变量被优化时可替代 `p 变量` |

##### 6.2.1.10 内存

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `x/[数量][格式][单位] 地址` | 查看内存 | 格式：`s` 字符串、`i` 指令、`x` 十六进制、`d` 十进制、`c` 字符、`a` 地址；单位：`b` 字节、`h` 2 字节、`w` 4 字节、`g` 8 字节 |
| `x/s $rdi` | 把 RDI 当 char* 打印字符串 | 函数入口处看第 1 个参数，如 `"/init"`、`"/sbin/modprobe"` |
| `x/16xb $rsp` / `x/4gx $rsp` | 看栈顶内存 | 16 个字节 / 4 个 8 字节，十六进制 |
| `x/wd &var` | 按 4 字节有符号十进制显示 | `x/wd &var` |
| `p (char *)$rdi` | 把寄存器值当 `char *` 打印 | 与 `x/s $rdi` 等价看字符串 |

##### 6.2.1.11 交互

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| 直接回车 | 重复上一条命令 | `(gdb) ` 下空回车 |
| `set pagination off` | 关闭分页 | 防止 `lx-ps` / `lx-dmesg` 输出出现分页提示 |

##### 6.2.1.12 日志

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `set logging file <file>` / `set logging enabled on` / `set logging enabled off` | 把 GDB 输出存文件 | `set logging file /tmp/gdb-dmesg.log`；`set logging enabled on`；执行命令；`set logging enabled off` |

##### 6.2.1.13 帮助

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `help lx-ps` | 查看辅助命令帮助 | 正常输出 `Dump Linux tasks.` |

##### 6.2.1.14 退出

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `quit` | 退出 GDB | QEMU 侧按 `Ctrl-A` 再按 `X` |

##### 6.2.1.15 缩写

| 命令 | 作用 | 用法 / 示例 |
|---|---|---|
| `p` / `bt` / `b` / `c` / `n` / `s` | 常用缩写 | 分别等于 `print` / `backtrace` / `break` / `continue` / `next` / `step` |

#### 6.2.2 内核 GDB 辅助命令与函数

| 名称 | 类型 | 作用 | 用法 / 示例 |
|---|---|---|---|
| `lx-ps` | 辅助命令 | 列出 guest 中所有任务（遍历内核 `init_task` / tasks 链表） | `lx-ps`；输出 `TASK / PID / COMM` 三列 |
| `lx-dmesg` | 辅助命令 | 通过调试器直接读内核 `log_buf`，打印内核日志；不需要 guest 执行指令 | `lx-dmesg` |
| `lx-lsmod` | 辅助命令 | 列出已加载模块 | `lx-lsmod` |
| `lx-symbols` | 辅助命令 | 加载内核/模块符号 | `lx-symbols` |
| `$lx_current()` | 辅助函数 | 返回当前选中 CPU 上正在运行任务的 `task_struct` | `p $lx_current().pid` / `.comm` / `.mm` |
| `$lx_task_by_pid(pid)` | 辅助函数 | 按 PID 返回 `task_struct` | `p $lx_task_by_pid(1).pid` / `.comm` / `.mm` |

#### 6.2.3 x 命令与 x/s $rdi

`x` 是 GDB 的查看内存命令，完整格式：

```text
x/[数量][格式][单位] 地址
```

- 格式：`s` 字符串、`i` 指令、`x` 十六进制、`d` 十进制、`c` 字符、`a` 地址
- 单位：`b` 字节、`h` 2 字节、`w` 4 字节、`g` 8 字节

常见写法：

| 写法 | 含义 |
|---|---|
| `x/s $rdi` | 按字符串显示（读到 `\0` 为止） |
| `x/10i $pc` | 从当前指令开始反汇编 10 条 |
| `x/16xb $rsp` | 从栈顶开始看 16 个字节，十六进制 |
| `x/4gx $rsp` | 看 4 个 8 字节，十六进制 |
| `x/wd &var` | 按 4 字节有符号十进制显示 |

为什么 `x/s $rdi` 能看文件名字符串：

```text
x        examine memory：查看内存
/s       以字符串（string）格式显示，读到 \0 为止
$rdi     x86_64 的寄存器 RDI
```

合起来就是：把 RDI 寄存器里的值当作地址，读那块内存，并按 C 字符串打印。例如：

```text
(gdb) x/s $rdi
0xffffffff82c5bb00 <modprobe_path>: "/sbin/modprobe"
```

在 `run_init_process` 断点处：

```text
(gdb) x/s $rdi
0xffffffff825633e4: "/init"
```

x86_64 System V 调用约定中前几个参数放在寄存器：`RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9`；内核系统调用略有不同，第 4 个参数用 `r10` 而不是 `rcx`。`kernel_execve(const char *kernel_filename, ...)`、`run_init_process(const char *init_filename)` 的第一个参数都是文件名，所以函数入口断住时 `$rdi` 指向文件名字符串。

`x/s $rdi` 和 `p init_filename` 的区别：

- `p init_filename` 按变量名求值，依赖调试信息，优化后可能显示 `<optimized out>`；
- `x/s $rdi` 直接读寄存器指向的内存，不依赖局部变量是否被优化掉，在函数入口处更可靠。

如果 `$rdi` 已被函数体改写，可以试：

```text
(gdb) info args
(gdb) p init_filename
(gdb) p (char *)$rdi
```

`x/s $rdi` 和 `p (char *)$rdi` 都能看字符串，前者是“查看内存”，后者是“把寄存器当 `char *` 打印”。

#### 6.2.4 lx-ps 输出与相关命令的区别

`lx-ps` 是宿主机 GDB 里的 Python 命令，不是 guest 里的 `ps`，guest 里也没有这个命令。它通过 QEMU 的 gdbstub 读 guest 内核内存里的 `init_task` / `tasks` 链表，打印所有任务：

```text
GDB（宿主机）
  → 通过 QEMU 的 gdbstub（remote :1234）
    → 读 guest 内核内存里的 init_task / tasks 链表
      → 打印 task_struct 的地址、PID、comm
```

特点：

- 不需要 guest 里运行 shell，即使停在 `start_kernel`、initramfs 还没起来也能用；
- 前提是 guest 被 GDB 停住（断点或 `Ctrl-C`），GDB 不能一边让 target 全速运行一边读它的内存；
- 会列出内核线程（`kthreadd`、`kworker/*`、`rcu_*`、`ksoftirqd/0` 等），用户态 `ps` 通常不显示这些；
- 读的是 guest 的内核数据，不是宿主机的进程列表。

输出三列：

| 列 | 含义 |
|---|---|
| `TASK` | `struct task_struct` 的内核虚拟地址 |
| `PID` | 进程/线程 ID |
| `COMM` | 任务名，即 `task_struct->comm`（16 字节，最多 15 个字符） |

相关命令 / 函数的区别：

| 命令/函数 | 作用 |
|---|---|
| `lx-ps` | 列出当前所有任务（类似 `ps -e`） |
| `$lx_current()` | 返回当前选中 CPU 上正在运行的那个任务（类似 `current` / `current_task`） |
| `$lx_task_by_pid(1)` | 返回 PID 1 的 `task_struct` |
| `lx-dmesg` | 读内核日志缓冲区 `log_buf` |
| `lx-lsmod` | 列出已加载模块 |
| `lx-symbols` | 加载内核/模块符号 |

注意：`Ctrl-C` 停在哪个任务取决于当时哪个 CPU 在跑，可能是定时器或 idle，所以确认 PID 1 时直接用 `$lx_task_by_pid(1)`，不要用 `$lx_current()`。

例如在 `run_init_process("/init")` 断点处，`p $lx_current().pid` 是 1，但 `.comm` 仍是 `swapper/0`、`.mm` 是 `0x0`；继续进入 shell 后 `p $lx_task_by_pid(1).comm` 变成 `sh`、`.mm` 非空。

`lx-ps` 输出较多时会分页：

```text
--Type <RET> for more, q to quit, c to continue without paging--
```

按 `c` 继续、`q` 退出，或者提前关闭分页：

```text
(gdb) set pagination off
```

### 6.3 QEMU 退出方式

三种退出方式对比：

| 方式 | 谁执行 | 结果 |
|---|---|---|
| guest 里 `exit` / `Ctrl-D` | guest 的 init 脚本 | 打印消息 → poweroff → QEMU 正常退出 |
| `Ctrl-a x` | QEMU 自己 | 立即退出，guest 无感知，没有消息 |
| 宿主机 `kill` / `pkill` | 宿主机 | 立即终止，guest 无感知，shell 打印 `Terminated` |

本页的 `/init` 脚本在 shell 退出后会 `poweroff -f`，所以在 guest 里 `exit` 走的是第一种“优雅关机”路径。GDB 里 `quit` 之后，QEMU 那边按 `Ctrl+A` 再按 `X`（即 `Ctrl-a x`）。