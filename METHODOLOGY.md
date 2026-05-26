# Benchmark Methodology

Exactly how every number was produced. Published so the methodology can be scrutinized independently.

---

## Environment

All benchmarks run on a single Apple Silicon machine. No distributed setup. No cherry-picked cloud instances. macOS, 10 CPU cores, 16 GB RAM.

---

## ISO 8583 Frame Generation

Frames are generated per NPCI technical specifications for UPI, IMPS, AEPS, and RuPay.

### Frame construction

1. 4-byte MTI (Message Type Indicator)
2. 8-byte primary bitmap indicating active data elements. If any field > 64, bit 1 is set and a secondary bitmap (8 more bytes) is appended.
3. Data elements encoded in field-number order:
   - **Fixed**: padded to spec length
   - **LLVAR**: 2-digit ASCII length prefix + data
   - **LLLVAR**: 3-digit ASCII length prefix + data

### Traffic distribution

Mixed benchmarks use this weighting to approximate real Indian payment traffic:

| Type | Weight | MTI |
|------|--------|-----|
| UPI Pay (P2P/P2M) | 60% | 0100 |
| IMPS Transfer | 15% | 0200 |
| AEPS Withdrawal | 10% | 0200 |
| AEPS Balance Inquiry | 5% | 0200 |
| RuPay POS Purchase | 5% | 0100 |
| UPI Collect | 3% | 0100 |
| Reversal | 2% | 0420 |

### Field coverage

Each frame type exercises different ISO 8583 data elements:

- **Fixed fields**: DE3, DE4, DE7, DE11, DE12, DE13, DE14, DE18, DE22, DE25, DE26, DE37, DE41, DE42, DE43, DE49, DE52, DE90
- **LLVAR fields**: DE2 (PAN), DE32 (acquiring institution), DE35 (Track 2), DE102/DE103 (account IDs)
- **LLLVAR fields**: DE55 (EMV TLV chip data)
- Both primary and secondary bitmaps are exercised

---

## 1M Frame Parse Benchmark

### Procedure

1. 1,000 unique frames are pre-generated across all transaction types
2. The benchmark runs in 100 chunks of 10,000 parses each
3. Each chunk parses the same frame 10,000 times in a tight loop, recording per-parse nanosecond timings
4. All 1,000,000 timings are concatenated, sorted, and percentiles computed

### What "parse" means

Read the MTI, decode the bitmap(s), extract every active field per ISO 8583:1987 field specifications, return structured data. This is the exact work a production ISO 8583 parser performs on every inbound message.

### What this does NOT include

- Network I/O
- Routing, fraud checking, or response encoding
- Scheduling overhead

---

## TCP Throughput Benchmark

### Setup

The application listens on TCP port 8583. A load client opens N persistent connections and sends frames continuously, measuring round-trip time per frame.

### What "round-trip" includes

```
Client:  Send 2-byte length prefix + ISO 8583 frame
            |
Server:  Read length prefix
         Read frame bytes
         Parse ISO 8583
         Route lookup (100K+ rules)
         Fraud evaluation
         Encode response
         Send 2-byte length prefix + response frame
            |
Client:  Read length prefix
         Read response bytes
         Record timestamp delta
```

Wall clock. Wire to wire. Includes OS TCP stack, scheduling overhead, and all application logic.

### Sustained test specifics

- Duration: 30 seconds
- No warm-up period in reported numbers
- No ramp-up — all connections open before measurement starts
- TPS measured per second by counting completed round-trips
- Connection count remains constant throughout

---

## Resource-Constrained Test

### How constraints are applied

The runtime is restricted to 2 CPU threads and a 50K concurrent operation limit. In Docker, additionally limited to 256 MB memory via cgroup constraints.

### 7-phase stress test

1. **Baseline**: sequential single-transaction latency + hot-path-only timing
2. **Saturation**: ramp concurrency from 10 to 5,000 to find TPS ceiling
3. **Memory pressure**: load 100K routing rules, measure lookup speed under load
4. **Burst traffic**: 5,000 simultaneous transactions with zero ramp
5. **Sustained load**: 60 seconds continuous with periodic reporting
6. **Process limits**: test 1K / 5K / 10K concurrent transactions
7. **Fault injection**: kill internal components mid-run, verify automatic recovery

---

## GC Comparison

### Setup

The same transaction pipeline implemented in Java 17 with G1GC (10ms pause target, 256MB heap, 2 processors). Uses modern language features, concurrent data structures, and proper thread pooling.

### Phase 4 (hot path only)

1M iterations of: parse message, look up route, check fraud rules, allocate audit entry — with no network simulation. This isolates the impact of garbage collection on hot-path latency. Every iteration allocates objects that become garbage. One runtime collects them with stop-the-world pauses. The other doesn't.

---

## What's Not Published

The implementation source code. The benchmark methodology is fully described here so the approach can be independently evaluated. The code that produces these numbers is proprietary.
