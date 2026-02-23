# Device Drivers & I/O

**Source:** `drivers/`

---

## Role

Device drivers are the bridge between the kernel and physical (or virtual) hardware. Every piece of hardware — NIC, disk, GPU, USB device, sensor — requires a driver that speaks the kernel's generic interface on one side and the device's specific protocol on the other.

---

## Driver Model Overview

Linux uses a unified **driver model** built around `kobject`, `device`, `driver`, and `bus` abstractions — all reflected in `/sys`.

```
┌─────────────────────────────────────────────────┐
│               Driver Model Core                 │
│   (kobject, kset, kref, uevent, sysfs)          │
└────────┬────────────────────────────────────────┘
         │
    ┌────┴────────────────────────────────────────┐
    │                  BUS                        │
    │   PCI-e │ USB │ I2C │ SPI │ Platform │ ACPI │
    └────┬────────────────────────────────────────┘
         │ match()
    ┌────┴──────────┐       ┌────────────────────┐
    │    DEVICE     │◄─────►│      DRIVER        │
    │ (hardware id) │ probe()│ (handles device)  │
    └───────────────┘       └────────────────────┘
```

### Device–Driver Binding

```
1. Bus enumerates hardware → creates struct device with ID
2. Bus matches device ID against registered drivers
3. driver->probe(device) called → driver claims device
4. driver->remove(device) called on unplug / rmmod
```

---

## Driver Types

### Character Device

Accessed as a byte stream. Uses a `file_operations` struct.

```
struct file_operations {
    .open    = mydev_open,
    .read    = mydev_read,
    .write   = mydev_write,
    .ioctl   = mydev_ioctl,
    .release = mydev_close,
    .poll    = mydev_poll,
    .mmap    = mydev_mmap,
}
```

Examples: `tty`, keyboard/mouse input, `/dev/random`, GPU (DRM), sensors.

### Block Device

Provides random-access sector-oriented I/O. Integrates with the block layer for scheduling and caching.

```
struct block_device_operations {
    .open     = myblk_open,
    .release  = myblk_release,
    .ioctl    = myblk_ioctl,
    .submit_bio = myblk_submit_bio,   // blk-mq path
}
```

Examples: SATA/NVMe SSD, HDD, loop device, device mapper.

### Network Device

Does not use `read()`/`write()`. Instead uses `ndo_*` ops and `sk_buff`.

```
struct net_device_ops {
    .ndo_open          = mynic_open,
    .ndo_stop          = mynic_stop,
    .ndo_start_xmit    = mynic_xmit,   // TX
    .ndo_get_stats64   = mynic_stats,
    .ndo_set_rx_mode   = mynic_set_rx, // multicast
    .ndo_change_mtu    = mynic_change_mtu,
}
```

---

## Bus Subsystems

### PCI / PCIe

**Source:** `drivers/pci/`

Most high-speed devices (NIC, GPU, NVMe, sound card) connect via PCIe.

```
PCI enumeration (boot):
    BIOS / firmware scans PCI bus tree
        → assigns BARs (Base Address Registers) = memory-mapped register regions
        → sets IRQ routing
        → kernel: pci_scan_bus() → creates struct pci_dev per device

Driver registration:
    pci_register_driver(&mydriver)
        .id_table = { PCI_DEVICE(vendor_id, device_id), ... }
        .probe    = mydrv_probe   // called when ID matches
        .remove   = mydrv_remove
```

Key concepts:
- **BAR** — memory-mapped region for device registers; accessed via `ioread32()` / `iowrite32()`.
- **MSI / MSI-X** — PCI interrupt mechanism that avoids shared legacy IRQ lines.
- **SR-IOV** — Single-Root I/O Virtualization: one physical device appears as multiple Virtual Functions (VFs) for VMs.

### USB

**Source:** `drivers/usb/`

```
USB Host Controller (xHCI / EHCI)
    └── USB core
          ├── USB Hub Driver
          │     └── USB Device
          │           └── USB Interface
          │                 └── USB Class Driver
          │                       (HID, CDC-ACM, mass storage, audio...)
```

Drivers bind to **interfaces** (not whole devices). Transfer types:
- **Control** — setup/configuration
- **Bulk** — large data (mass storage)
- **Interrupt** — periodic polling (HID: keyboard, mouse)
- **Isochronous** — real-time streams (audio, video)

### I2C / SPI

**Source:** `drivers/i2c/`, `drivers/spi/`

Low-speed serial buses common on embedded / SoC platforms (sensors, displays, EEPROMs).

```
I2C Bus Master (adapter) → I2C slave device (chip)
    i2c_transfer(adapter, msgs, num) — blocking transfer

SPI Bus Master (controller) → SPI slave device
    spi_sync(spi_device, message) — full-duplex transfer
```

### Platform Bus

For devices described in **Device Tree** (ARM, RISC-V) or ACPI tables (x86) that don't self-enumerate.

```
Device Tree node:
    uart0: serial@48020000 {
        compatible = "ti,omap3-uart";
        reg = <0x48020000 0x400>;
        interrupts = <72>;
    };

→ platform_device created → matched to platform_driver by "compatible" string
→ driver->probe() called with resource info from DT
```

---

## Interrupt Handling

### IRQ Flow

```
Hardware asserts IRQ line
    │
    ▼
CPU saves registers, jumps to IDT handler
    │
    ▼
handle_irq() → irq_desc → action list
    │
    ├── irqreturn_t handler(irq, dev_id)   ← registered with request_irq()
    │     [top half: minimal work, acknowledge hardware]
    │
    └── schedule bottom half:
          ├── tasklet_schedule()  — SoftIRQ context, no sleep
          └── queue_work()        — workqueue, can sleep
```

### Threaded IRQs

```
request_threaded_irq(irq, quick_handler, thread_fn, flags, name, dev)
    quick_handler  — ACK hardware, wake thread
    thread_fn      — runs in dedicated kernel thread (can sleep, lock mutexes)
```

Used for most modern device drivers; avoids long-running code in IRQ context.

### IRQ Affinity

```
/proc/irq/N/smp_affinity    — CPU bitmask for IRQ N
/proc/irq/N/smp_affinity_list — human-readable form
```

Pin high-throughput NIC IRQs to specific CPUs to improve cache locality.

---

## DMA — Direct Memory Access

**Source:** `kernel/dma/`

Allows devices to read/write RAM without CPU involvement.

```
Driver allocates DMA buffer:
    virt_addr = dma_alloc_coherent(dev, size, &dma_addr, GFP_KERNEL)
        │
        ├── virt_addr — CPU-accessible virtual address
        └── dma_addr  — bus address given to device

Device fills buffer via DMA → CPU reads result (no copy)
```

### DMA Mapping Types

| Type | Use Case |
|------|----------|
| `dma_alloc_coherent` | Coherent (non-cached) buffer, always CPU-accessible |
| `dma_map_single` | Map existing buffer for one-shot DMA operation |
| `dma_map_sg` | Scatter-gather: map discontiguous pages as one DMA op |

### IOMMU

**Source:** `drivers/iommu/`

Hardware unit that provides DMA address translation and protection:

```
Device DMA address → IOMMU page tables → Physical RAM
```

- Prevents a buggy/malicious driver from DMA-ing to arbitrary physical memory.
- Required for safe device passthrough to VMs (VFIO).
- Intel VT-d, AMD-Vi, ARM SMMU.

---

## Block Layer Deep Dive

**Source:** `block/`

### blk-mq — Multi-Queue Block Layer

```
CPU 0                     CPU 1
  │                         │
  ▼                         ▼
SW queue 0              SW queue 1    (per-CPU software staging queues)
  │                         │
  └──────────┬──────────────┘
             ▼
         HW queue 0  HW queue 1  ...  (per NVMe queue / SATA port)
             │
             ▼
          NVMe / AHCI driver
```

NVMe SSDs have 32–64+ hardware queues. blk-mq keeps each CPU's I/O on its own queue, minimizing lock contention.

### I/O Schedulers

| Scheduler | Best For |
|-----------|----------|
| `none` | NVMe SSDs (hardware already reorders) |
| `mq-deadline` | HDDs, mixed read/write; enforces deadlines |
| `bfq` | Desktop / laptop; fair per-process bandwidth |
| `kyber` | Low-latency; targets configurable read/write latency |

```
cat /sys/block/sda/queue/scheduler
echo mq-deadline > /sys/block/sda/queue/scheduler
```

### bio — Block I/O Request

```
bio {
    ├── bi_bdev     — target block device
    ├── bi_iter     — current position (sector, size)
    ├── bi_vcnt     — number of bvec entries
    ├── bi_io_vec[] — array of (page, offset, len) — scatter-gather
    └── bi_end_io   — completion callback
}
```

`submit_bio(bio)` → I/O scheduler → device driver → hardware.

---

## Power Management

**Source:** `drivers/base/power/`, `kernel/power/`

### Runtime PM

Devices can be suspended when idle:

```
pm_runtime_enable(dev)
pm_runtime_get_sync(dev)   — wake device before use
pm_runtime_put(dev)        — allow device to sleep when done
```

The `runtime_suspend` / `runtime_resume` callbacks are defined per driver.

### System Suspend / Resume

```
echo mem > /sys/power/state   — suspend to RAM (S3)
echo disk > /sys/power/state  — hibernate (S4)

Sequence:
  freeze processes
  → syscore_suspend()
  → device driver .suspend() (leaf → root)
  → CPU goes to low power state
  → (resume)
  → device driver .resume() (root → leaf)
  → thaw processes
```

### CPU Frequency Scaling (`cpufreq`)

**Source:** `drivers/cpufreq/`

```
/sys/devices/system/cpu/cpu0/cpufreq/
    ├── scaling_governor        — performance | powersave | schedutil | ondemand
    ├── scaling_cur_freq        — current frequency
    ├── scaling_available_frequencies
    └── cpuinfo_max_freq
```

`schedutil` governor directly uses CFS scheduler load signals to set frequency.

---

## GPU / DRM

**Source:** `drivers/gpu/drm/`

The Direct Rendering Manager (DRM) is the kernel subsystem for GPU access.

```
Userspace (Mesa / Vulkan / OpenGL)
    │  ioctl on /dev/dri/cardN
    ▼
DRM core
    ├── KMS (Kernel Mode Setting) — display pipeline (crtc, encoder, connector)
    ├── GEM (Graphics Execution Manager) — GPU memory objects
    └── Driver (amdgpu, i915, nouveau, virtio-gpu)
          └── GPU ring buffer submission
```

---

## Storage Protocol Stack

```
Application
    │ read() / write()
    ▼
VFS + Page Cache
    │ bio
    ▼
Block Layer (blk-mq, scheduler)
    │
    ├── NVMe driver    → PCIe → NVMe SSD
    ├── AHCI driver    → SATA → HDD/SSD
    ├── virtio-blk     → virtio bus → VM hypervisor
    └── iSCSI / FC     → network → SAN
```

---

## Character Device Registration

```c
// Allocate device number
alloc_chrdev_region(&dev_num, 0, 1, "mydev");

// Initialize and add cdev
cdev_init(&my_cdev, &fops);
cdev_add(&my_cdev, dev_num, 1);

// Create /dev/mydev entry
class = class_create(THIS_MODULE, "mydev");
device_create(class, NULL, dev_num, NULL, "mydev");
```

---

## Relevant `/sys` Paths

| Path | Contents |
|------|----------|
| `/sys/bus/pci/devices/` | All PCI devices with IDs and BARs |
| `/sys/class/net/` | Network interfaces |
| `/sys/class/block/` | Block devices |
| `/sys/block/sda/queue/` | Scheduler, read-ahead, nr_requests |
| `/sys/devices/system/cpu/` | CPU topology, frequency, idle states |
| `/proc/interrupts` | IRQ counts per CPU per device |
| `/proc/iomem` | Physical memory map including device BARs |

---

## Key Source Files

| File | Purpose |
|------|---------|
| `drivers/base/core.c` | Device model core (device_add, driver binding) |
| `drivers/pci/probe.c` | PCI bus scanning and device creation |
| `block/blk-mq.c` | Multi-queue block layer |
| `block/elevator.c` | I/O scheduler framework |
| `kernel/dma/mapping.c` | DMA mapping API |
| `drivers/iommu/` | IOMMU drivers (VT-d, AMD-Vi) |
| `drivers/gpu/drm/` | DRM/KMS GPU subsystem |
| `drivers/net/ethernet/` | Ethernet NIC drivers |
| `drivers/nvme/` | NVMe driver |
| `include/linux/device.h` | `device`, `driver`, `bus_type` definitions |
| `include/linux/interrupt.h` | `request_irq`, `tasklet`, `workqueue` APIs |
