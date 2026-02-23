# Linux Kernel Reference

A structured breakdown of the Linux kernel — its architecture, subsystems, internal mechanisms, and key data structures. Written as a developer reference for understanding how the kernel works from the ground up.

---

## Contents

| File | Subsystem | What's Inside |
|------|-----------|---------------|
| [kernel-overview.md](kernel-overview.md) | Architecture Overview | Full stack diagram, all subsystems at a glance, boot sequence (`start_kernel` → PID 1), key data structures |
| [process-management.md](process-management.md) | Process Management | `task_struct`, lifecycle states, CFS scheduler, fork/exec/CoW, signals, namespaces, cgroups v2, IRQ handling |
| [memory-management.md](memory-management.md) | Memory Management | Buddy allocator, SLUB, VMAs, page fault handling, page cache, LRU reclaim, OOM killer, swap, THP |
| [vfs.md](vfs.md) | Virtual File System | inode/dentry/file/superblock, path resolution, filesystem types, overlayfs, block layer (blk-mq) |
| [network-stack.md](network-stack.md) | Network Stack | TCP/UDP/IP, socket layer, Netfilter/NAT/conntrack, TC qdiscs, XDP, AF_XDP, virtual devices, RSS/GRO/TSO |
| [device-drivers.md](device-drivers.md) | Device Drivers & I/O | Driver model (kobject), PCI/USB/I2C/platform buses, IRQs, DMA, IOMMU, blk-mq schedulers, power management |
| [security.md](security.md) | Security Subsystem | DAC, capabilities, LSM, SELinux, AppArmor, seccomp BPF, namespaces, IMA/EVM, crypto API, KSPP mitigations |
| [ipc.md](ipc.md) | IPC | Pipes, Unix sockets (fd passing), shared memory, futex internals, POSIX MQ, eventfd, signalfd, timerfd, io_uring |
| [observability-tracing.md](observability-tracing.md) | Observability & Tracing | kprobes, tracepoints, ftrace, perf, eBPF/bpftrace, `/proc`, `/sys`, audit subsystem, hardware PMU |

---

## Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER SPACE                              │
│   Applications  │  Libraries (glibc)  │  Shell / Daemons       │
└────────────────────────────┬────────────────────────────────────┘
                             │  System Calls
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

## Source Directory Map

| Subsystem | Kernel Source |
|-----------|--------------|
| Scheduler / Core | `kernel/sched/`, `kernel/fork.c`, `kernel/signal.c` |
| Memory | `mm/` |
| File Systems | `fs/` |
| Network | `net/` |
| Drivers | `drivers/` |
| Security | `security/` |
| IPC | `ipc/`, `io_uring/` |
| eBPF / Tracing | `kernel/bpf/`, `kernel/trace/` |
| Architecture | `arch/` |
