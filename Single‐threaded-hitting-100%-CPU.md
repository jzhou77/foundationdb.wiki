Single-threaded hitting 100% CPU

The goal is to eliminate "stolen" cycles from the kernel and maximize the efficiency of every instruction on that specific core.

## 1. Protect Your CPU Core (Isolation)

* isolcpus: Boot the OS with this parameter to prevent the kernel from scheduling other tasks on your app’s core.
* Interrupt Steering: Manually set smp_affinity for your NIC to force all SoftIRQs onto other cores. This stops network processing from "pausing" your app.
* Disable irqbalance: Stop this service so it doesn't move interrupts back onto your isolated core.

## 2. Reduce System Call Overhead

* SO_BUSY_POLL: Let your app "spin" on the socket to find data. This avoids the high-latency sleep/wake cycle triggered by interrupts.
* Batching: Use recvmmsg and sendmmsg to process multiple packets in a single syscall (best if traffic is from high-volume persistent connections).
* io_uring: If on a modern kernel, switch from epoll to io_uring to handle I/O with almost zero syscall overhead via shared memory rings.

## 3. Application-Level Micro-Optimizations

* Zero-Copy: Minimize memcpy by using ASIO buffers that point directly to memory; avoid re-allocating strings or buffers (use object pools).
* Cache Locality: Keep your in-memory data in contiguous blocks (like std::vector) to prevent the CPU from stalling while waiting for RAM.
* Compiler Tuning: Use -march=native and PGO (Profile Guided Optimization) to squeeze extra performance out of your specific CPU.

## 4. Network Tuning

* TCP_NODELAY: Disable Nagle’s algorithm to send packets immediately.
* GRO (Generic Receive Offload): Ensure this is on so the kernel passes larger, fewer "chunks" of data to your app.

Which Linux distribution and kernel version are you running? This will tell us if modern features like io_uring are available for your build.

