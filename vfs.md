# Virtual File System (VFS)

**Source:** `fs/`

---

## Role

The VFS is a kernel abstraction layer that provides a **single, uniform interface** for all file system types. Whether a file lives on ext4, NFS, a RAM-based tmpfs, or a virtual `/proc` tree — the same `open()`, `read()`, `write()`, `close()` calls work identically. The VFS defines the contract; each file system implements it.

---

## Architecture

```
User:  open("/mnt/data/file.txt", O_RDONLY)
              │
              ▼
        ┌─────────────────────────────────────────────┐
        │                  VFS Layer                  │
        │   path resolution → dentry → inode → file  │
        └──────────────┬──────────────────────────────┘
                       │   dispatch via inode/file ops
          ┌────────────┼──────────────────────────────┐
          ▼            ▼                              ▼
       ext4          tmpfs                           nfs
   (disk-backed)  (RAM-backed)               (network-backed)
          │
          ▼
     Block Layer → NVMe / SATA driver
```

---

## Core VFS Objects

### 1. `inode` — File Metadata

Represents a file's identity and metadata. One inode per file, independent of how many names (hard links) point to it.

```
inode {
    ├── i_ino           — inode number (unique per filesystem)
    ├── i_mode          — file type + permissions (S_IFREG, S_IFDIR...)
    ├── i_uid / i_gid   — owner
    ├── i_size          — file size in bytes
    ├── i_atime/mtime/ctime
    ├── i_nlink         — hard link count
    ├── i_blocks        — disk blocks used
    ├── i_sb            — pointer to superblock
    └── i_op            — inode operations (create, lookup, mkdir, unlink...)
}
```

### 2. `dentry` — Directory Entry (Path Component)

Caches the mapping from a **name** to an **inode**. Dentries form a tree that mirrors the directory hierarchy.

```
dentry {
    ├── d_name          — filename component
    ├── d_inode         — inode this name points to (NULL if negative)
    ├── d_parent        — parent dentry
    ├── d_subdirs       — child dentries list
    ├── d_sb            — superblock
    └── d_op            — dentry operations (hash, compare, revalidate...)
}
```

**Negative dentry**: a cached "this name does not exist" entry — prevents repeated failed lookups.

### 3. `file` — Open File Description

Created per `open()` call. Multiple `file` structs can point to the same inode (multiple opens).

```
file {
    ├── f_path          — (dentry, vfsmount) — where this file is
    ├── f_inode         — shortcut to inode
    ├── f_op            — file operations (read, write, mmap, ioctl, poll...)
    ├── f_pos           — current file offset
    ├── f_flags         — O_RDONLY, O_NONBLOCK, etc.
    └── f_count         — reference count (dup, fork share the same file)
}
```

### 4. `super_block` — Filesystem Instance

One per mounted filesystem. Holds filesystem-wide metadata.

```
super_block {
    ├── s_type          — filesystem type (ext4_fs_type, etc.)
    ├── s_blocksize     — block size
    ├── s_maxbytes      — max file size
    ├── s_root          — root dentry
    ├── s_op            — superblock ops (sync_fs, statfs, remount...)
    └── s_fs_info       — private fs data (e.g., ext4_sb_info)
}
```

---

## Path Resolution

```
open("/home/user/file.txt")
      │
      ▼
namei() / path_lookupat()
      │
      ├── start at "/" dentry (or CWD for relative)
      ├── for each component ("home", "user", "file.txt"):
      │     ├── check dentry cache (dcache)  ← fast path
      │     ├── cache miss → call inode->i_op->lookup()
      │     ├── follow symlinks (with loop detection)
      │     └── check mount points (cross filesystem boundary)
      └── return dentry for "file.txt"
```

**Mount points** are transparent: when path resolution crosses one, the kernel switches to the root dentry of the mounted filesystem.

---

## File Operations Flow

```
read(fd, buf, count)
    │
    ▼
fdget(fd) → struct file
    │
    ▼
file->f_op->read_iter()   [dispatch to filesystem]
    │
    ├── generic_file_read_iter()   [most disk FSes]
    │     │
    │     ▼
    │   Page Cache lookup (find_get_page)
    │     ├── HIT  → copy_to_user() from cached page
    │     └── MISS → readpage() → block I/O → insert into cache → copy
    │
    └── filesystem-specific (proc, sysfs return generated data)
```

---

## Page Cache

The page cache sits between VFS and block storage. It is shared between file I/O and `mmap`.

```
                    ┌────────────────────┐
  read() / mmap()  →│    Page Cache      │← write() marks dirty
                    │  (inode + offset   │
                    │   indexed)         │
                    └────────┬───────────┘
                             │ writeback (kworker/pdflush)
                             ▼
                       Block Layer → Disk
```

- Pages are identified by `(inode, page_index)`.
- `msync()` / `fsync()` force dirty pages to disk.
- `O_DIRECT` bypasses the page cache entirely (DMA directly to user buffer).
- `O_SYNC` / `O_DSYNC` flush after every write.

---

## Mount Namespace & Mount Table

```
mount(device, mountpoint, fstype, flags)
    │
    ▼
vfs_kern_mount()
    │
    ├── alloc super_block
    ├── call fstype->mount() → reads disk superblock (for disk FSes)
    └── attach to mountpoint dentry in mount tree

Mount tree (per mount namespace):
  / (rootfs)
  ├── /proc  (procfs)
  ├── /sys   (sysfs)
  ├── /dev   (devtmpfs)
  ├── /tmp   (tmpfs)
  └── /mnt/usb  (vfat)
```

Each **mount namespace** (`CLONE_NEWNS`) has its own independent mount table — the basis for container filesystem isolation.

---

## Filesystem Types

### Disk-Backed

| FS | Key Feature |
|----|-------------|
| **ext4** | Journaling, extents, widely compatible, default on many distros |
| **xfs** | High-performance, excellent for large files and parallel I/O |
| **btrfs** | CoW, snapshots, checksumming, RAID, subvolumes |
| **f2fs** | Flash-friendly (wear leveling awareness) |
| **vfat / exFAT** | Interoperability with Windows / USB drives |

### Network / Distributed

| FS | Key Feature |
|----|-------------|
| **NFS** | UNIX-native network filesystem |
| **CIFS / SMB** | Windows-compatible network shares |
| **Ceph (cephfs)** | Distributed, scalable, POSIX-compliant |
| **GlusterFS** | User-space distributed FS (via FUSE) |
| **9P / virtio-fs** | VM guest-host filesystem sharing |

### Virtual / Pseudo

| FS | Purpose |
|----|---------|
| **procfs** (`/proc`) | Process state, kernel tunables, network stats |
| **sysfs** (`/sys`) | Device tree, driver parameters, power management |
| **tmpfs** | RAM-backed; used for `/tmp`, `/dev/shm`, container overlays |
| **devtmpfs** | Automatically populates `/dev` entries |
| **cgroupfs** | cgroup hierarchy exposed as a file tree |
| **debugfs** | Kernel debugging information |
| **tracefs** | ftrace / eBPF trace interface |
| **bpffs** | Pinned eBPF maps and programs |
| **overlayfs** | Union mount of upper+lower dirs (container image layers) |

---

## OverlayFS — Container Layer Model

```
  Upper layer (writable — container writes)
  Lower layer (read-only — container image)
       │
       ▼
  Merged view (what the container sees)

  Read existing file  → served from lower (no copy)
  Write existing file → copy-up to upper, then write there
  Delete file         → whiteout entry created in upper
```

Used by Docker, containerd, and Podman for image layering.

---

## Block Layer

**Source:** `block/`

Translates VFS I/O requests into hardware commands.

```
VFS read/write request
      │
      ▼
  submit_bio()
      │
      ▼
  I/O Scheduler (blk-mq)
    ├── none    — pass through immediately
    ├── mq-deadline — deadline-based (good for HDDs)
    └── bfq     — budget fair queueing (good for desktop)
      │
      ▼
  Request Queue (per device)
      │
      ▼
  Device Driver (NVMe, AHCI, virtio-blk)
      │
      ▼
  Hardware (SSD, HDD, loop device)
```

### Device Mapper

A generic framework for layering block devices:

| Target | Use Case |
|--------|----------|
| `dm-crypt` | Full-disk encryption (LUKS) |
| `dm-thin` | Thin provisioning / snapshots |
| `dm-cache` | SSD caching for HDDs |
| `dm-multipath` | I/O failover across multiple paths to same device |
| `dm-raid` | Software RAID on top of device mapper |

---

## `/proc` Filesystem Internals

`/proc` entries are **not real files** — they are kernel callbacks that generate data on read.

```
cat /proc/meminfo
    │
    ▼
proc_meminfo_show()  (fs/proc/meminfo.c)
    │  reads mm stats from kernel variables
    ▼
returns formatted text
```

Key entries:

| Path | Source |
|------|--------|
| `/proc/PID/maps` | Process VMA table |
| `/proc/PID/fd/` | Open file descriptors (symlinks) |
| `/proc/net/dev` | Network interface statistics |
| `/proc/sys/` | sysctl knobs (writable) |
| `/proc/interrupts` | IRQ counters per CPU |
| `/proc/buddyinfo` | Buddy allocator free lists per zone |

---

## `sysfs` Filesystem Internals

`/sys` reflects the **kernel object (kobject) hierarchy** — every device, driver, and bus appears here.

```
/sys/
  ├── bus/pci/devices/0000:00:1f.2/    ← PCI device
  ├── class/net/eth0/                  ← network interface
  │     ├── speed                      ← read: link speed
  │     └── mtu                        ← read/write: MTU
  ├── block/sda/queue/scheduler        ← I/O scheduler selection
  └── kernel/mm/transparent_hugepage/  ← THP settings
```

---

## FUSE — Filesystem in Userspace

**Source:** `fs/fuse/`

Allows implementing filesystems in userspace (e.g., sshfs, encfs, s3fs).

```
VFS → fuse kernel module → /dev/fuse → userspace daemon
                                              │
                                         processes request
                                              │
                                         replies via /dev/fuse
```

---

## Key Source Files

| File | Purpose |
|------|---------|
| `fs/namei.c` | Path resolution (`path_lookupat`, symlink following) |
| `fs/inode.c` | Inode cache management |
| `fs/dcache.c` | Dentry cache (dcache) |
| `fs/file.c` | File descriptor table management |
| `fs/super.c` | Superblock lifecycle |
| `mm/filemap.c` | Page cache read/write |
| `block/blk-mq.c` | Multi-queue block layer |
| `fs/overlayfs/` | OverlayFS implementation |
| `fs/proc/` | procfs implementation |
| `fs/sysfs/` | sysfs implementation |
| `include/linux/fs.h` | `inode`, `file`, `super_block`, `dentry` definitions |
