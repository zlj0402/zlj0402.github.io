---
title: "Linux 内核 + QEMU + busybox 最小系统搭建"
date: 2026-12-16 10:00:00 +0800
categories: [LinuxKernel, KernelBeginner]
tag: [LinuxKernel, KernelBeginner]
permalink: /posts/OS/Linux/Beginner/DebuggingTheKernel/最小系统搭建
---

* TOC
{:toc}

---

路径约定（全部用绝对路径）：

| 内容 | 路径 |
| --- | --- |
| 内核源码 | `/home/zlj/Codes/lk/linux-5.15.99` |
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

> 内核代码获取，参考 [编译 & 更换 Linux 内核 -- 第 1 部分](/posts/OS/Linux/Beginner/CompilingTheKernel#1-获取内核源码);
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

- `/home/zlj/Codes/linux-5.15.99/arch/x86/boot/bzImage`：QEMU 启动用。
  - `bzImage`（big zImage）是 x86 的压缩内核镜像，主体 gzip 压缩、启动时自解压，`qemu-system-x86_64 -kernel` 可直接加载它，无需 GRUB
- `/home/zlj/Codes/linux-5.15.99/vmlinux`：GDB 用。
  - `vmlinux` 是未压缩的 ELF 格式内核镜像，包含符号表和调试信息，GDB 可直接加载它，无需 `System.map`

## 3. 制作 initramfs

### 3.1 准备 initramfs 目录结构

```bash
VM=~/vm
ROOT=$VM/initramfs
IMG=$VM/initramfs.cpio.gz

mkdir -p "$VM"
rm -rf "$ROOT"
mkdir -p "$ROOT"/{bin,proc,sys,dev}
```
+ `bin/`：存放 3.2 节 拷进来的 busybox 及各命令软链接，init 里的 PATH 会指向它。
+ `proc/`、`sys/`、`dev/`：作为[挂载](#51-挂载概念)点。[内核启动 initramfs 时](#52-内核启动-initramfs)不会自动挂载 proc/sysfs/devtmpfs，需要 init 脚本自己 mount，而 mount 的目标目录必须预先存在，否则挂载失败
+ 后续 init 脚本中 `mkdir -p /dev/pts` 是在 /dev 挂上 devtmpfs 之后才建的（devtmpfs 会覆盖原 /dev 内容），所以不在这里创建。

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
+ 这样，当你<span style="text-decoration: underline; text-decoration-color: red;">在 initramfs 中</span>运行 `$a` 命令时，实际上会调用 `busybox`，并根据 `$a` 的名称执行相应的功能.

<details markdown="1">
<summary>📖 为什么说 "在 initramfs 中"，而不是说 "在新启动的最小系统中"</summary>
因为这套最小系统最终就是以 initramfs 作为根文件系统在运行，没有切换根：

  + 普通发行版的 initramfs 只是临时环境：先解包、加载驱动、挂上磁盘上的 ext4，再 switch_root / pivot_root 切到真实根，之后 initramfs 就被卸载了。
  + 你的 QEMU 系统没有磁盘根，启动参数也没有 root=，/init 也不做 switch_root。rootfs 解包出来的那棵内存目录树就是最终的 /。
  + 所以“在 initramfs 中运行”和“在新启动的最小系统中运行”指的是同一个环境：initramfs 就是它的根文件系统（整个运行环境）。

如果想避免歧义，可以写成：“当启动后的最小系统（其根文件系统就是 initramfs）里运行 $a 命令时……”。
</details>

<details markdown="1">
<summary>📖 `/bin` 目录下明明都是执行 `/usr/bin/busybox` 的引用文件，为什么能执行名称对应的功能</summary>
因为 BusyBox 是**多调用二进制（multi-call binary）**：一个 ELF 可执行文件里编译进了几十上百个小程序（applet），靠 `argv[0]`（**调用时的程序名**） 决定运行哪个。

流程大致是：

  1. 执行 `/bin/ls` 时，内核发现它是软链接，解析后加载的是 `busybox` 这个 ELF 文件。
  2. 但传给程序的 `argv[0]` 是调用时使用的路径/名字（这里是 `ls` 或 `/bin/ls`），不是软链接的目标名 `busybox`。
  3. busybox 的 `main()` 取 `basename(argv[0])` 得到 `"ls"`，在内置的 applet 表里查找同名项，找到后调用对应的 `ls_main()`。
  4. 如果是以 `busybox` 这个名字启动的，则把 `argv[1]` 当作子命令名，比如 `busybox ls`。

```
/bin/ls  -> busybox    (argv[0] = "ls")   → busybox 查表 → 运行 ls 的实现
/bin/cat -> busybox    (argv[0] = "cat")  → busybox 查表 → 运行 cat 的实现
busybox ls              (argv[0] = "busybox", argv[1] = "ls") → 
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

### 3.3 创建 init 脚本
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

# 可写临时目录（根是 ramfs，也可以不挂 tmpfs）
mkdir -p /tmp

echo "initramfs ready: $(uname -r)"
echo "tracing: /sys/kernel/tracing 或 /sys/kernel/debug/tracing"

# 给交互 shell 控制终端 + job control（PID 1 不是 session leader，先 setsid）
/bin/busybox setsid /bin/busybox cttyhack /bin/sh

# 交互 shell 退出后正常关机，避免内核 panic
echo "shell exited, powering off"
/bin/busybox poweroff -f
EOF
```

### 3.4 打包 initramfs

```bash
(cd "$ROOT" && find . -print0 | cpio --null -o --format=newc 2>/dev/null | gzip -9) > "$IMG"
ls -lh "$IMG"
```

## 4. 启动 QEMU
+ 一般启动，不调试：
  ```bash
  qemu-system-x86_64 \
    -m 512 -smp 2 -nographic -nic none \
    -kernel ~/build/linux-5.15.99/arch/x86/boot/bzImage \
    -initrd ~/vm/initramfs.cpio.gz \
    -append "console=ttyS0 rdinit=/init nokaslr"
  ```

+ 带 GDB 调试：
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

## 5. 理解搭建过程做了什么

### 5.1 挂载概念

### 5.2 内核启动 initramfs
标题的意思是，内核走 **initramfs 启动流程**：
1. 内核早期创建空 rootfs 作为 `/`；
  > rootfs 是基于内存（ramfs 或 tmpfs）的文件系统实例，不是磁盘分区，也不是 VFS（虚拟文件系统层）；
2. `populate_rootfs()` → `unpack_to_rootfs()` 把 initramfs 镜像（内建或 QEMU `-initrd` 传入的）解压进 rootfs；
3. `kernel_init` 发现根文件系统里有 `/init`，直接 `exec /init`，进入用户态。

这个流程里 kernel 不会自动挂载 proc/sysfs/devtmpfs —— 准确地说：
   + 解包阶段 `unpack_to_rootfs()` 只创建文件和目录，本身不涉及任何挂载；
   + 直到第 3 步 `/init` 运行，由脚本里的 `mount -t proc/sysfs/devtmpfs ...` 显式挂载。
   > proc/sysfs/devtmpfs 是三个伪文件系统（pseudo filesystem）——没有磁盘后端，内容由内核动态生成。

之所以用 "启动 initramfs" 来描述，而不是用 "解压 initramfs 镜像"，是因为内核还有另一条启动路径：如果 initramfs 里没有 `/init`，内核会走 prepare_namespace() 去挂载 `root=` 指定的真实根文件系统；在这条路径上，如果开了 `CONFIG_DEVTMPFS_MOUNT`，内核会自动把 devtmpfs 挂到 `/dev`。所以 "内核不会自动挂载" 是针对 initramfs 的 `/init` 启动路径说的。