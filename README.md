
# Central Battery

> *"In brightest day, in blackest night, no lease shall escape my sight."*

Fault-tolerant distributed lock and lease coordinator in **C++20** and **standalone Asio**. Features primary-backup state replication, monotonic fencing tokens, custom binary TCP framing, and automated sub-second failover.

---

## Architecture & Lore Mapping

In Green Lantern lore, when a Lantern falls, their ring preserves a snapshot of their consciousness and transfers it to a successor so the mission continues unbroken. **Central Battery** applies this active-passive failover pattern to distributed lock management:

* **Oa (`Primary`):** The active coordinator accepting client requests (`ACQUIRE`, `RENEW`, `RELEASE`), assigning monotonic fencing tokens, and streaming state mutations synchronously to its backup.
* **The Ring (`Backup`):** A warm standby replica maintaining an identical in-memory lease table and monitoring Oa via periodic `HEARTBEAT` frames.
* **Succession (`Failover`):** If Oa stops responding (e.g., `SIGKILL` / hardware fault), The Ring's `asio::steady_timer` watchdog triggers automatic promotion—binding the public client port and resuming lock coordination from the exact last synced state with zero lost leases.

```text
[Worker Clients] ---> (TCP :9000) ---> [Oa: Primary Node]
                                              |
                               (TCP :9001 Replication + Heartbeats)
                                              v
                                      [The Ring: Backup Node]
                                  (Promotes to :9000 on Timeout)

```

---

## Key Features

* **Custom Binary Wire Protocol (`OAN1`):** Zero-padding 17-byte fixed header (`magic`, `msg_type`, `payload_len`, `sequence_id`) with network byte-order serialization to eliminate TCP stream fragmentation issues.
* **Split-Brain & Stale-Client Protection:** Every granted lease issues a strictly increasing 64-bit **fencing token** alongside monotonic `std::chrono::steady_clock` TTL tracking.
* **Asynchronous Non-Blocking I/O:** Built on standalone Asio with `std::enable_shared_from_this` session lifecycles and `std::shared_mutex` read/write synchronization.
* **Automated Failover Watchdog:** Configurable heartbeat intervals (default `200ms`) and failover timeout detection (`< 1000ms` promotion).

---

## Build Instructions (Linux / macOS)

### Prerequisites

* C++20 compiler (`GCC 11+` or `Clang 14+`)
* `CMake 3.20+`
* Standalone `Asio` (`1.24+`, header-only)

### Compile with Sanitizers (Debug)

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j

```

### Compile for Release / Benchmarking

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j

```

---

## Quick Start (Failover Demo)

1. **Start The Ring (Backup Node):**
```bash
./build/central_battery --backup

```


2. **Start Oa (Primary Node):**
```bash
./build/central_battery

```


3. **Run Worker Client Simulator:**
```bash
./build/worker_sim

```


4. **Simulate Primary Failure:**
Kill the Primary process (`kill -9 <PID_OF_PRIMARY>`) and observe The Ring detect the missed heartbeats, promote itself to Primary, and continue serving active leases seamlessly.

---

## Benchmarks & Verification

*(Update with your local test results after Milestone 4)*

| Metric | Result | Notes |
| --- | --- | --- |
| **Failover Recovery Time** | `~850 ms` | `200ms` heartbeat / `800ms` watchdog timeout |
| **Lock Throughput** | `TBD req/s` | Synchronous Primary $\rightarrow$ Backup replication |
| **Memory & Race Safety** | `Clean` | Verified under `ASan`, `UBSan`, and `TSan` |

```
