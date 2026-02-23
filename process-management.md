# Process Management

**Source:** `kernel/`, `arch/`

---

## Role

Manages the full lifecycle of every execution unit in the system — from creation through scheduling, signaling, synchronization, and termination. Every running program, thread, and kernel worker is a **task** (`task_struct`).

---

## Core Concepts

### Task vs Process vs Thread

```
Process (mm_struct owned)
  └── Thread group (shared mm_struct, shared PID namespace)
        ├── Thread A (task_struct, unique TID)
        └── Thread B (task_struct, unique TID)

Kernel Thread (no mm_struct, runs in kernel space only)
```

- A **process** is a task with its own address space (`mm_struct`).
- **Threads** share the same `mm_struct` — created with `clone(CLONE_VM | CLONE_THREAD)`.
- A **kernel thread** has `mm == NULL`; it runs only in kernel context (e.g., `kworker`, `ksoftirqd`).

---

## Key Data Structure: `task_struct`

Defined in `include/linux/sched.h`. Every task in the system is represented by one.

```
task_struct {
    ├── state / __state       — RUNNING, INTERRUPTIBLE, UNINTERRUPTIBLE, ZOMBIE...
    ├── pid / tgid            — process ID / thread group ID
    ├── comm[16]              — executable name
    ├── mm_struct *mm         — virtual address space (NULL for kernel threads)
    ├── fs_struct *fs         — filesystem context (cwd, root)
    ├── files_struct *files   — open file descriptor table
    ├── signal_struct         — signal handlers, pending signals
    ├── sched_entity se       — CFS scheduler entity (vruntime, load weight)
    ├── cred *cred            — UID/GID, capabilities
    ├── nsproxy               — namespace pointers (pid, net, mnt, uts, ipc)
    ├── css_set *cgroups      — cgroup membership
    └── thread_struct thread  — arch-specific CPU state (registers, FPU)
}
```

---

## Lifecycle

```
                  fork() / clone()
                        │
                        ▼
              ┌─── TASK_NEW ──────────────────────┐
              │   (being initialized)             │
              └──────────┬────────────────────────┘
                         ▼
              ┌─── TASK_RUNNING ──────────────────┐
              │   on run queue / actively on CPU  │◄──────────────┐
              └──────────┬────────────────────────┘               │
              ┌──────────┼──────────────────────────────┐         │
              ▼          ▼                              ▼         │
    TASK_INTERRUPTIBLE  TASK_UNINTERRUPTIBLE         preempted    │
    (waits for signal   (waits for I/O —             (back to     │
     or event)          cannot be killed)            run queue) ──┘
              │          │
              └──────────┘
                    │  event / I/O complete
                    ▼
              TASK_RUNNING  ──► exit()
                                  │
                                  ▼
                            EXIT_ZOMBIE
                          (waits for parent wait4())
                                  │
                                  ▼
                              DEAD (reaped)
```

---

## Process Creation

### `fork()` — Copy-on-Write

```
parent                         child
  │                              │
  ├── task_struct (copied)       │
  ├── mm_struct  (CoW mapped)    │  page tables point to same pages
  ├── files      (ref-counted)   │  first write → page fault → copy
  └── signals    (copied)        │
```

- `fork()` → `sys_fork()` → `kernel_clone()` → `copy_process()`
- Pages are not physically copied until a write occurs (**Copy-on-Write**).
- `vfork()` blocks parent until child calls `exec()` or exits (shares mm).

### `exec()` — Image Replacement

```
execve(path, argv, envp)
    │
    ▼
search_binary_handler()
    │
    ├── ELF loader (fs/binfmt_elf.c)
    │     ├── map .text, .data, .bss into new mm
    │     ├── map ld.so (dynamic linker)
    │     └── set stack, entry point
    └── flush old mm → start fresh
```

---

## Scheduler

### Completely Fair Scheduler (CFS)

**Source:** `kernel/sched/fair.c`

The default scheduler for normal (`SCHED_NORMAL`) tasks. Uses a **red-black tree** ordered by `vruntime`.

```
vruntime = actual_runtime × (NICE_0_LOAD / task_weight)

Pick next task = leftmost node in rb-tree (lowest vruntime)
```

```
Run Queue (per CPU):
  cfs_rq
    └── rb-tree of sched_entity (ordered by vruntime)
          ├── task A  vruntime=100
          ├── task B  vruntime=105   ← next to run
          └── task C  vruntime=120
```

Key knobs (`/proc/sys/kernel/`):
- `sched_latency_ns` — target scheduling period
- `sched_min_granularity_ns` — minimum time slice
- `sched_migration_cost_ns` — cache-hot threshold for task migration

### Scheduling Classes (priority order)

| Class | Policy | Use Case |
|-------|--------|----------|
| `stop_sched_class` | internal | CPU hotplug, stop-machine |
| `dl_sched_class` | `SCHED_DEADLINE` | Hard real-time (EDF) |
| `rt_sched_class` | `SCHED_FIFO`, `SCHED_RR` | Soft real-time (audio, IRQ threads) |
| `fair_sched_class` | `SCHED_NORMAL`, `SCHED_BATCH` | General-purpose (CFS) |
| `idle_sched_class` | `SCHED_IDLE` | Background / idle |

### SMP Load Balancing

- Each CPU has its own run queue.
- `load_balance()` periodically migrates tasks between CPUs.
- **CPU affinity** (`sched_setaffinity`) pins tasks to specific cores.
- **NUMA-aware** scheduling prefers local memory node tasks.

---

## Signals

### Flow

```
kill(pid, SIGTERM)
      │
      ▼
  signal_struct (pending queue per task)
      │
      ▼
  schedule() → do_signal() → handle_signal()
      │
      ├── default action (terminate, core dump, ignore, stop)
      └── user handler (sigaction) → set up signal frame on user stack
```

### Key Signals

| Signal | Default | Common Use |
|--------|---------|------------|
| `SIGKILL` | terminate (unblockable) | Force kill |
| `SIGTERM` | terminate | Graceful shutdown |
| `SIGSEGV` | core dump | Invalid memory access |
| `SIGCHLD` | ignore | Child state change |
| `SIGALRM` | terminate | Timer expiry |
| `SIGUSR1/2` | terminate | User-defined |
| `SIGSTOP` | stop (unblockable) | Pause process |

---

## Namespaces

Namespaces provide **resource isolation** — each namespace wraps a global resource so processes inside see only their view.

```
clone(CLONE_NEWPID | CLONE_NEWNET | CLONE_NEWNS ...)
          │
          ▼
     new nsproxy
       ├── pid_ns    — isolated PID numbering (container PID 1)
       ├── net_ns    — isolated network stack (interfaces, routes, iptables)
       ├── mnt_ns    — isolated mount table (pivot_root)
       ├── uts_ns    — isolated hostname / domainname
       ├── ipc_ns    — isolated SysV IPC, POSIX MQ
       ├── user_ns   — isolated UID/GID mapping (unprivileged containers)
       └── cgroup_ns — isolated cgroup root view
```

`unshare(1)` and `nsenter(1)` manipulate namespaces from userspace.

---

## Cgroups v2

**Source:** `kernel/cgroup/`

Organizes tasks into a hierarchy and applies resource **limits**, **weights**, and **accounting**.

```
/sys/fs/cgroup/
  ├── system.slice/
  │     └── sshd.service/
  │           ├── cgroup.procs       ← PIDs in this group
  │           ├── memory.max         ← hard memory limit
  │           ├── cpu.weight         ← relative CPU shares
  │           └── io.max             ← I/O bandwidth limit
  └── user.slice/
        └── user-1000.slice/
```

| Controller | What It Limits |
|------------|---------------|
| `cpu` | CPU time shares and quotas |
| `memory` | RSS, swap, kernel memory |
| `io` | Block I/O bandwidth and IOPS |
| `pids` | Number of processes (fork bomb protection) |
| `cpuset` | Restrict to specific CPU cores and memory nodes |
| `freezer` | Suspend / resume all tasks in a group |

---

## Interrupts & Deferred Work

### Interrupt Layers

```
Hardware IRQ
    │
    ▼
  IRQ Handler (top half — must be fast, no sleep)
    │
    ▼
  Deferred work (bottom half):
    ├── SoftIRQ    — fixed set, run on current CPU after IRQ (NET_RX, BLOCK...)
    ├── Tasklet    — serialized SoftIRQ wrapper (deprecated in new code)
    └── Workqueue  — kernel threads pool; can sleep (kworker/N:M)
```

### ksoftirqd

- Per-CPU kernel thread `ksoftirqd/N` runs pending softirqs when load is high.
- Prevents softirq starvation of user tasks under heavy interrupt load.

---

## Wait Queues & Synchronization

| Primitive | Sleeps? | Use Case |
|-----------|---------|----------|
| `wait_queue` | yes | Block until condition (e.g., I/O done) |
| `mutex` | yes | Mutual exclusion (process context only) |
| `spinlock` | no (busy wait) | Short critical sections, IRQ context |
| `rwlock` | no | Multiple readers / single writer (non-sleeping) |
| `semaphore` | yes | Counting resource access |
| `completion` | yes | One-shot event signaling between tasks |
| `RCU` | no (read side) | High-frequency read, rare write (lock-free reads) |
| `futex` | yes | Userspace-implemented locks with kernel assist |

---

## Relevant `/proc` Entries

| Path | Contents |
|------|----------|
| `/proc/PID/status` | State, UID, memory usage, threads |
| `/proc/PID/maps` | Virtual memory map |
| `/proc/PID/fd/` | Open file descriptors |
| `/proc/PID/sched` | Scheduler statistics |
| `/proc/PID/ns/` | Namespace links |
| `/proc/loadavg` | 1/5/15-min load averages |
| `/proc/schedstat` | Per-CPU scheduler counters |

---

## Key Source Files

| File | Purpose |
|------|---------|
| `kernel/fork.c` | `copy_process()`, `kernel_clone()` |
| `kernel/exit.c` | `do_exit()`, zombie reaping |
| `kernel/sched/fair.c` | CFS implementation |
| `kernel/sched/core.c` | `schedule()`, context switch |
| `kernel/signal.c` | Signal delivery and handling |
| `kernel/cgroup/cgroup.c` | Cgroup core |
| `include/linux/sched.h` | `task_struct` definition |
