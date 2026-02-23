# Memory Management

**Source:** `mm/`

---

## Role

Controls every byte of physical and virtual memory in the system — allocation, mapping, protection, reclaim, and swap. Bridges the gap between the hardware MMU and every other kernel subsystem that needs memory.

---

## Core Concepts

### Physical vs Virtual Memory

```
Virtual Address Space (per process)         Physical RAM
┌──────────────────────────────┐            ┌───────────┐
│  0xFFFF_FFFF_FFFF (kernel)   │──┐         │  page 0   │
│  ...                         │  │  page   │  page 1   │
│  stack (grows ↓)             │  │  tables │  ...      │
│  ...                         │  └────────►│  page N   │
│  heap  (grows ↑)             │            └───────────┘
│  .bss / .data / .text        │
│  0x0000_0000_0000            │
└──────────────────────────────┘
```

- Every process has its own virtual address space managed via **page tables**.
- The MMU translates virtual → physical using these tables; the TLB caches hot entries.
- The kernel's own virtual region is **identical in all processes** — mapped in the upper half.

---

## Key Data Structures

### `mm_struct` — Address Space Descriptor

```
mm_struct {
    ├── pgd                  — top-level page table (cr3 on x86)
    ├── mmap (linked list)   — list of VMAs
    ├── mm_mt (maple tree)   — VMA tree for fast lookup
    ├── start_code/end_code  — .text boundaries
    ├── start_stack          — stack base
    ├── brk                  — heap top (moved by brk(2))
    └── rss_stat             — resident set size counters
}
```

### `vm_area_struct` (VMA) — A Contiguous Mapped Region

```
VMA {
    ├── vm_start / vm_end    — virtual address range
    ├── vm_flags             — VM_READ, VM_WRITE, VM_EXEC, VM_SHARED...
    ├── vm_pgoff             — offset into backing file (if file-mapped)
    ├── vm_file              — backing file (NULL for anonymous)
    └── vm_ops               — fault(), map_pages(), close()...
}
```

### `struct page` — A Physical Page Frame

```
page {
    ├── flags               — PG_locked, PG_dirty, PG_uptodate, PG_slab...
    ├── _refcount           — reference count
    ├── _mapcount           — number of page table entries pointing here
    ├── lru                 — LRU list linkage (for reclaim)
    └── private             — subsystem-specific (e.g., buffer_head ptr)
}
```

---

## Physical Memory Allocation

### Buddy Allocator

**Source:** `mm/page_alloc.c`

Manages physical pages in **power-of-two** sized blocks (order 0 = 1 page, order 11 = 2048 pages).

```
Free lists (per NUMA node, per zone, per order):

  order 0:  [page]  [page]  [page] ...
  order 1:  [page,page]  [page,page] ...
  order 2:  [page×4] ...
  ...
  order 11: [page×2048] ...

Allocation of 3 pages:
  1. Round up to order 2 (4 pages)
  2. Take from order-2 free list
  3. Leftover page goes to order-0 list
```

**Zones** partition physical RAM:

| Zone | Range (x86-64) | Purpose |
|------|---------------|---------|
| `ZONE_DMA` | < 16 MB | Legacy ISA DMA devices |
| `ZONE_DMA32` | < 4 GB | 32-bit DMA capable devices |
| `ZONE_NORMAL` | rest | General kernel use |
| `ZONE_MOVABLE` | configurable | Hot-pluggable / huge page promotion |

### NUMA

On multi-socket systems each socket has its own memory **node**. The allocator prefers the node **local** to the CPU making the request to avoid costly cross-node memory access.

---

## Slab / SLUB Allocator

**Source:** `mm/slub.c`

Efficient allocator for frequently created/destroyed **kernel objects** (inodes, dentries, sk_buff, task_struct, etc.).

```
kmem_cache (e.g., "inode_cache"):
  ├── slab 0 (one or more pages)
  │     ├── [inode][inode][inode][FREE][inode]...
  ├── slab 1
  │     └── [FREE][inode][inode]...
  └── per-CPU cache (partial slabs for lock-free fast path)

kmalloc(size)  →  selects kmalloc-N cache by size bucket
kfree(ptr)     →  returns object to its cache
```

Benefits:
- Avoids external fragmentation from repeated alloc/free of same-sized objects.
- Per-CPU partial slabs eliminate most locking on fast path.

---

## Virtual Memory Areas & mmap

```
mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_ANONYMOUS|MAP_PRIVATE, -1, 0)
    │
    ▼
create new VMA in mm_struct
    │
    ▼
no physical pages yet (demand paging)
    │
    ▼
process accesses address → Page Fault
    │
    ├── Anonymous fault: alloc new page, zero it, map it
    └── File-backed fault: read page from disk into page cache, map it
```

### mmap Types

| Type | Flags | Behavior |
|------|-------|----------|
| Anonymous private | `MAP_ANONYMOUS|MAP_PRIVATE` | New zero pages; CoW on fork |
| File private | `MAP_PRIVATE` | File-backed; writes go to private CoW copy |
| File shared | `MAP_SHARED` | Writes go back to file (via page cache) |
| Huge page | `MAP_HUGETLB` | Backed by 2 MB / 1 GB huge pages |

---

## Page Fault Handling

```
CPU accesses unmapped/protected address
    │
    ▼
hardware raises #PF exception
    │
    ▼
do_page_fault() → handle_mm_fault()
    │
    ├── No VMA found         → SIGSEGV (segfault)
    ├── Permission violation → SIGSEGV or SIGBUS
    ├── Demand page (anon)   → alloc_page() + zero + map
    ├── File-backed          → read from page cache / disk
    └── CoW                  → copy page → remap → continue
```

---

## Page Cache

**Source:** `mm/filemap.c`

The page cache holds file data in RAM to avoid repeated disk reads. It is the **single copy** used by both file I/O and `mmap`.

```
read(fd, buf, n)
    │
    ▼
find_get_page(inode, page_index)
    ├── HIT  → copy from page cache → return
    └── MISS → read from disk → insert into page cache → copy → return

write(fd, buf, n)
    │
    ▼
write into page cache → mark page dirty → writeback thread flushes to disk
```

- **Writeback** is handled by `pdflush` / `kworker` threads via `wb_workfn()`.
- Dirty page limits: `/proc/sys/vm/dirty_ratio`, `dirty_background_ratio`.

---

## Memory Reclaim

**Source:** `mm/vmscan.c`

When free memory runs low, the kernel reclaims pages by:

```
kswapd (per NUMA node background thread)
    │
    ├── Scan LRU lists (active / inactive, anon / file)
    │     ├── File-backed clean  → simply discard (re-read from disk on demand)
    │     ├── File-backed dirty  → write back to disk first, then discard
    │     └── Anonymous          → move to swap device
    └── Repeat until enough free pages
```

### LRU Lists

```
active_anon   ←→  inactive_anon   →  swap
active_file   ←→  inactive_file   →  discard / writeback
```

Pages promoted (referenced) move to active list. Unreferenced pages age into inactive list and are eventually reclaimed.

### OOM Killer

When all reclaim attempts fail:

```
out_of_memory()
    │
    ▼
select_bad_process()
    │   scores each task:
    │   oom_score = RSS + pagetables + swap + child RSS
    │             - root bonus - oom_score_adj adjustment
    ▼
send SIGKILL to highest-scored task
```

Tunable per-process: `echo -1000 > /proc/PID/oom_score_adj` (never kill).

---

## Swap

```
Anonymous page → reclaim → swap_out()
    │
    ▼
swap_entry (encoded in PTE, not a physical address)
    │
    ▼
written to swap device / file

Next access → page fault → swap_in() → read from swap → restore mapping
```

- Multiple swap devices supported; priority-weighted round-robin.
- `zswap` compresses pages into a RAM pool before evicting to disk.
- `zram` provides a compressed RAM-based swap device.

---

## Huge Pages

### Static Huge Pages

Pre-allocated 2 MB (or 1 GB) pages reserved at boot. Accessed via `MAP_HUGETLB` or HugeTLB FS.

### Transparent Huge Pages (THP)

**Source:** `mm/huge_memory.c`

Automatically promotes contiguous 4 KB pages into a 2 MB huge page at fault time or via `khugepaged`.

```
/sys/kernel/mm/transparent_hugepage/enabled
  [always] madvise never
```

Benefits: fewer TLB entries → fewer TLB misses on large working sets.
Cost: higher memory waste (2 MB granularity), higher memory compaction overhead.

---

## Memory Compaction & Migration

- **Compaction** (`mm/compaction.c`): moves movable pages to create physically contiguous free regions for huge page allocation.
- **Migration** (`mm/migrate.c`): moves pages between NUMA nodes for better locality; also used by memory hot-unplug.

---

## Key Tunables (`/proc/sys/vm/`)

| Knob | Effect |
|------|--------|
| `overcommit_memory` | 0=heuristic, 1=always allow, 2=strict |
| `swappiness` | 0–200; bias toward reclaiming file vs anon pages |
| `dirty_ratio` | Max % of RAM that can be dirty before write stalls |
| `dirty_background_ratio` | % of RAM where background writeback starts |
| `min_free_kbytes` | Minimum free memory the kernel tries to maintain |
| `nr_hugepages` | Number of pre-allocated 2 MB huge pages |
| `oom_kill_allocating_task` | Kill the allocating task instead of OOM-scored task |

---

## Relevant `/proc` & `/sys` Entries

| Path | Contents |
|------|----------|
| `/proc/meminfo` | Total/free/cached/swap/slab sizes |
| `/proc/slabinfo` | Per-cache allocation statistics |
| `/proc/PID/maps` | VMA list for a process |
| `/proc/PID/smaps` | Detailed per-VMA memory accounting |
| `/proc/vmstat` | VM event counters (pgfaults, pswpin, etc.) |
| `/sys/kernel/mm/` | THP settings, NUMA balancing, ksm |

---

## Key Source Files

| File | Purpose |
|------|---------|
| `mm/page_alloc.c` | Buddy allocator, zone management |
| `mm/slub.c` | SLUB object allocator |
| `mm/mmap.c` | `mmap()` / `munmap()` implementation |
| `mm/memory.c` | Page fault handler, CoW, page table ops |
| `mm/filemap.c` | Page cache read/write paths |
| `mm/vmscan.c` | Page reclaim, LRU logic |
| `mm/swap.c` | Swap in/out coordination |
| `mm/huge_memory.c` | THP support |
| `mm/oom_kill.c` | OOM killer |
| `include/linux/mm_types.h` | `mm_struct`, `vm_area_struct`, `page` |
