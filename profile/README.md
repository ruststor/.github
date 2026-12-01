<div align="center">

# RustStor

**Block Storage. Never Blocked.**

Sub-millisecond distributed NVMe software-defined block storage engineered from scratch in **100% Rust** for databases, OpenStack, Kubernetes, and enterprise private clouds.

[![Website](https://img.shields.io/badge/website-ruststor.com-f97316?style=flat-square)](https://ruststor.com)
[![Version](https://img.shields.io/badge/release-v1.2.149-0ea5e9?style=flat-square)](https://github.com/ruststor/ruststor)
[![Language](https://img.shields.io/badge/core-100%25%20Rust-e4572e?style=flat-square&logo=rust&logoColor=white)](https://github.com/ruststor/ruststor)
[![Qualification](https://img.shields.io/badge/qualification-15%2F15%20Gates%20Passed-10b981?style=flat-square)](https://github.com/ruststor/ruststor/blob/main/docs/qualification/01-production-qualification-and-soak.md)

</div>

---

### Verified Bare-Metal Highlights (`v1.2.138`–`v1.2.149`, Dual-Plane RoCEv2 RDMA)

| Metric | Verified Result | Configuration |
| :--- | :--- | :--- |
| **4K Random Read Saturation** | **394,390 IOPS** (`P50 63 µs`, `P99 205 µs`) | 4-Node / 8-OSD NVMe, 48W |
| **Q1T1 4K RDMA Read Latency** | **25 µs P50** (`21,861 IOPS`, `P99 155 µs`) | 3-Node / 6-OSD NVMe |
| **4K RF=3 Write Saturation** | **182,277 IOPS** (`16.24 GB/s` 1M raw RF=3) | 4-Node / 8-OSD NVMe, 48W |
| **Endurance & Split-Brain Safety** | **0% Corruption · 0 Panics** | 2,355+ Chaos Soak Cycles · 20/20 `netns` runs |

---

### Repositories

| Repository | License | Description |
| :--- | :--- | :--- |
| [**`ruststor/ruststor`**](https://github.com/ruststor/ruststor) | Proprietary (Docs Preview) | Official Architecture Documentation, Bare-Metal Benchmark Reports, Production Qualification, Roadmap, and [`ruststor.com`](https://ruststor.com) landing page. |
| [**`ruststor/cinder-driver`**](https://github.com/ruststor/cinder-driver) | Apache-2.0 | Official OpenStack Cinder Volume Driver supporting Native QEMU (`ruststor://`), NVMe-oF/TCP ANA multipath, Glance O(1) fast-clone, multi-attach, group snapshots, S3 backup, and Cinder Replication v2.1 DR. |
| [**`ruststor/kvm-integration`**](https://github.com/ruststor/kvm-integration) | GPL-2.0+ / LGPL-2.1+ / Apache-2.0 | Native QEMU/KVM `ruststor://` block driver, Libvirt protocol patch, OpenStack Nova & Glance drivers, public C-ABI header, and Ubuntu/UCA `.deb` packaging Dockerfiles. |
| [**`ruststor/fio-engine`**](https://github.com/ruststor/fio-engine) | GPL-2.0 / Apache-2.0 | Native async volume-aware FIO IO engine (`fio_ruststor.so`) and reproducible benchmark job profiles (`q1t1`, `4k`, `16k` OLTP). |
| [**`ruststor/deploy`**](https://github.com/ruststor/deploy) | Apache-2.0 | Production Observability & Deployment kit: Prometheus scrape configs, alert rules, Grafana dashboards, Docker Compose monitoring stack, and declarative `rsorch` cluster specifications. |

---

### Core Architecture Pillars

- **Zero-Filesystem Raw NVMe (`RSDISK01`):** Direct `io_uring` (`O_DIRECT` / `IOPOLL` / `SQPOLL`) with fixed buffers, Two-Phase Stage-Commit WAL, and zero partition/filesystem overhead.
- **Dual-Stack RDMA RoCEv2 & QUIC mTLS:** Native `ibverbs` RC Queue-Pairs with NUMA affinity and automatic encrypted QUIC fallback.
- **Built-in OpenRaft Quorum:** Zero external `etcd` dependency; decoupled `rs-mgr` management plane for PG Upmap balancing, auto-healing bit-rot scrubbing, and `rs-mirror` Async DR.
- **Enterprise Data Services:** SIMD Reed-Solomon EC (`2+1`, `4+2`, `8+4`), `RS64` 64 KiB LZ4/Zstd compression, O(1) `AncestorLineageCache` deep snapshots, Per-Volume Envelope Encryption (`ChaCha20-256 + HMAC-SHA256`), and Whole-Disk `LUKS2` + Vault Transit KMS.

---

### Enterprise Evaluation & Contact

For **Proof-of-Concept (POC) deployments**, architecture briefings, or commercial licensing:
- Website: **[ruststor.com](https://ruststor.com)**
- Email: **contact@ruststor.com**

<sub>*RustStor is an independent project and is not affiliated with or endorsed by the Rust Foundation.*</sub>
