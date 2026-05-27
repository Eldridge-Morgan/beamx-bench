# BeamX Benchmark Results

Performance benchmarks for BeamX, a payment switching kernel built for India's NPCI infrastructure (UPI, IMPS, AEPS, RuPay).

These results are published for transparency. The implementation is proprietary.

---

## What Was Tested

A payment switching kernel that processes ISO 8583 transactions — the binary protocol used by every bank, ATM, and POS terminal globally. The full hot path: **parse, route, fraud check, encode, respond** — runs with zero inter-service network hops.

---

## Results

### 1,000,000 NPCI Frames — Parse Throughput

| Metric | Value |
|--------|-------|
| Frames parsed | 1,000,000 |
| Failures | **0** |
| Total time | 764 ms |
| Throughput | **1,308,154 frames/sec** |
| p50 latency | 750 ns |
| p99 latency | 1,000 ns |
| p99.9 latency | 1.17 us |
| p99.99 latency | 9.04 us |
| max latency | 30.8 us |
| GC pauses | **0** |

**Histogram:**
```
  500ns - 1us   |  975,543  (97.55%)
  1 - 2 us      |   24,010  ( 2.40%)
  2 - 5 us      |      127  ( 0.01%)
  5 - 10 us     |      244  ( 0.02%)
  10 - 100 us   |       76  ( 0.01%)
  > 100 us      |        0  ( 0.00%)
```

97.55% of all frames parsed in under 1 microsecond.

### Frame Types Tested

All frames generated per NPCI technical specifications:

| Frame Type | MTI | Size | Key Fields |
|-----------|-----|------|------------|
| UPI Pay (P2P/P2M) | 0100 | 167B | PAN, amount, MCC, POS entry, acquiring institution, merchant name |
| UPI Collect | 0100 | 127B | Processing code 400000, collect flow |
| IMPS Transfer | 0200 | 165B | Account IDs (DE102/DE103), financial message |
| AEPS Withdrawal | 0200 | 145B | Biometric hash (DE52), POS condition 59 |
| AEPS Balance Inquiry | 0200 | 143B | Processing code 310000, zero amount |
| RuPay POS Purchase | 0100 | 324B | Track 2 data, EMV TLV chip data, expiry |
| Reversal | 0420 | 170B | Original data elements (DE90) |
| Network Echo | 0800 | 39B | Network management code 301 |
| Network Sign-on | 0800 | 39B | Network management code 001 |

All ISO 8583 field types exercised: Fixed, LLVAR, LLLVAR. Primary and secondary bitmaps. Full 128-field specification.

### TCP Socket Throughput — Sustained 30 Seconds

| Metric | Value |
|--------|-------|
| Sustained TPS | **79,728** |
| p50 round-trip | 560 us |
| p99 round-trip | 1.3 ms |
| Total frames processed | 2,391,846 |
| Errors | **0** |
| Memory after 2.4M transactions | 64 MB (flat) |

Real TCP socket on port 8583 with standard ISO 8583 wire framing (2-byte big-endian length prefix). 50 persistent connections. Full pipeline on every frame.

### Single Connection Baseline

| Metric | Value |
|--------|-------|
| p50 round-trip | **43 us** |
| p99 round-trip | 79 us |
| min | 28 us |
| TPS (single conn) | 18,729 |

43 microseconds. Wire to wire. Over TCP. Including the full transaction pipeline.

### Resource-Constrained Performance (2 CPUs, 256 MB)

| Metric | 10 CPUs | 2 CPUs | Degradation |
|--------|:-------:|:------:|:-----------:|
| Hot path p99 | 14 ns | 14 ns | **0%** |
| Routing lookup p50 (100K rules) | 209 ns | 208 ns | **0%** |
| Sustained p50 | 13 ms | 13 ms | **0%** |
| Sustained p99 | 21 ms | 21 ms | **0%** |
| 10K concurrent success rate | 99.9% | 99.9% | **0%** |
| Memory at peak | 145 MB | 102 MB | Lower |
| Fault recovery | Self-healed | Self-healed | Both |

Latency does not move when you cut CPUs. TPS drops linearly — 5x fewer CPUs = 5x less throughput. No cliff. No cascading failures.

### GC Comparison — Same Pipeline, Same Constraints

Both systems: 2 processors, 256 MB, identical transaction pipeline, 60 seconds sustained load.

| Metric | Conventional JVM Switch | BeamX |
|--------|:----------------------:|:-----:|
| Hot path p99 | 333 ns | 14 ns |
| Hot path max | **216 us** (GC pause) | 23 us |
| GC pauses per 1M ops | **29** | **0** |
| Heap pattern | Sawtooth | Flat |
| Total GC stop-the-world time (60s) | 125 ms | 0 ms |

The JVM implementation is good code — modern language features, best-practice GC tuning, concurrent data structures. The point isn't bad code. The point is architectural: the runtime model eliminates an entire class of latency spikes.

---

## What's Not In This Repository

The implementation. The benchmark methodology and raw output are public so the numbers can be scrutinized. The engineering that achieves them is proprietary.

---

## See It Running

If you run payment infrastructure in India and want to see BeamX processing real NPCI frames on your staging environment:

**Email:** sourav@eldridgemorgan.com

We offer a 2-week proof of concept. You own everything we build during the engagement.

---

## About

BeamX is built by [Eldridge Morgan](https://github.com/Eldridge-Morgan).

India processes 22 billion UPI transactions a month. The switching infrastructure deserves latency guarantees, not latency hopes.
