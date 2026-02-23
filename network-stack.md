# Network Stack

**Source:** `net/`

---

## Role

The Linux network stack is a complete, modular implementation of the TCP/IP protocol suite — from the socket API used by applications down to hardware packet transmission. It also implements packet filtering, traffic shaping, and high-performance I/O paths like XDP.

---

## Layer Overview

```
User:  socket() → bind() → listen() → accept() → send() / recv()
                               │
    ┌──────────────────────────▼───────────────────────────────┐
    │          Socket Layer  (include/linux/net.h)             │
    │    AF_INET │ AF_INET6 │ AF_UNIX │ AF_PACKET │ AF_NETLINK │
    ├──────────────────────────────────────────────────────────┤
    │          Transport Layer  L4                             │
    │          TCP │ UDP │ SCTP │ DCCP │ QUIC (userspace)      │
    ├──────────────────────────────────────────────────────────┤
    │          Network Layer  L3                               │
    │          IPv4 │ IPv6 │ Routing │ ARP │ ICMP              │
    ├──────────────────────────────────────────────────────────┤
    │          Netfilter / nftables  (hooks at L3/L4)          │
    ├──────────────────────────────────────────────────────────┤
    │          Link Layer  L2                                  │
    │          Ethernet │ VLAN │ Bridge │ Bond │ VXLAN         │
    ├──────────────────────────────────────────────────────────┤
    │          Driver Layer                                    │
    │          e1000 │ mlx5 │ virtio-net │ ixgbe │ tun/tap    │
    └──────────────────────────────────────────────────────────┘
                  ↑                          ↑
              XDP (pre-driver)          TC (post-driver ingress)
```

---

## Core Data Structure: `sk_buff` (skb)

Every packet in the kernel is represented by an `sk_buff`. It is a contiguous metadata header with a pointer to the packet data buffer.

```
sk_buff {
    ├── head / data / tail / end    — buffer boundaries and current data window
    ├── len / data_len              — total packet size
    ├── protocol                   — Ethernet protocol type (ETH_P_IP, etc.)
    ├── sk                         — owning socket (if any)
    ├── dev                        — net_device this skb is on
    ├── tstamp                     — receive timestamp
    ├── cb[48]                     — per-layer private scratch space
    └── (headers accessed via skb_network_header, skb_transport_header...)
}

        head                                            end
         │                                               │
         ▼                                               ▼
┌────────┬──────────────────────────────────────┬───────┐
│headroom│  ETH │  IP │  TCP │  payload          │tailrm │
└────────┴───────▲─────────────────────────▲─────┴───────┘
                 data                      tail
```

Headroom / tailroom allow prepending/appending headers without copying.

---

## Socket Layer

**Source:** `net/socket.c`, `net/core/sock.c`

### Socket Families (AF_*)

| Family | Use Case |
|--------|----------|
| `AF_INET` | IPv4 TCP/UDP |
| `AF_INET6` | IPv6 |
| `AF_UNIX` | Local IPC (no network overhead) |
| `AF_PACKET` | Raw Ethernet frames (tcpdump, DPDK) |
| `AF_NETLINK` | Kernel↔userspace control (routing, netfilter, audit) |
| `AF_XDP` | Kernel-bypass receive with shared ring buffers |
| `AF_VSOCK` | VM↔host communication |

### Socket Types

| Type | Protocol | Behavior |
|------|----------|----------|
| `SOCK_STREAM` | TCP | Reliable, ordered, connection-oriented |
| `SOCK_DGRAM` | UDP | Unreliable, connectionless datagrams |
| `SOCK_RAW` | IP | Manual protocol header construction |
| `SOCK_SEQPACKET` | SCTP/UNIX | Reliable, message-boundary preserving |

### `struct sock` / `struct socket`

```
struct socket   — VFS-facing (file descriptor side)
    └── struct sock  — protocol-facing (inet_sock, tcp_sock, udp_sock...)

tcp_sock extends inet_sock extends inet_sock extends sock:
    sock → inet_sock → tcp_sock
              │              └── snd_una, rcv_nxt, cwnd, ssthresh...
              └── inet_daddr, inet_sport, inet_dport...
```

---

## TCP

**Source:** `net/ipv4/tcp*.c`

### Connection State Machine

```
CLOSED
  │  connect()              listen() + accept()
  ▼                                ▼
SYN_SENT ──SYN──►      ◄──SYN── SYN_RECV
  │        ◄──SYN+ACK──           │
  │        ──ACK──►               │
  ▼                               ▼
ESTABLISHED ◄──────────────► ESTABLISHED
  │  close()                      │  close()
  ▼                               ▼
FIN_WAIT_1 ──FIN──►         CLOSE_WAIT
FIN_WAIT_2 ◄──ACK──              │
TIME_WAIT  ◄──FIN──         LAST_ACK ──FIN──►
           ──ACK──►
CLOSED (after 2×MSL)             CLOSED
```

### Congestion Control

Pluggable via `tcp_congestion_ops`:

| Algorithm | Module | Behavior |
|-----------|--------|----------|
| **CUBIC** | `tcp_cubic` | Default; cubic window growth for high-BDP links |
| **BBR** | `tcp_bbr` | Bandwidth-based; models bottleneck BW and RTT |
| **RENO** | built-in | Classic AIMD — additive increase, multiplicative decrease |
| **DCTCP** | `tcp_dctcp` | Datacenter; uses ECN for fine-grained congestion |

Key variables:
- `cwnd` — congestion window (sender limit)
- `rwnd` — receiver advertised window (flow control)
- `ssthresh` — slow-start threshold
- `srtt` — smoothed RTT estimate

### TCP Buffers

```
/proc/sys/net/ipv4/tcp_rmem = min  default  max  (bytes, receiver)
/proc/sys/net/ipv4/tcp_wmem = min  default  max  (bytes, sender)
```

Auto-tuning (`tcp_moderate_rcvbuf`) adjusts buffers dynamically based on RTT and bandwidth.

---

## UDP

**Source:** `net/ipv4/udp.c`

Stateless, no connection setup. The kernel does minimal work:

```
sendto() → udp_sendmsg() → ip_send_skb() → dev_queue_xmit()
recvfrom() ← udp_recvmsg() ← UDP receive queue ← __udp4_lib_rcv()
```

UDP sockets have a receive queue; if it fills, packets are silently dropped (`/proc/net/udp` shows `drops`).

**UDP-Lite** (`net/ipv4/udplite.c`): partial checksum coverage for lossy media.

---

## IP Layer (IPv4 / IPv6)

**Source:** `net/ipv4/ip_input.c`, `net/ipv4/ip_output.c`

### Receive Path

```
NIC driver → netif_receive_skb()
    │
    ▼
ip_rcv()  [L3 entry point]
    ├── validate checksum, version
    ├── run Netfilter PREROUTING hook
    ├── ip_route_input() — routing decision
    │     ├── local delivery → ip_local_deliver() → TCP/UDP/ICMP
    │     └── forward       → ip_forward() → ip_output()
    └── (fragmented packet → reassembly queue)
```

### Send Path

```
TCP/UDP → ip_queue_xmit() / ip_send_skb()
    │
    ▼
ip_output()
    ├── run Netfilter POSTROUTING hook
    ├── fragmentation if needed (MTU)
    ├── ARP resolution (if Ethernet)
    └── dev_queue_xmit() → driver
```

### Routing

```
ip_route_input() → fib_lookup()
    │
    ├── FIB (Forwarding Information Base) — in-kernel routing table
    │     managed via NETLINK (ip route add ...)
    ├── Policy routing (multiple tables, ip rule)
    └── ECMP (Equal-Cost Multi-Path) — load balance across next-hops
```

---

## Netfilter

**Source:** `net/netfilter/`

A framework of **hooks** at fixed points in the packet path. nftables and iptables both use it.

### Hook Points

```
  ── NIC ──► PREROUTING ──► [routing] ──► FORWARD ──► POSTROUTING ──► NIC ──►
                                  │                           ▲
                                  ▼                           │
                             INPUT (local)           OUTPUT (local)
                                  │                           │
                             TCP/UDP socket              TCP/UDP socket
```

### conntrack (Connection Tracking)

Tracks the state of all connections for stateful filtering and NAT.

```
NEW      — first packet of a connection
ESTABLISHED — reply seen
RELATED  — related to an existing connection (FTP data channel, ICMP errors)
INVALID  — doesn't match any known connection
```

### NAT

```
SNAT (POSTROUTING): rewrite source IP/port (masquerade for internet access)
DNAT (PREROUTING) : rewrite dest IP/port  (port forwarding, load balancing)
```

---

## Traffic Control (TC)

**Source:** `net/sched/`

Queuing disciplines (qdiscs) control how packets are enqueued and dequeued on a device.

```
dev_queue_xmit()
    │
    ▼
  qdisc (per device TX queue)
    ├── pfifo_fast  — default; 3-band priority FIFO
    ├── fq_codel    — Fair Queue + CoDel AQM (reduces bufferbloat)
    ├── HTB         — Hierarchical Token Bucket (rate limiting with classes)
    ├── TBF         — Token Bucket Filter (simple rate limit)
    └── netem       — Network Emulator (add delay, loss, reorder — for testing)
```

TC also provides **classifiers** and **actions** for complex packet mangling via `tc filter`.

---

## XDP — eXpress Data Path

**Source:** `net/core/xdp.c`, `drivers/net/*/`

Runs an eBPF program at the **earliest possible point** — inside the driver, before `sk_buff` allocation.

```
NIC DMA → driver → XDP program (eBPF)
                        │
                        ├── XDP_DROP    — drop immediately (DDoS mitigation)
                        ├── XDP_TX      — send back out same interface
                        ├── XDP_REDIRECT — redirect to another iface or AF_XDP socket
                        └── XDP_PASS    — continue normal kernel path
```

Performance: 20–100+ Mpps on a single core (vs ~3 Mpps for iptables).

---

## AF_XDP — Kernel Bypass Receive

**Source:** `net/xdp/`

Zero-copy packet I/O between NIC and userspace via shared memory ring buffers (UMEM).

```
NIC → XDP_REDIRECT → AF_XDP socket (kernel)
                          │  shared UMEM ring
                          ▼
                     Userspace application (no syscall per packet)
```

Used by DPDK alternatives, VPP, and high-frequency trading.

---

## Virtual Network Devices

| Device | Purpose |
|--------|---------|
| `lo` (loopback) | Local traffic that never hits hardware |
| `veth` | Virtual Ethernet pair — used for container networking |
| `tun` | L3 tunnel — packets passed to/from userspace program (VPN) |
| `tap` | L2 tunnel — full Ethernet frames to userspace (QEMU/VMs) |
| `bridge` | L2 switch in software (connects VMs / containers) |
| `bond` | Link aggregation / failover |
| `vlan` (802.1q) | Tagged VLANs over a physical interface |
| `vxlan` | L2 overlay over UDP (container networks, SDN) |
| `dummy` | No-op device for testing / routing tricks |
| `ipvlan/macvlan` | Multiple L3/L2 identities on one physical NIC |

---

## Network Namespaces

Each network namespace has its own:
- Interfaces, IP addresses, routing tables
- netfilter rules, conntrack table
- Sockets and ports

```
ip netns add myns
ip link add veth0 type veth peer name veth1
ip link set veth1 netns myns
```

Foundation for container networking (Docker, Kubernetes pod networking).

---

## Receive Scaling

### RSS — Receive Side Scaling

Hardware hashes (src_ip, dst_ip, src_port, dst_port) → distributes packets across NIC RX queues → each queue bound to a different CPU.

### RPS — Receive Packet Steering

Software RSS for NICs with only one RX queue. Hash computed in softirq, packet steered to another CPU's backlog queue.

### GRO — Generic Receive Offload

Coalesces many small TCP/UDP packets into one large `sk_buff` before passing up the stack — reduces per-packet overhead.

### GSO / TSO — Generic / TCP Segmentation Offload

Delays segmentation of large sends until as close to the hardware as possible (or offloads to NIC firmware).

---

## Key Tunables (`/proc/sys/net/`)

| Knob | Effect |
|------|--------|
| `net.core.rmem_max` | Max socket receive buffer |
| `net.core.wmem_max` | Max socket send buffer |
| `net.ipv4.tcp_rmem` | TCP receive buffer (min/default/max) |
| `net.ipv4.tcp_wmem` | TCP send buffer |
| `net.ipv4.tcp_congestion_control` | Active CC algorithm |
| `net.ipv4.ip_forward` | Enable IP forwarding (router) |
| `net.core.netdev_max_backlog` | Per-CPU input queue length |
| `net.ipv4.tcp_syn_backlog` | SYN queue depth (SYN flood protection) |
| `net.core.somaxconn` | Max listen() backlog |

---

## Observability

| Tool | Kernel Source |
|------|--------------|
| `ss -s` | Socket stats via netlink |
| `/proc/net/dev` | Interface RX/TX counters |
| `/proc/net/tcp` | TCP socket table |
| `/proc/net/stat/nf_conntrack` | conntrack stats |
| `ethtool -S ethX` | NIC hardware counters |
| `tc -s qdisc` | Qdisc drop/byte counters |
| eBPF + `bpftrace` | Trace any socket, skb, or routing event |

---

## Key Source Files

| File | Purpose |
|------|---------|
| `net/socket.c` | `socket()`, `bind()`, `connect()`, `accept()` syscalls |
| `net/core/sock.c` | Generic socket (`struct sock`) lifecycle |
| `net/core/skbuff.c` | `sk_buff` allocation and manipulation |
| `net/core/dev.c` | `netif_receive_skb()`, `dev_queue_xmit()` |
| `net/ipv4/tcp*.c` | Full TCP implementation |
| `net/ipv4/udp.c` | UDP implementation |
| `net/ipv4/ip_input.c` | IP receive path |
| `net/ipv4/ip_output.c` | IP send path |
| `net/ipv4/route.c` | Routing subsystem |
| `net/netfilter/` | Netfilter hooks, conntrack, NAT |
| `net/sched/` | TC qdiscs and classifiers |
| `net/xdp/` | AF_XDP and XDP infrastructure |
| `include/linux/skbuff.h` | `sk_buff` definition |
