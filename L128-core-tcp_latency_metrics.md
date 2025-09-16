L128: Core: TCP Latency Metrics
----
* Author(s): aananthv
* Approver: ctiller
* Status: Draft
* Implemented in: Core
* Last updated: 2025-09-16
* Discussion at: <google group thread> (filled after thread exists)

## Abstract

This document proposes collecting and exposing new TCP message-level latency metrics 
to gRPC for improved network analysis and debugging.

## Background

On Linux systems, we can collect per-message transmission timestamps from TCP sockets
using the [SO_TIMESTAMPING] interface. At present, this is available only on Linux 
2.6 or later kernels. These timestamps can be very valuable for diagnosing network
level issues and can be used to break down the time spent in the "network".

[A79] provides a framework for adding non-per-call metrics in gRPC. This document uses 
that framework to expose the proposed TCP Latency metrics.

[A80] is a related proposal that adds connection-level TCP metrics to gRPC. The metrics
proposed here complement the metrics in [A80] and provide a more complete picture of the
network.

### Related Proposals: 

*   [A79]: gRPC Non-Per-Call Metrics Framework
*   [A80]: gRPC Metrics for TCP connection (To be finalized)

[A79]: A79-non-per-call-metrics-architecture.md
[A80]: A80-grpc-metrics-for-tcp-connection.md

## Proposal

This document proposes collecting and exposing the following TCP message-level latency
metrics to gRPC for improved network analysis and debugging.

Name                      | Type                       | Unit | Labels         | Description
------------------------- | -------------------------- | ---- | -------------- | -----------
grpc.tcp.sender_latency   | Histogram (floating-point) | s    | `size` (Bytes) | Time taken by the TCP socket to write enqueued bytes onto the NIC
grpc.tcp.transfer_latency | Histogram (floating-point) | s    | `size` (Bytes) | Time between writing the packet onto the NIC and receiving an ACK

Since network latencies are strongly affected by the write size, they are broken down
into different buckets based on the size of the write. Further, we will only measure
the latencies of certain benchmark sample sizes to get measurements that are unaffected
by the write sizes. The proposed buckets are:

Write Size    | Benchmark Size | `size`
------------- | -------------- | ------
[0, 1KB)      | whole buffer   | 1024
[1KB, 8KB)    | first 1KB      | 1024
[8KB, 64KB)   | first 8KB      | 8192
[64KB, 256KB) | first 64KB     | 65536
[256KB, 2MB)  | first 256KB    | 262144
[2MB, ∞)      | first 2MB      | 2097152

## Implementation

Will be implemented in C-Core by aananthv
