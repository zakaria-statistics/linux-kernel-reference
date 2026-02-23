# Observability & Tracing

**Source:** `kernel/trace/`, `kernel/bpf/`

---

## Role

Observability gives you visibility into what the kernel and applications are doing **without modifying source code** and **without stopping the system**. It ranges from passive counters read via `/proc` to fully programmable in-kernel analysis via eBPF.

---

## Observability Landscape

```
                    ┌──────────────────────────────────────────────┐
                    │              Userspace Tools                 │
                    │  perf │ bpftrace │ ftrace │ strace │ top     │
                    └─────────────────┬────────────────────────────┘
                                      │
          ┌───────────────────────────▼──────────────────────────┐
          │                  Kernel Mechanisms                   │
          │                                                      │
          │  ┌──────────┐  ┌──────────┐  ┌────────────────────┐ │
          │  │  ftrace  │  │  perf    │  │       eBPF         │ │
          │  └──────────┘  └──────────┘  └────────────────────┘ │
          │                                                      │
          │  ┌──────────────────────────────────────────────┐   │
          │  │            Probe / Hook Points               │   │
          │  │  kprobes │ uprobes │ tracepoints │ LSM hooks │   │
          │  └──────────────────────────────────────────────┘   │
          └──────────────────────────────────────────────────────┘
                                      │
          ┌───────────────────────────▼──────────────────────────┐
          │                    Hardware                          │
          │       PMU counters │ PEBS │ LBR │ PT                 │
          └──────────────────────────────────────────────────────┘
```

---

## 1. Probe Types

### kprobes — Dynamic Kernel Instrumentation

**Source:** `kernel/kprobes.c`

Insert a breakpoint (or jump) at **any kernel instruction** at runtime. No recompilation needed.

```
probe inserted at:    do_sys_openat2+0x0
    │
    ▼
  pre_handler()   ← runs before instruction
  [original instruction executes]
  post_handler()  ← runs after instruction

kretprobe: intercepts function return
    → captures return value
```

```bash
# List available kprobe targets
cat /sys/kernel/debug/kprobes/list

# Via ftrace interface
echo 'p:myprobe do_sys_openat2 filename=%si flags=%dx' \
    > /sys/kernel/debug/tracing/kprobe_events
```

### uprobes — Userspace Instrumentation

**Source:** `kernel/events/uprobes.c`

Same mechanism as kprobes but for **userspace functions** in any ELF binary.

```
# Probe entry of libc malloc()
echo 'p /lib/x86_64-linux-gnu/libc.so.6:0x9c0a0' \
    > /sys/kernel/debug/tracing/uprobe_events
```

Used by: `bpftrace` to trace application-level functions without modifying code.

### Tracepoints — Static Instrumentation

**Source:** `include/trace/events/`

Compile-time hooks embedded in strategic kernel code paths. More stable than kprobes (ABI-stable event format).

```c
// In kernel source:
DEFINE_TRACE(sched_switch);
trace_sched_switch(prev, next);   // ← tracepoint call site

// Enabled at runtime:
echo 1 > /sys/kernel/debug/tracing/events/sched/sched_switch/enable
```

Key tracepoint categories:

| Category | Examples |
|----------|---------|
| `sched/` | `sched_switch`, `sched_wakeup`, `sched_migrate_task` |
| `syscalls/` | `sys_enter_*`, `sys_exit_*` for every syscall |
| `block/` | `block_rq_issue`, `block_rq_complete`, `block_bio_remap` |
| `net/` | `net_dev_xmit`, `netif_receive_skb`, `tcp_probe` |
| `mm/` | `mm_page_alloc`, `mm_page_free`, `oom_score_adj_update` |
| `irq/` | `irq_handler_entry`, `irq_handler_exit`, `softirq_entry` |
| `kmem/` | `kmalloc`, `kfree`, `kmem_cache_alloc` |

### USDT — Userspace Statically Defined Tracepoints

Tracepoints embedded in userspace applications (via `sys/sdt.h`). Available in Python, Ruby, Node.js, PostgreSQL, MySQL.

```bash
bpftrace -e 'usdt:/usr/bin/python3:function__entry { printf("%s\n", str(arg1)); }'
```

---

## 2. ftrace

**Source:** `kernel/trace/ftrace.c`

A built-in kernel tracer accessible via the `tracefs` filesystem.

```
Mount point: /sys/kernel/debug/tracing/
  (or /sys/kernel/tracing/ on newer kernels)
```

### Function Tracer

Traces every kernel function call (with filtering):

```bash
echo function > /sys/kernel/debug/tracing/current_tracer
echo 'tcp_*' > /sys/kernel/debug/tracing/set_ftrace_filter
echo 1 > /sys/kernel/debug/tracing/tracing_on
cat /sys/kernel/debug/tracing/trace
```

Output:
```
# TASK-PID    CPU#  IRQS  NEED_RESCHED  HARDIRQ/SOFTIRQ  PREEMPT-DEPTH  TIMESTAMP  FUNCTION
   curl-1234  [001]  ...                                   1.234567: tcp_sendmsg <-__sys_sendmsg
```

### Function Graph Tracer

Shows call graph with timing:

```
echo function_graph > current_tracer
echo tcp_sendmsg > set_graph_function

# Output:
1)  2.345 us    |  tcp_sendmsg() {
1)  0.234 us    |    tcp_send_mss();
1)  1.123 us    |    sk_stream_alloc_skb();
1)              |  }
```

### Tracers Available

| Tracer | Purpose |
|--------|---------|
| `function` | Trace every function call |
| `function_graph` | Call graph with entry/exit timing |
| `irqsoff` | Record max latency with IRQs disabled |
| `preemptoff` | Record max preempt-disabled latency |
| `wakeup` | Record max scheduling latency |
| `blk` | Block I/O events |
| `mmiotrace` | Memory-mapped I/O tracing |

---

## 3. perf

**Source:** `tools/perf/`, `kernel/events/`

A multi-purpose profiling and tracing tool. Uses the `perf_event_open()` syscall.

### Hardware Performance Counters (PMU)

```bash
perf stat -e cycles,instructions,cache-misses,branch-misses ./myapp

Performance counter stats for './myapp':
  2,345,678,901  cycles
  1,234,567,890  instructions           # 0.53 IPC
      12,345,678  cache-misses
         234,567  branch-misses
```

### CPU Profiling (Sampling)

```bash
perf record -F 99 -g ./myapp    # sample at 99 Hz with call graphs
perf report                      # interactive flamegraph browser
perf script | flamegraph.pl      # generate SVG flamegraph
```

### Event Types

| Type | Examples |
|------|---------|
| Hardware | `cycles`, `instructions`, `cache-references`, `cache-misses` |
| Software | `context-switches`, `cpu-migrations`, `page-faults` |
| Tracepoints | `sched:sched_switch`, `block:block_rq_issue` |
| kprobes | `probe:do_sys_openat2` |
| uprobes | `probe_libc:malloc` |

### perf trace (strace alternative)

```bash
perf trace -p PID         # trace syscalls of a process
perf trace -e net:*       # trace all network events system-wide
```

---

## 4. eBPF

**Source:** `kernel/bpf/`

A **virtual machine inside the kernel** that runs safe, sandboxed programs attached to almost any point in the kernel.

```
User writes eBPF program (C or bpftrace language)
    │
    ▼
Compiler (clang + libbpf) → eBPF bytecode
    │
    ▼
bpf(BPF_PROG_LOAD) syscall → verifier
    │  checks: no loops (bounded), no invalid memory, bounded stack
    ▼
JIT compiler → native machine code
    │
    ▼
Attached to hook point → runs on every event
```

### eBPF Program Types

| Type | Attach Point | Use Case |
|------|-------------|----------|
| `BPF_PROG_TYPE_KPROBE` | kprobe/kretprobe | Dynamic kernel tracing |
| `BPF_PROG_TYPE_TRACEPOINT` | Static tracepoint | Stable kernel tracing |
| `BPF_PROG_TYPE_PERF_EVENT` | perf PMU event | Profiling, sampling |
| `BPF_PROG_TYPE_XDP` | NIC driver receive | Packet filtering, DDoS mitigation |
| `BPF_PROG_TYPE_SCHED_CLS` | TC classifier | Traffic shaping, load balancing |
| `BPF_PROG_TYPE_SOCK_FILTER` | Socket | Packet filtering (e.g., seccomp) |
| `BPF_PROG_TYPE_SK_MSG` | sendmsg hook | Socket-level data inspection |
| `BPF_PROG_TYPE_LSM` | LSM hooks | Custom security policies |
| `BPF_PROG_TYPE_CGROUP_SKB` | Cgroup network | Per-cgroup network policy |
| `BPF_PROG_TYPE_UPROBE` | Userspace function | Application tracing |
| `BPF_PROG_TYPE_FENTRY/FEXIT` | Function entry/exit | Low-overhead function tracing |

### eBPF Maps — Kernel↔Userspace Data Sharing

```
Map types:
  BPF_MAP_TYPE_HASH          — key/value hash table
  BPF_MAP_TYPE_ARRAY         — fixed-size array
  BPF_MAP_TYPE_PERF_EVENT_ARRAY — ring buffer to userspace
  BPF_MAP_TYPE_RINGBUF       — efficient ring buffer (newer)
  BPF_MAP_TYPE_LRU_HASH      — LRU-evicting hash
  BPF_MAP_TYPE_PERCPU_HASH   — per-CPU hash (lock-free)
  BPF_MAP_TYPE_PROG_ARRAY    — tail call dispatch table
  BPF_MAP_TYPE_SOCKHASH      — socket redirect map
```

```c
// eBPF program:
BPF_MAP_DEF(counts) = {
    .map_type = BPF_MAP_TYPE_HASH,
    .key_size = sizeof(u32),
    .value_size = sizeof(u64),
    .max_entries = 1024,
};

SEC("kprobe/do_sys_openat2")
int trace_open(struct pt_regs *ctx) {
    u32 pid = bpf_get_current_pid_tgid() >> 32;
    u64 *count = bpf_map_lookup_elem(&counts, &pid);
    if (count) (*count)++;
    return 0;
}
```

### bpftrace — High-Level eBPF Scripting

```bash
# Trace open() calls with filenames
bpftrace -e 'kprobe:do_sys_openat2 { printf("%s %s\n", comm, str(arg1)); }'

# Count syscalls by process
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

# Histogram of read() sizes
bpftrace -e 'tracepoint:syscalls:sys_enter_read { @bytes = hist(args->count); }'

# Latency distribution for block I/O
bpftrace -e '
  kprobe:blk_account_io_start  { @start[arg0] = nsecs; }
  kprobe:blk_account_io_done
  /@start[arg0]/
  { @latency = hist(nsecs - @start[arg0]); delete(@start[arg0]); }'
```

---

## 5. `/proc` — Process & Kernel State

| Path | Contents |
|------|----------|
| `/proc/PID/status` | State, memory usage, UID, threads |
| `/proc/PID/maps` | Virtual memory areas (VMAs) |
| `/proc/PID/smaps` | Detailed VMA accounting |
| `/proc/PID/fd/` | Open file descriptors |
| `/proc/PID/stack` | Current kernel stack |
| `/proc/PID/sched` | Scheduler statistics |
| `/proc/PID/net/` | Per-namespace network state |
| `/proc/meminfo` | System-wide memory breakdown |
| `/proc/vmstat` | VM event counters |
| `/proc/schedstat` | Per-CPU scheduler counters |
| `/proc/interrupts` | IRQ counts per CPU |
| `/proc/softirqs` | SoftIRQ counts per CPU |
| `/proc/net/dev` | NIC RX/TX counters |
| `/proc/net/tcp` | TCP socket table |
| `/proc/buddyinfo` | Buddy allocator free lists |
| `/proc/slabinfo` | Slab cache statistics |
| `/proc/sys/` | sysctl knobs (readable and writable) |

---

## 6. `/sys` — Device Tree & Kernel Knobs

| Path | Contents |
|------|----------|
| `/sys/class/net/eth0/statistics/` | NIC packet/byte counters |
| `/sys/block/sda/stat` | Block device I/O stats |
| `/sys/kernel/mm/transparent_hugepage/` | THP configuration |
| `/sys/devices/system/cpu/cpu0/cpufreq/` | CPU frequency |
| `/sys/kernel/debug/tracing/` | ftrace interface |
| `/sys/fs/cgroup/` | cgroup hierarchy |

---

## 7. Audit Subsystem

**Source:** `kernel/audit*.c`

Records security-sensitive events to `auditd`:

```bash
# Watch file for writes
auditctl -w /etc/passwd -p w -k passwd_changes

# Trace all execve calls by a UID
auditctl -a always,exit -F arch=b64 -S execve -F uid=1000 -k user_exec

# Query logs
ausearch -k passwd_changes --start today
aureport --summary
```

---

## 8. Kernel Logging

```
printk(KERN_WARNING "something wrong: %d\n", val);
    │
    ▼
  kernel ring buffer (kmsg)
    │
    ├── /dev/kmsg         — raw structured access
    ├── dmesg             — userspace reader
    └── journald          — systemd journal collection

Log levels:
  KERN_EMERG   (0)  KERN_ALERT   (1)  KERN_CRIT    (2)
  KERN_ERR     (3)  KERN_WARNING (4)  KERN_NOTICE  (5)
  KERN_INFO    (6)  KERN_DEBUG   (7)
```

Dynamic debug:
```bash
echo 'file net/ipv4/tcp.c +p' > /sys/kernel/debug/dynamic_debug/control
# Enables pr_debug() prints from tcp.c
```

---

## 9. Hardware Performance Monitoring

### PMU Events

Modern CPUs expose hundreds of hardware counters via the **Performance Monitoring Unit**:

| Counter | Measures |
|---------|---------|
| `cycles` | CPU clock cycles |
| `instructions` | Retired instructions (IPC = instructions/cycles) |
| `cache-references` | Last-level cache lookups |
| `cache-misses` | LLC misses (go to DRAM) |
| `branch-instructions` | Total branches |
| `branch-misses` | Mispredicted branches (pipeline flush) |
| `dTLB-misses` | Data TLB misses |
| `iTLB-misses` | Instruction TLB misses |
| `L1-dcache-load-misses` | L1D cache misses |

### Intel-Specific

| Feature | Purpose |
|---------|---------|
| **PEBS** (Precise Event-Based Sampling) | Samples with exact instruction pointer |
| **LBR** (Last Branch Records) | Records last 32 branches for call graph |
| **Intel PT** (Processor Trace) | Full instruction trace at hardware speed |

```bash
perf record -e intel_pt// ./myapp     # full instruction trace
perf record --call-graph lbr -e cycles ./myapp  # LBR call graphs
```

---

## Observability Tool Summary

| Tool | Mechanism | Best For |
|------|-----------|---------|
| `perf stat` | PMU | CPU efficiency, cache/branch behavior |
| `perf record` | Sampling | CPU flamegraphs, hot paths |
| `perf trace` | Tracepoints | Syscall tracing (low overhead) |
| `strace` | ptrace | Detailed syscall debugging (high overhead) |
| `ltrace` | uprobes | Library call tracing |
| `bpftrace` | eBPF | Custom ad-hoc tracing, one-liners |
| `bcc tools` | eBPF | Pre-built tools (execsnoop, tcpretrans, etc.) |
| `ftrace` | function tracer | Kernel function call tracing |
| `trace-cmd` | ftrace frontend | Record/report ftrace data |
| `dmesg` | printk ring buffer | Kernel messages, driver errors |
| `auditd` | audit subsystem | Security event logging |

---

## Key Source Files

| File | Purpose |
|------|---------|
| `kernel/bpf/verifier.c` | eBPF safety verifier |
| `kernel/bpf/syscall.c` | `bpf()` syscall handler |
| `kernel/bpf/core.c` | eBPF interpreter and JIT interface |
| `kernel/trace/ftrace.c` | Function tracer core |
| `kernel/trace/trace.c` | Trace buffer and tracefs |
| `kernel/trace/trace_kprobe.c` | kprobe tracer |
| `kernel/events/core.c` | perf subsystem core |
| `kernel/kprobes.c` | kprobe infrastructure |
| `kernel/events/uprobes.c` | uprobe infrastructure |
| `include/trace/events/` | All tracepoint definitions |
| `include/linux/bpf.h` | eBPF map/program type definitions |
