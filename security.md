# Security Subsystem

**Source:** `security/`

---

## Role

The kernel security subsystem enforces access control policies, reduces the attack surface, and provides the infrastructure for mandatory access control (MAC), capability-based privilege, namespace isolation, syscall filtering, and cryptographic services.

---

## Architecture

```
System Call Entry
    │
    ▼
┌───────────────────────────────────────────────────────┐
│              Linux Security Module (LSM)              │
│  Hooks inserted at every security-relevant operation  │
│                                                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ SELinux  │  │ AppArmor │  │   BPF    │  (stacked) │
│  └──────────┘  └──────────┘  └──────────┘            │
└───────────────────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────┐
│   DAC (Unix permissions + ACLs)       │
│   Capabilities                        │
│   Seccomp                             │
│   Namespaces + Cgroups                │
└───────────────────────────────────────┘
```

Security decisions are layered: **DAC first**, then **LSM**. Any layer can deny; none can grant more than DAC allows.

---

## 1. Discretionary Access Control (DAC)

The classic Unix permission model.

### File Permissions

```
-rwxr-xr--  1  alice  staff  4096  file.txt
  │││ │││ │││
  ││└─┘ └─┘└─── other:  r--
  │└────┘ └──── group:  r-x
  └──────────── owner:  rwx

Permission bits:
  r = read     (4)
  w = write    (2)
  x = execute  (1)

Special bits:
  setuid  (4000) — run as file owner's UID
  setgid  (2000) — run as file group's GID  /  new files inherit group
  sticky  (1000) — only owner can delete in directory (e.g., /tmp)
```

### POSIX ACLs

Extend Unix permissions with per-user and per-group entries:

```
setfacl -m u:bob:rw file.txt
getfacl file.txt
# user::rw-  user:bob:rw-  group::r--  other::---
```

### UID / GID

- Process credentials: **real UID** (who you are), **effective UID** (what you can do), **saved UID** (can revert to).
- `setuid` programs (e.g., `sudo`, `passwd`) temporarily elevate effective UID to 0.

---

## 2. Capabilities

**Source:** `include/uapi/linux/capability.h`

Splits root's omnipotence into ~40 discrete privileges. A process only needs the specific capability required — not full root.

```
CAP_NET_ADMIN     — configure interfaces, routing, TC, firewall
CAP_NET_BIND_SERVICE — bind to ports < 1024
CAP_SYS_ADMIN     — mount, ioctl, ptrace, many others (effectively root)
CAP_SYS_PTRACE    — ptrace any process
CAP_SYS_MODULE    — load/unload kernel modules
CAP_DAC_OVERRIDE  — bypass file permission checks
CAP_KILL          — send signals to any process
CAP_SETUID        — change UID arbitrarily
CAP_AUDIT_WRITE   — write to kernel audit log
CAP_PERFMON       — use perf / eBPF for profiling
CAP_BPF           — load privileged eBPF programs
```

### Capability Sets (per-task)

| Set | Description |
|-----|-------------|
| `permitted` | Maximum set this process can have |
| `effective` | Currently active capabilities |
| `inheritable` | Passed to exec'd child |
| `bounding` | Hard limit; caps can only be dropped, never added |
| `ambient` | Passed to non-setcap executables across exec |

```
capsh --print         # show current capabilities
setcap cap_net_raw+ep /usr/bin/ping   # grant CAP_NET_RAW to binary
```

---

## 3. Linux Security Module (LSM)

**Source:** `security/security.c`

A framework of **hooks** embedded throughout the kernel. Each hook is a function call that LSM modules can register callbacks for.

```
do_open():
    ├── [DAC check: inode permissions]
    └── security_file_open(file)       ← LSM hook
              ├── selinux_file_open()
              └── apparmor_file_open()
                      └── return 0 (allow) or -EACCES (deny)
```

Multiple LSMs can be stacked (e.g., SELinux + BPF LSM simultaneously).

### LSM Hook Examples

| Hook | When Called |
|------|-------------|
| `security_inode_create` | Creating a file |
| `security_file_open` | Opening a file |
| `security_socket_connect` | TCP/UDP connect |
| `security_bprm_check` | Before exec |
| `security_task_kill` | Sending a signal |
| `security_capable` | Capability check |

---

## 4. SELinux

**Source:** `security/selinux/`

Mandatory Access Control based on **labels** and **policies**. Every object (file, socket, process) has a **security context**. The policy defines what contexts can interact.

```
Security context:  user:role:type:level
  e.g.            system_u:system_r:httpd_t:s0
```

### Type Enforcement

```
Policy rule:
  allow httpd_t httpd_log_t : file { read write append };

  ┌──────────────┐         ┌────────────────────────┐
  │  httpd_t     │ ──────► │  httpd_log_t           │
  │ (web server  │ read/   │ (/var/log/httpd/*.log) │
  │  process)    │ write   └────────────────────────┘
  └──────────────┘
```

### Modes

| Mode | Behavior |
|------|----------|
| `enforcing` | Policy violations are blocked and logged |
| `permissive` | Violations are only logged (useful for policy development) |
| `disabled` | SELinux not active |

```
getenforce
setenforce 0     # switch to permissive (temporary)
```

AVC (Access Vector Cache) logs denials to `/var/log/audit/audit.log`. `audit2allow` converts logs to policy rules.

---

## 5. AppArmor

**Source:** `security/apparmor/`

Profile-based MAC. Restricts programs based on **file paths** and capabilities — simpler to configure than SELinux.

```
Profile for nginx:
/usr/sbin/nginx {
    capability net_bind_service,
    /var/www/**  r,
    /var/log/nginx/** w,
    /etc/nginx/** r,
    network inet stream,
    deny /etc/shadow r,
}
```

### Modes

| Mode | Behavior |
|------|----------|
| `enforce` | Denies and logs policy violations |
| `complain` | Logs only — used to build profiles |
| `unconfined` | No restrictions |

```
aa-status               # show loaded profiles
aa-genprof /path/to/bin # generate profile interactively
```

---

## 6. Seccomp

**Source:** `kernel/seccomp.c`

Restricts the **syscalls** a process is allowed to make. Reduces kernel attack surface — a compromised process cannot call dangerous syscalls.

### Strict Mode

Only `read`, `write`, `exit`, `sigreturn` allowed. All others → SIGKILL.

### BPF Filter Mode

A BPF program is loaded to evaluate each syscall invocation:

```
Filter receives:  { syscall_nr, args[0..5], arch }
Filter returns:
    SECCOMP_RET_ALLOW   — permit
    SECCOMP_RET_KILL    — kill process
    SECCOMP_RET_TRAP    — send SIGSYS
    SECCOMP_RET_ERRNO   — return error code
    SECCOMP_RET_TRACE   — notify tracer (ptrace / seccomp-unotify)
```

Used by: Docker containers, Chrome/Firefox sandboxes, systemd (`SystemCallFilter=`), OpenSSH.

```
seccomp-tools dump /usr/bin/chrome   # show Chrome's seccomp filter
```

---

## 7. Namespaces

**Source:** `kernel/nsproxy.c`, individual `*_namespace.c` files

Namespaces **virtualize global resources** so a group of processes sees an isolated view.

| Namespace | Flag | Isolates |
|-----------|------|---------|
| PID | `CLONE_NEWPID` | Process IDs (container gets its own PID 1) |
| Network | `CLONE_NEWNET` | Interfaces, routes, iptables, sockets |
| Mount | `CLONE_NEWNS` | Filesystem mount table |
| UTS | `CLONE_NEWUTS` | Hostname and NIS domain name |
| IPC | `CLONE_NEWIPC` | SysV IPC, POSIX MQ |
| User | `CLONE_NEWUSER` | UID/GID mappings (unprivileged containers) |
| Cgroup | `CLONE_NEWCGROUP` | Cgroup root view |
| Time | `CLONE_NEWTIME` | System clock offsets (Linux 5.6+) |

### User Namespaces

Allow a non-root user to create namespaces and appear as root inside them:

```
newuidmap PID 0 1000 1    # map container UID 0 → host UID 1000
newgidmap PID 0 1000 1
```

Foundation for **rootless containers** (Podman, rootless Docker).

---

## 8. Integrity Subsystem (IMA / EVM)

**Source:** `security/integrity/`

### IMA — Integrity Measurement Architecture

- Measures (hashes) files at access time.
- Extends TPM PCRs — tamper-evident audit trail.
- Can **appraise** — refuse execution if hash doesn't match stored value.

```
/sys/kernel/security/ima/ascii_runtime_measurements
  # sha256 hash of every executed file
```

### EVM — Extended Verification Module

- Protects file metadata (owner, permissions, xattrs) with an HMAC.
- Prevents offline tampering of files even when the kernel isn't running.

---

## 9. Crypto API

**Source:** `crypto/`

In-kernel cryptographic framework used by dm-crypt, TLS, IPsec, CIFS, eCryptfs, and more.

```
Algorithms exposed via:
  struct crypto_skcipher   — symmetric encryption (AES-CBC, AES-XTS, ChaCha20)
  struct crypto_ahash      — async hashing (SHA-256, SHA-3, BLAKE2)
  struct crypto_aead       — authenticated encryption (AES-GCM, ChaCha20-Poly1305)
  struct crypto_akcipher   — asymmetric (RSA, ECDSA)
  struct crypto_rng        — random number generation

Hardware acceleration:
  AES-NI (x86), ARMv8 crypto extensions, Intel QAT, CCP (AMD)
  → registered as higher-priority implementations of the same algorithm
```

---

## 10. Audit Subsystem

**Source:** `kernel/audit*.c`

Records security-relevant events to a userspace daemon (`auditd`).

```
Audit events:
  SYSCALL — syscall entry/exit with result
  PATH    — file path accessed
  EXECVE  — program execution with arguments
  USER_*  — login, sudo, su events

auditctl -a always,exit -F arch=b64 -S open -k file_open
ausearch -k file_open
```

---

## Privilege Escalation — Defense in Depth

```
Attacker exploits bug in process X
         │
         ├── Seccomp blocks dangerous syscalls
         ├── Capabilities: process has no CAP_SYS_ADMIN
         ├── SELinux/AppArmor: policy denies access to sensitive files
         ├── Namespaces: no access to host network/filesystem
         ├── Cgroups: limited CPU/memory (limits impact of resource exhaustion)
         └── SMEP/SMAP: CPU prevents kernel executing/reading user memory
```

---

## Kernel Self-Protection (KSPP)

Hardware and software mitigations compiled into the kernel:

| Feature | Protects Against |
|---------|-----------------|
| `SMEP` | Kernel executing userspace code |
| `SMAP` | Kernel reading userspace memory without `copy_from_user` |
| `KASLR` | ASLR for kernel text/data/stack |
| `KPTI` | Meltdown mitigation (kernel page table isolation) |
| `CFI` | Control-flow integrity (Clang CFI) |
| `FORTIFY_SOURCE` | Buffer overflow detection in string ops |
| `STACKPROTECTOR` | Stack canary overwrite detection |
| `INIT_ON_ALLOC` | Zero memory on allocation (information leak prevention) |
| `RANDSTRUCT` | Randomize kernel struct layout |
| `LOCKDOWN` | Restrict certain root operations when Secure Boot active |

---

## Key Source Files

| File | Purpose |
|------|---------|
| `security/security.c` | LSM hook dispatch |
| `security/selinux/` | SELinux implementation |
| `security/apparmor/` | AppArmor implementation |
| `kernel/seccomp.c` | Seccomp BPF filter |
| `kernel/capability.c` | Capability checks |
| `kernel/nsproxy.c` | Namespace management |
| `security/integrity/ima/` | IMA measurement and appraisal |
| `crypto/` | Cryptographic algorithm library |
| `kernel/audit.c` | Audit framework |
| `include/linux/lsm_hooks.h` | All LSM hook definitions |
| `include/uapi/linux/capability.h` | Capability constants |
