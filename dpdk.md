# DPDK primer

**DPDK (Data Plane Development Kit)** is a set of C libraries and NIC drivers for fast packet processing in user space. Normally a packet goes through the kernel network stack. DPDK skips the kernel, so an application on ordinary x86 or ARM hardware can process tens of millions of packets per second per core. It is used in UPFs and other 5G user-plane functions, virtual routers and firewalls, load balancers, OVS-DPDK, VPP and traffic generators such as TRex and pktgen-dpdk.

## Why it's fast

| Kernel networking cost | What DPDK does instead |
|---|---|
| One interrupt per packet or batch | **Poll Mode Drivers (PMDs):** a dedicated core reads the NIC rings in a busy loop, with no interrupts |
| Copying between kernel and user space, plus syscalls | **Kernel bypass:** the NIC is bound to `vfio-pci` or `uio`, and DMA goes straight into user-space memory |
| Allocating an `sk_buff` for each packet | **Preallocated mbuf pools:** fixed-size buffers that are reused, with no malloc on the hot path |
| TLB misses on 4 KB pages | **Hugepages** (2 MB or 1 GB) |
| The scheduler moving threads between cores | **Pinned lcores:** one thread per core, isolated with `isolcpus` |
| Per-packet function call overhead | **Burst processing:** each call receives or sends a batch, usually 32 packets |
| Locks | **Lockless rings** and per-core data structures |
| Remote memory access on multi-socket machines | **NUMA awareness:** memory is allocated on the same socket as the NIC and the core |

The cost is that a polling core always shows 100% CPU, even when there is no traffic. The kernel also no longer sees the NIC, so `ip link`, `tcpdump` and `ethtool` stop working on it.

## Core components

- **EAL (Environment Abstraction Layer):** `rte_eal_init()` runs first. It parses arguments such as `-l 0-3` (cores), `-n 4` (memory channels) and `-a 0000:03:00.0` (PCI allow-list). It then maps the hugepages, probes devices and starts the worker threads.
- **lcores:** a main lcore plus worker lcores. Work is started on a worker with `rte_eal_remote_launch(fn, arg, lcore_id)`.
- **mempool and mbuf:** `rte_pktmbuf_pool_create()` creates the buffer pool. `struct rte_mbuf` holds the packet metadata (length, port, offload flags, RSS hash) and points to the data. Large packets are chained mbufs.
- **ethdev:** the generic port API: `rte_eth_dev_configure`, `rte_eth_rx_queue_setup`, `rte_eth_tx_queue_setup`, `rte_eth_dev_start`, `rte_eth_rx_burst`, `rte_eth_tx_burst`.
- **rte_ring:** a lockless FIFO used to pass mbuf pointers between cores.
- **Other libraries:** `rte_hash` and `rte_lpm` for lookups, `rte_acl` for classification, `rte_flow` for programming NIC flow rules, cryptodev, eventdev, `rte_graph`, `rte_ip_frag`, `rte_meter` and `rte_sched` for QoS, and telemetry.

## Typical application skeleton

```c
int main(int argc, char **argv) {
    rte_eal_init(argc, argv);

    struct rte_mempool *pool = rte_pktmbuf_pool_create(
        "MBUF_POOL", 8191, 256, 0, RTE_MBUF_DEFAULT_BUF_SIZE, rte_socket_id());

    uint16_t port = 0;
    struct rte_eth_conf conf = {0};
    rte_eth_dev_configure(port, 1 /*rxq*/, 1 /*txq*/, &conf);
    rte_eth_rx_queue_setup(port, 0, 1024, rte_eth_dev_socket_id(port), NULL, pool);
    rte_eth_tx_queue_setup(port, 0, 1024, rte_eth_dev_socket_id(port), NULL);
    rte_eth_dev_start(port);
    rte_eth_promiscuous_enable(port);

    struct rte_mbuf *bufs[32];
    for (;;) {
        uint16_t n = rte_eth_rx_burst(port, 0, bufs, 32);
        for (int i = 0; i < n; i++) {
            /* parse/modify: rte_pktmbuf_mtod(bufs[i], struct rte_ether_hdr *) */
        }
        uint16_t sent = rte_eth_tx_burst(port, 0, bufs, n);
        for (uint16_t i = sent; i < n; i++)
            rte_pktmbuf_free(bufs[i]);          /* free what TX didn't take */
    }
}
```

For the real version, look at `examples/skeleton` and `examples/l2fwd` in the DPDK source.

## Scaling patterns

- **Run-to-completion:** each core owns one or more RX queues and handles each packet from receive to transmit. The NIC spreads flows across queues using **RSS** (Receive Side Scaling: a hash of the 5-tuple). This is the simplest pattern and scales best.
- **Pipeline:** stages run on separate cores (RX → classify → process → TX) and pass packets through `rte_ring`s. Use it when the stages are very different, for example crypto.
- **eventdev:** a hardware or software scheduler hands out events with atomic or ordered flow semantics.

For GTP-U traffic in a UPF, plain RSS often hashes only the outer IP/UDP header. All traffic between one gNB and the UPF then lands on one queue. The fix is to hash on the TEID or the inner header, using `rte_flow` or NIC support for GTP RSS.

## Setup checklist

```bash
# 1. Hugepages
echo 1024 > /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
mount -t hugetlbfs nodev /mnt/huge        # usually already mounted at /dev/hugepages

# 2. IOMMU on (GRUB): intel_iommu=on iommu=pt   (+ optionally isolcpus=2-5 nohz_full=2-5)

# 3. Bind the NIC
modprobe vfio-pci
dpdk-devbind.py --status
dpdk-devbind.py -b vfio-pci 0000:03:00.0

# 4. Sanity test
dpdk-testpmd -l 0-2 -n 4 -a 0000:03:00.0 -- -i
testpmd> start
testpmd> show port stats all
```

- **Building:** DPDK uses meson and ninja (`meson setup build && ninja -C build`). Applications link through `pkg-config --cflags --libs libdpdk`.
- **Mellanox/NVIDIA NICs (mlx5)** are the exception: they use a *bifurcated* driver. The NIC stays on the kernel driver and DPDK works through rdma-core, so you **don't unbind it**.
- **Virtual and cloud NICs:** virtio-net, vmxnet3, AWS ENA (`net_ena`) and Azure netvsc/mana all have PMDs. On AWS you need an ENA instance type, and you usually bind a secondary ENI.
- **Debugging without the kernel:** use `dpdk-pdump` or `dpdk-dumpcap` to capture packets, and `dpdk-telemetry.py` or `dpdk-proc-info` for statistics.

## Common pitfalls

- The NIC, the mempool and the polling cores are on different NUMA sockets, which can cost 30–50% of throughput.
- The mempool is too small, so RX fails silently and `rx_nombuf` / `imissed` counters go up.
- Forgetting to free mbufs that TX didn't accept leaks the pool dry.
- Polling cores aren't isolated, so other processes cause latency spikes.
- Offloads such as checksum, TSO and VLAN strip must be enabled explicitly in `rte_eth_conf` and set per mbuf through `ol_flags`.
- Running multiple DPDK processes needs `--file-prefix`, or the primary/secondary process model.

## Where it fits in the ecosystem

- **OVS-DPDK:** Open vSwitch with a DPDK datapath instead of the kernel module (`netdev` datapath, `dpdk` port types). It matters for anyone running an OVS-based user plane, such as Magma's pipelined.
- **FD.io VPP:** a vector packet processor built on top of DPDK. Many open-source UPFs use it, for example OMEC/upf-epc's BESS and the travelping/oai VPP-UPF.
- **AF_XDP:** the kernel-native alternative. It is somewhat slower but keeps the kernel in control, and DPDK has an `af_xdp` PMD for it.

## Where to start learning

1. Read `doc/guides/prog_guide` in the source tree, starting with the EAL, mbuf and Poll Mode Driver chapters.
2. Build and run the examples in this order: `helloworld` → `skeleton` → `l2fwd` → `l3fwd`.
3. Use `testpmd` as your NIC sanity tool and benchmarking harness.
