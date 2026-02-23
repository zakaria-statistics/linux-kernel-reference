# IPC — Inter-Process Communication

**Source:** `ipc/`, `net/unix/`, `fs/pipe.c`, `kernel/futex/`

---

## Role

IPC mechanisms allow processes to **exchange data**, **synchronize**, and **signal events**. Linux provides a rich set of IPC primitives ranging from simple byte streams to shared memory regions and high-throughput async I/O rings.

---

## IPC Mechanism Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│  Data Transfer          │  Synchronization     │  Notification      │
├─────────────────────────┼──────────────────────┼────────────────────┤
│  Pipe / FIFO            │  Mutex (futex)        │  Signal            │
│  Unix Domain Socket     │  Semaphore            │  eventfd           │
│  Shared Memory (SHM)    │  Condition var (futex)│  signalfd          │
│  POSIX MQ               │  Completion (futex)   │  timerfd           │
│  io_uring               │  RW lock (futex)      │  pidfd             │
└─────────────────────────┴──────────────────────┴────────────────────┘
```

---

## 1. Pipes

**Source:** `fs/pipe.c`

A unidirectional byte stream between two file descriptors.

```
int pipefd[2];
pipe2(pipefd, O_CLOEXEC);
//  pipefd[0] = read end
//  pipefd[1] = write end

Parent: write(pipefd[1], data, len)
Child:  read(pipefd[0], buf, len)
```

### Internals

```
pipe_inode_info {
    ├── ring buffer (16 pages = 64 KB default)
    ├── head / tail indices
    ├── readers wait queue
    └── writers wait queue
}
```

- **Blocking:** `write()` blocks when buffer full; `read()` blocks when empty.
- **EOF:** `read()` returns 0 when all write ends are closed.
- **`PIPE_BUF` (4096 bytes):** writes up to this size are atomic.
- Buffer size tunable: `fcntl(fd, F_SETPIPE_SZ, size)` up to `/proc/sys/fs/pipe-max-size`.

### Named Pipes (FIFOs)

```
mkfifo /tmp/myfifo
```

Exists as a filesystem entry; unrelated processes can open it by path. Same kernel ring buffer underneath.

---

## 2. Unix Domain Sockets

**Source:** `net/unix/`

Full-duplex byte streams or datagrams between processes on the same host. No network stack involved — pure memory copy.

```
Server:
  socket(AF_UNIX, SOCK_STREAM, 0)
  bind(fd, {AF_UNIX, "/run/myapp.sock"}, ...)
  listen(fd, backlog)
  accept(fd, ...) → conn_fd

Client:
  socket(AF_UNIX, SOCK_STREAM, 0)
  connect(fd, {AF_UNIX, "/run/myapp.sock"}, ...)
  send(fd, ...) / recv(fd, ...)
```

### Socket Types

| Type | Behavior |
|------|----------|
| `SOCK_STREAM` | Reliable, ordered byte stream |
| `SOCK_DGRAM` | Unreliable messages (atomic, bounded) |
| `SOCK_SEQPACKET` | Reliable, message-boundary preserving |

### File Descriptor Passing (`SCM_RIGHTS`)

Unix sockets uniquely support passing open file descriptors between processes:

```c
// Sender
struct msghdr msg = {...};
struct cmsghdr *cmsg = CMSG_FIRSTHDR(&msg);
cmsg->cmsg_type = SCM_RIGHTS;
memcpy(CMSG_DATA(cmsg), &fd, sizeof(fd));
sendmsg(sock, &msg, 0);

// Receiver gets a new fd referring to the same open file description
```

Used by: D-Bus, systemd socket activation, container runtimes, Wayland.

### Abstract Namespace

```c
// Path starts with '\0' — not in the filesystem, auto-cleaned on close
addr.sun_path[0] = '\0';
strcpy(addr.sun_path + 1, "myservice");
```

---

## 3. Shared Memory

**Source:** `ipc/shm.c`, `mm/shmem.c`

Zero-copy data sharing — multiple processes map the same physical pages.

### POSIX Shared Memory

```c
// Create / open
int fd = shm_open("/myshm", O_CREAT | O_RDWR, 0600);
ftruncate(fd, size);

// Map into address space
void *ptr = mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0);

// Another process opens the same name and maps it
// Both see the same physical pages
```

Backed by `tmpfs` under `/dev/shm`.

### SysV Shared Memory (legacy)

```c
key_t key = ftok("/some/path", 42);
int shmid = shmget(key, size, IPC_CREAT | 0666);
void *ptr = shmat(shmid, NULL, 0);
shmdt(ptr);
shmctl(shmid, IPC_RMID, NULL);
```

```
ipcs -m        # list SysV shared memory segments
ipcrm -m shmid # remove a segment
```

### Synchronization Requirement

Shared memory has **no built-in synchronization**. Must pair with:
- `pthread_mutex_t` (in shared memory with `PTHREAD_PROCESS_SHARED`)
- `sem_t` (POSIX semaphore)
- Futex directly
- Atomic operations (`__atomic_*`, C11 `_Atomic`)

---

## 4. Futex — Fast Userspace Mutex

**Source:** `kernel/futex/`

The foundation for all high-performance userspace synchronization primitives (pthreads, Java, .NET, Rust, Go).

### Key Insight

**Fast path (no contention):** pure userspace atomic operation — no syscall.
**Slow path (contention):** syscall to sleep in kernel until woken.

```
Uncontended lock:
  CAS(futex_word, 0 → 1)  ← purely in userspace, no kernel involvement

Contended lock (someone holds it):
  futex(futex_addr, FUTEX_WAIT, expected_val, timeout)
    → kernel checks *futex_addr == expected_val, if so sleep

Unlock:
  store(futex_word, 0)
  futex(futex_addr, FUTEX_WAKE, 1)  ← wake one waiter
```

### Futex Operations

| Operation | Purpose |
|-----------|---------|
| `FUTEX_WAIT` | Sleep if `*addr == val` |
| `FUTEX_WAKE` | Wake N waiters |
| `FUTEX_REQUEUE` | Wake N, requeue rest to another futex |
| `FUTEX_WAIT_BITSET` | Wait with bitmask (condition variables) |
| `FUTEX_LOCK_PI` | Priority-inheritance mutex |
| `FUTEX2_WAIT_MULTIPLE` | Wait on multiple futexes (planned) |

### pthreads on Futex

```
pthread_mutex_lock():
  1. atomic CAS on mutex word (userspace)
  2. if contended: futex(FUTEX_WAIT)

pthread_cond_wait():
  1. futex(FUTEX_WAIT_BITSET) on cond var

pthread_cond_signal():
  1. futex(FUTEX_WAKE) or FUTEX_REQUEUE to mutex
```

---

## 5. POSIX Message Queues

**Source:** `ipc/mqueue.c`

Priority-ordered message passing between processes.

```c
mqd_t mq = mq_open("/myqueue", O_CREAT|O_RDWR, 0600, &attr);

// Send with priority
mq_send(mq, message, msg_len, priority);

// Receive highest-priority message
mq_receive(mq, buffer, buf_size, &priority);

// Async notification when message arrives
mq_notify(mq, &sigevent);
```

- Messages are ordered by priority (highest first), then FIFO within same priority.
- Mounted at `/dev/mqueue`.

---

## 6. SysV Semaphores

**Source:** `ipc/sem.c`

Counting semaphores for resource access control. Legacy interface; POSIX semaphores preferred for new code.

```c
int semid = semget(key, nsems, IPC_CREAT | 0666);

// Wait (decrement)
struct sembuf op = {.sem_num=0, .sem_op=-1, .sem_flg=SEM_UNDO};
semop(semid, &op, 1);

// Signal (increment)
op.sem_op = +1;
semop(semid, &op, 1);
```

`SEM_UNDO` automatically adjusts the semaphore if the process crashes — prevents deadlock.

---

## 7. eventfd

**Source:** `fs/eventfd.c`

A file descriptor that carries a 64-bit unsigned counter. Used for event notification in epoll-based event loops.

```c
int efd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);

// Signal (write adds to counter)
uint64_t val = 1;
write(efd, &val, 8);

// Wait via epoll
epoll_ctl(epfd, EPOLL_CTL_ADD, efd, &event);
epoll_wait(epfd, events, MAX, -1);

// Read resets counter to 0
read(efd, &val, 8);
```

Used by: QEMU/KVM virtio interrupt injection, io_uring completions, thread pools.

---

## 8. signalfd

**Source:** `fs/signalfd.c`

Receive signals via `read()` instead of signal handlers — integrates into `epoll`/`select` event loops.

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGTERM);
sigaddset(&mask, SIGCHLD);
sigprocmask(SIG_BLOCK, &mask, NULL);   // block normal delivery

int sfd = signalfd(-1, &mask, SFD_NONBLOCK);

// In event loop:
struct signalfd_siginfo info;
read(sfd, &info, sizeof(info));
// info.ssi_signo tells you which signal arrived
```

---

## 9. timerfd

**Source:** `fs/timerfd.c`

A file descriptor that becomes readable when a timer expires. Integrates cleanly into `epoll`.

```c
int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK);

struct itimerspec ts = {
    .it_interval = {1, 0},  // repeat every 1 second
    .it_value    = {1, 0},  // first expiry in 1 second
};
timerfd_settime(tfd, 0, &ts, NULL);

// In epoll loop: read(tfd) returns number of expirations missed
uint64_t expirations;
read(tfd, &expirations, 8);
```

---

## 10. pidfd

**Source:** `kernel/pid.c`

A file descriptor referring to a process by identity (not PID number). Immune to PID reuse races.

```c
int pidfd = pidfd_open(pid, 0);

// Wait for process to exit (like waitpid but race-free)
waitid(P_PIDFD, pidfd, &info, WEXITED);

// Send signal (race-free)
pidfd_send_signal(pidfd, SIGTERM, NULL, 0);

// Works in epoll: becomes readable on process exit
```

---

## 11. io_uring

**Source:** `io_uring/`

A high-performance async I/O framework using **two shared ring buffers** between kernel and userspace. Eliminates per-operation syscall overhead.

```
           Userspace                    Kernel
┌──────────────────────┐     ┌──────────────────────────┐
│  Submission Queue    │────►│  io_uring kernel thread  │
│  (SQ ring)           │     │  or task context         │
│  [ sqe0 ][ sqe1 ].. │     │                          │
│                      │◄────│  Completion Queue        │
│  Completion Queue    │     │  (CQ ring)               │
│  (CQ ring)           │     │  [ cqe0 ][ cqe1 ]...    │
└──────────────────────┘     └──────────────────────────┘

Submission Queue Entry (sqe):
  { opcode, fd, buf, len, offset, flags, user_data }

Completion Queue Entry (cqe):
  { user_data, result, flags }
```

### Supported Operations

```
IORING_OP_READ / WRITE       — file I/O
IORING_OP_RECV / SEND        — socket I/O
IORING_OP_ACCEPT             — accept connections
IORING_OP_CONNECT            — connect
IORING_OP_OPENAT / CLOSE     — file management
IORING_OP_STATX              — file stat
IORING_OP_SPLICE / TEE       — zero-copy data movement
IORING_OP_SENDMSG / RECVMSG  — vectored socket I/O
IORING_OP_POLL_ADD           — poll a file descriptor
IORING_OP_TIMEOUT            — link timeout to other ops
```

### Modes

| Mode | Description |
|------|-------------|
| Default | syscall to submit, polling for completions |
| `IORING_SETUP_SQPOLL` | Kernel thread polls SQ — zero syscalls in steady state |
| `IORING_SETUP_IOPOLL` | Poll completion from block device — lowest latency for NVMe |

---

## Choosing the Right IPC Mechanism

| Scenario | Recommended |
|----------|------------|
| Simple parent→child data flow | Pipe |
| Unrelated processes, message-oriented | Unix domain socket (`SOCK_DGRAM`) |
| Unrelated processes, stream | Unix domain socket (`SOCK_STREAM`) |
| Large data, zero-copy | Shared memory + futex/semaphore |
| Priority-ordered messages | POSIX MQ |
| Event notification in epoll loop | eventfd |
| Async file/socket I/O | io_uring |
| Signal handling in event loop | signalfd |
| Race-free process management | pidfd |
| FD passing between processes | Unix socket + `SCM_RIGHTS` |

---

## Performance Comparison

```
Bandwidth (approximate, single core):
  Shared memory    ~50 GB/s  (memory bandwidth limited)
  Unix socket      ~10 GB/s
  Pipe             ~8 GB/s
  io_uring         ~5 GB/s  (NVMe storage bound)
  TCP loopback     ~8 GB/s

Latency (approximate):
  Shared memory + futex  ~100-200 ns
  Unix socket            ~2-5 µs
  Pipe                   ~3-6 µs
  TCP loopback           ~5-15 µs
```

---

## Key Source Files

| File | Purpose |
|------|---------|
| `fs/pipe.c` | Pipe and FIFO implementation |
| `net/unix/af_unix.c` | Unix domain socket |
| `ipc/shm.c` | SysV shared memory |
| `mm/shmem.c` | tmpfs / POSIX shm backing |
| `kernel/futex/` | Futex implementation |
| `ipc/mqueue.c` | POSIX message queues |
| `ipc/sem.c` | SysV semaphores |
| `fs/eventfd.c` | eventfd |
| `fs/signalfd.c` | signalfd |
| `fs/timerfd.c` | timerfd |
| `kernel/pid.c` | pidfd |
| `io_uring/io_uring.c` | io_uring core |
| `include/uapi/linux/io_uring.h` | io_uring user-facing API |
