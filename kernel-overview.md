# Linux Kernel Architecture Overview

## Files in This Reference

| File | Subsystem |
|------|-----------|
| `kernel-overview.md` | This file — architecture diagram, all subsystems summary, boot sequence, key data structures |
| `process-management.md` | Scheduler (CFS), task lifecycle, fork/exec, signals, namespaces, cgroups, IRQ/deferred work |
| `memory-management.md` | Buddy allocator, SLUB, VMAs, page cache, reclaim, swap, huge pages, OOM killer |
| `vfs.md` | VFS objects (inode/dentry/file), path resolution, page cache, filesystem types, block layer, overlayfs |
| `network-stack.md` | TCP/UDP/IP, socket layer, Netfilter/NAT, TC, XDP, AF_XDP, virtual devices, network namespaces |
| `device-drivers.md` | Driver model, PCI/USB/I2C, interrupts, DMA, IOMMU, block layer (blk-mq), power management |
| `security.md` | DAC, capabilities, LSM, SELinux, AppArmor, seccomp, namespaces, IMA/EVM, crypto API |
| `ipc.md` | Pipes, Unix sockets, shared memory, futex, POSIX MQ, eventfd, signalfd, timerfd, pidfd, io_uring |
| `observability-tracing.md` | kprobes, tracepoints, ftrace, perf, eBPF/bpftrace, /proc, /sys, audit, PMU |

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER SPACE                              │
│   Applications  │  Libraries (glibc)  │  Shell / Daemons       │
└────────────────────────────┬────────────────────────────────────┘
                             │  System Calls (syscall interface)
┌────────────────────────────▼────────────────────────────────────┐
│                        KERNEL SPACE                             │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │   PROCESS   │  │    MEMORY    │  │       NETWORK          │ │
│  │  MANAGEMENT │  │  MANAGEMENT  │  │        STACK           │ │
│  └─────────────┘  └──────────────┘  └────────────────────────┘ │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐ │
│  │  STORAGE /  │  │   SECURITY   │  │   DEVICE DRIVERS       │ │
│  │     VFS     │  │  SUBSYSTEM   │  │   & HARDWARE           │ │
│  └─────────────┘  └──────────────┘  └────────────────────────┘ │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               HARDWARE ABSTRACTION LAYER                 │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                         HARDWARE                                │
│         CPU  │  RAM  │  NIC  │  Disk  │  GPU  │  Bus           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Core Subsystems

### 1. Process Management

**Source:** `kernel/`, `arch/`
**Role:** Controls the full lifecycle of every running program — creation, scheduling, signaling, and termination.

```
fork() / clone()
      │
      ▼
  Task Struct (task_struct)
      │
      ├── Scheduler (CFS) ──► CPU Core
      ├── Signal Handler
      ├── Namespace (PID, NET, MNT, UTS...)
      └── Cgroup (CPU%, memory limit)
```

| Component | Role |
|-----------|------|
| **Scheduler (CFS)** | Completely Fair Scheduler — decides which process runs on which CPU core |
| **Fork / Exec** | Creates and replaces processes via `clone()`, `execve()` |
| **Signals** | Async notifications between processes (`SIGKILL`, `SIGSEGV`, etc.) |
| **Namespaces** | Isolation primitives used by containers (PID, NET, MNT, UTS, IPC, User) |
| **Cgroups v2** | Resource limits and accounting per group (CPU%, memory caps, I/O weight) |
| **IRQ / SoftIRQ** | Hardware interrupt handling + deferred work (tasklets, workqueues) |
| **Real-Time (RT)** | `SCHED_FIFO` / `SCHED_RR` policies for latency-sensitive tasks |

---

### 2. Memory Management

**Source:** `mm/`
**Role:** Controls every byte of physical and virtual memory — allocation, mapping, reclaim, and protection.

```
Virtual Address Space (per process):

  0xFFFF_FFFF_FFFF  ┌──────────────┐
                    │  kernel mem  │  (shared across all processes)
                    ├──────────────┤
                    │    stack     │  ← grows down
                    │     ...      │
                    │    heap      │  ← grows up (brk / mmap)
                    │    .bss      │
                    │    .data     │
                    │    .text     │
  0x0000_0000_0000  └──────────────┘
```

| Component | Role |
|-----------|------|
| **Virtual Memory (VM)** | Each process gets its own address space via page tables |
| **Page Allocator** | Buddy system — allocates physically contiguous 2^n pages |
| **Slab / SLUB Allocator** | Efficient kernel object caching (`kmalloc`, `kmem_cache`) |
| **MMU / TLB** | Hardware-assisted virtual-to-physical address translation |
| **Page Cache** | Caches file-backed pages in RAM to avoid repeated disk I/O |
| **Swap** | Evicts cold anonymous pages to disk under memory pressure |
| **OOM Killer** | Selects and kills a process when no memory can be reclaimed |
| **Huge Pages / THP** | 2 MB / 1 GB pages to reduce TLB pressure on large workloads |
| **NUMA** | Non-Uniform Memory Access awareness for multi-socket systems |

---

### 3. Virtual File System (VFS)

**Source:** `fs/`
**Role:** Provides a single unified interface over every file system type — from ext4 on disk to `/proc` in RAM.

```
  open("/etc/hosts")
         │
         ▼
      VFS Layer  (inode / dentry / file abstraction)
         │
  ┌──────┴──────────────────────────────────────┐
  │  ext4 │ xfs │ btrfs │ tmpfs │ proc │ sysfs  │
  │  overlayfs │ nfs │ ceph │ fuse │ fat        │
  └──────────────────────────┬──────────────────┘
                             ▼
                    Block Layer → Disk Driver
```

| Component | Role |
|-----------|------|
| **VFS** | Common `open` / `read` / `write` / `close` abstraction for all FSes |
| **Inode Cache (icache)** | In-memory file metadata — avoids repeated disk lookups |
| **Dentry Cache (dcache)** | Caches path-to-inode resolutions for fast lookups |
| **Page Cache** | Cached file contents shared between VFS and MM subsystem |
| **Block Layer** | I/O scheduler, request merging, multi-queue (blk-mq) |
| **`/proc`** | Exposes live process and kernel state as a file tree |
| **`/sys` (sysfs)** | Exposes device tree and driver parameters |
| **`tmpfs`** | RAM-backed file system (used for `/dev/shm`, `/tmp`) |
| **FUSE** | File systems implemented in userspace |

---

### 4. Network Stack

**Source:** `net/`
**Role:** Full TCP/IP implementation — from the userspace socket API down to the wire.

```
  User:  socket() → bind() → connect() → send() → recv()
                                 │
         ┌───────────────────────▼──────────────────────┐
         │           Socket Layer (AF_INET, AF_UNIX…)   │
         ├──────────────────────────────────────────────┤
         │      Transport Layer L4  (TCP / UDP / SCTP)  │
         ├──────────────────────────────────────────────┤
         │      Network Layer  L3  (IPv4 / IPv6)        │
         ├──────────────────────────────────────────────┤
         │      Netfilter / nftables  (firewall / NAT)  │
         ├──────────────────────────────────────────────┤
         │      Link Layer     L2  (Ethernet)           │
         ├──────────────────────────────────────────────┤
         │      Driver Layer       (e1000, mlx5, virtio)│
         └──────────────────────────────────────────────┘
```

| Component | Role |
|-----------|------|
| **Socket Layer** | Userspace-facing API; supports `AF_INET`, `AF_INET6`, `AF_UNIX`, `AF_PACKET` |
| **TCP** | Reliable ordered streams — congestion control, retransmit, flow control |
| **UDP** | Lightweight unreliable datagrams |
| **IPv4 / IPv6** | Addressing, fragmentation, routing table lookups |
| **Routing subsystem** | FIB (Forwarding Information Base), policy routing, multipath |
| **Netfilter / nftables** | Packet filtering, NAT, connection tracking (`conntrack`) |
| **Traffic Control (TC)** | QoS, rate limiting, shaping, queuing disciplines |
| **XDP** | eXpress Data Path — programmable packet processing at driver level via eBPF |
| **sk_buff (skb)** | Universal in-kernel packet buffer structure |
| **RDMA / io_uring** | Kernel-bypass and async I/O for high-performance networking |

---

### 5. Device Drivers & I/O

**Source:** `drivers/`
**Role:** Bridges the kernel to every piece of physical hardware through a unified driver model.

```
  ┌──────────────────────────────────────────────────────┐
  │                    Driver Types                      │
  ├──────────────┬───────────────┬───────────────────────┤
  │  Character   │     Block     │       Network         │
  │ (tty, input, │ (HDD, SSD,    │   (NIC, WiFi,         │
  │  GPIO, RTC)  │  NVMe, loop)  │    virtual NICs)      │
  ├──────────────┴───────────────┴───────────────────────┤
  │                 Bus Subsystems                       │
  │    PCI-e  │  USB  │  I2C  │  SPI  │  Platform Bus   │
  └──────────────────────────────────────────────────────┘
```

| Component | Role |
|-----------|------|
| **Driver Model (kobject)** | Unified device/driver binding, reference counting, sysfs representation |
| **PCI / PCIe** | Enumeration and management of PCI devices (GPUs, NICs, NVMe) |
| **USB** | Host controller drivers + USB device class drivers |
| **DMA Engine** | Transfers data between device and memory without CPU involvement |
| **IOMMU** | Maps device DMA to safe physical addresses; basis for device isolation |
| **IRQ subsystem** | Routes hardware interrupts to handlers; supports MSI/MSI-X |
| **Power Management** | Runtime PM, system suspend/resume, `cpufreq`, `cpuidle` |
| **GPIO / Pinctrl** | General-purpose I/O management for embedded/SoC platforms |

---

### 6. Security Subsystem

**Source:** `security/`
**Role:** Enforces access control policies and reduces the kernel attack surface.

| Component | Role |
|-----------|------|
| **LSM Framework** | Linux Security Module hooks inserted throughout the kernel call paths |
| **SELinux** | Mandatory Access Control via type enforcement policies |
| **AppArmor** | Profile-based MAC; restricts programs by path (Ubuntu/Debian default) |
| **Seccomp** | Restricts the set of syscalls available to a process (used by containers, browsers) |
| **Capabilities** | Splits root privilege into fine-grained units (`CAP_NET_ADMIN`, `CAP_SYS_PTRACE`, etc.) |
| **Namespaces + Cgroups** | Kernel-level isolation and resource control — foundation of containers |
| **Integrity (IMA/EVM)** | Measures and enforces file integrity at runtime |
| **Crypto API** | In-kernel cryptographic primitives (AES, SHA, RSA, RNG) used by dm-crypt, TLS, etc. |

---

### 7. IPC — Inter-Process Communication

**Source:** `ipc/`
**Role:** Provides mechanisms for processes to exchange data and synchronize.

| Mechanism | Description | Use Case |
|-----------|-------------|----------|
| **Pipes / FIFOs** | Unidirectional byte stream | Shell pipelines |
| **Unix Domain Sockets** | Full-duplex, supports fd passing | DBus, container runtimes |
| **Shared Memory (SHM)** | Zero-copy data sharing via mapped region | High-throughput IPC |
| **POSIX Message Queues** | Priority-ordered message passing | Real-time systems |
| **Futex** | Fast userspace mutex; syscall only on contention | pthreads, Java monitors |
| **Semaphores** | POSIX / SysV counting semaphores | Resource limiting |
| **eventfd / signalfd** | Unified event notification via file descriptors | epoll-based event loops |
| **io_uring** | Async I/O ring buffer shared between kernel and userspace | High-perf I/O |

---

### 8. Observability & Tracing

**Source:** `kernel/trace/`, `kernel/bpf/`
**Role:** Provides visibility into kernel and userspace behavior without modifying source code.

| Tool / Mechanism | Role |
|-----------------|------|
| **eBPF** | Safe, sandboxed programs attached to kprobes, tracepoints, XDP, LSM, etc. |
| **ftrace** | Function call tracer; latency and scheduling tracing via `tracefs` |
| **kprobes / kretprobes** | Dynamic instrumentation at any kernel instruction |
| **uprobes** | Dynamic instrumentation of userspace functions |
| **Tracepoints** | Static instrumentation points baked into kernel code |
| **perf** | Hardware PMU counters, software events, tracepoints, call graphs |
| **`/proc`** | Live process state (`/proc/PID/maps`, `/proc/meminfo`, `/proc/net/dev`) |
| **`/sys`** | Device tree, driver knobs, power states, kernel tunables |

---

## Layer & Source Directory Summary

| Layer | Source Directory | Key Files / Subdirs |
|-------|-----------------|---------------------|
| Architecture / Boot | `arch/` | `x86/`, `arm64/`, `kernel/setup.c` |
| Core Kernel / Scheduler | `kernel/` | `sched/`, `fork.c`, `signal.c`, `irq/` |
| Memory Management | `mm/` | `page_alloc.c`, `slub.c`, `mmap.c`, `vmscan.c` |
| Virtual File System | `fs/` | `ext4/`, `xfs/`, `namei.c`, `inode.c`, `proc/`, `sysfs/` |
| Network Stack | `net/` | `ipv4/`, `ipv6/`, `core/sock.c`, `netfilter/`, `xdp/` |
| Device Drivers | `drivers/` | `net/`, `block/`, `char/`, `pci/`, `usb/`, `gpu/` |
| Security | `security/` | `selinux/`, `apparmor/`, `bpf/`, `keys/` |
| IPC | `ipc/` | `shm.c`, `msg.c`, `sem.c`, `mqueue.c` |
| Tracing / eBPF | `kernel/trace/`, `kernel/bpf/` | `ftrace.c`, `bpf_verifier.c`, `syscall.c` |
| Crypto | `crypto/` | `aes_generic.c`, `sha256_generic.c`, `api.c` |
| Libraries | `lib/` | `rbtree.c`, `list_sort.c`, `idr.c`, `xarray.c` |
| Build / Config | `Makefile`, `Kconfig`, `scripts/` | `Kbuild`, `menuconfig` infrastructure |

---

## Kernel Boot Sequence (Brief)

```
Power On
   │
   ▼
Bootloader (GRUB / UEFI)
   │  loads vmlinuz + initrd
   ▼
arch/x86/boot/  ──► decompress kernel
   │
   ▼
start_kernel()  (init/main.c)
   ├── setup_arch()         — CPU, memory map, ACPI
   ├── mm_init()            — page allocator, SLUB
   ├── sched_init()         — scheduler data structures
   ├── vfs_caches_init()    — inode/dentry caches
   ├── net_dev_init()       — network device layer
   └── rest_init()
            └── kernel_init() ──► /sbin/init (PID 1)
```

---

## Key Data Structures

| Structure | Subsystem | Represents |
|-----------|-----------|------------|
| `task_struct` | Process | A running task / thread |
| `mm_struct` | Memory | A process's virtual address space |
| `page` | Memory | A single 4 KB physical page frame |
| `inode` | VFS | File metadata (size, permissions, blocks) |
| `dentry` | VFS | A path component / directory entry |
| `file` | VFS | An open file description |
| `sk_buff` (skb) | Network | An in-flight network packet |
| `socket` / `sock` | Network | A network endpoint |
| `kobject` | Driver | Base object for the device model |
| `bpf_prog` | eBPF | A loaded and verified eBPF program |
