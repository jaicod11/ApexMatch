# ⚡ Apex Match — Ultra-Low Latency Order Matching Engine

<div align="center">

![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)
![Language](https://img.shields.io/badge/C%2B%2B-17-blue?style=for-the-badge&logo=cplusplus)
![Threads](https://img.shields.io/badge/Threading-pthreads%20%7C%20std%3A%3Athread-green?style=for-the-badge)
![STL](https://img.shields.io/badge/STL-Data%20Structures-purple?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-red?style=for-the-badge)

**A high-performance, multi-threaded limit order matching engine built in C++,  
designed to process 100,000+ orders per second with microsecond-level latency.**

> 🚧 &nbsp;**This project is actively under development. New components are being added daily.**

</div>

---

## 📌 What is This?

**Apex Match** is a from-scratch implementation of the core system that powers real stock exchanges — the **Limit Order Book (LOB) matching engine**. When you place a buy or sell order on an exchange like NASDAQ or NYSE, a system exactly like this one decides whether your order gets matched, at what price, and in what sequence.

This project is being built to demonstrate mastery of:

- **Ultra-low latency systems design** — every microsecond counts
- **Complex data structures** — Limit Order Books using Hash Maps, Doubly Linked Lists, and Red-Black Trees
- **Concurrency & thread safety** — multi-threaded order processing without data races
- **High-throughput architecture** — lock-free queues, thread-per-symbol sharding, memory pools

---

## 🧠 How It Works (Conceptually)

A Limit Order Book maintains two sides:

```
BID (Buy Orders)          ASK (Sell Orders)
─────────────────         ──────────────────
$152.00 → 300 qty    ←→   $152.50 → 200 qty
$151.50 → 400 qty         $153.00 → 400 qty
$151.00 → 500 qty         $153.50 → 250 qty
  (highest first)           (lowest first)
```

A **match** occurs when the best bid price ≥ best ask price.  
Orders at the same price level are filled in **FIFO order** (Price-Time Priority).

---

## 🏗️ Architecture Overview

```
┌──────────────────────────────────────────────┐
│             ORDER GATEWAY                    │
│     (Receives & parses incoming orders)      │
└─────────────────────┬────────────────────────┘
                      │  Lock-Free SPSC Queue
┌─────────────────────▼────────────────────────┐
│              ORDER ROUTER                    │
│    (Routes each order to its symbol's        │
│     dedicated thread — e.g. AAPL→Thread 1)  │
└──────┬──────────────┬───────────────┬────────┘
       │              │               │
  [Thread 1]     [Thread 2]      [Thread N]
  AAPL Book      TSLA Book    ...more symbols
       │
  ┌────▼────────────────────┐
  │  OrderBook (per symbol) │
  │  ├─ BID: RBTree + DLL   │
  │  ├─ ASK: RBTree + DLL   │
  │  └─ Index: HashMap      │
  └────┬────────────────────┘
       │  Match Found
┌──────▼──────────────────────────────────────┐
│          TRADE EXECUTION ENGINE             │
│   Generates trade records, notifies parties │
└──────┬──────────────────────────────────────┘
       │
┌──────▼──────────────────────────────────────┐
│         ASYNC LOGGER / AUDIT TRAIL          │
│   Lock-free ring buffer → disk (non-block)  │
└─────────────────────────────────────────────┘
```

---

## ✨ Planned Features

- [x] Project architecture & system design
- [ ] Core `Order` data model (Limit, Market, Cancel)
- [ ] `PriceLevel` — Doubly Linked List per price point
- [ ] `OrderBook` — Red-Black Tree + DLL + HashMap index
- [ ] Matching algorithm (Price-Time Priority)
- [ ] Lock-free SPSC queue for order ingestion
- [ ] Thread pool with symbol-sharded routing
- [ ] Trade execution & record generation
- [ ] Async lock-free logger
- [ ] Memory pool allocator (zero heap allocation on hot path)
- [ ] Latency benchmarking harness (histogram in µs)
- [ ] Throughput benchmarking (orders/sec measurement)
- [ ] Order cancel & modify support
- [ ] Market orders support
- [ ] Unit tests (correctness)
- [ ] Concurrency stress tests (race condition detection)
- [ ] (Optional) TCP gateway + FIX protocol parser

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | C++17 |
| Standard Library | STL (`std::map`, `std::unordered_map`, `std::list`) |
| Threading | POSIX Threads (`pthreads`) / `std::thread` |
| Build System | CMake |
| Optional | Boost (lockfree, timer) |
| Testing | Google Test (gtest) |

---

## 📁 Project Structure

```
apex-match/
├── include/
│   ├── core/          # Order, OrderBook, Trade, MatchingEngine
│   ├── ds/            # PriceLevel (DLL), LockFreeQueue
│   ├── threading/     # ThreadPool, OrderRouter
│   └── utils/         # Logger, Timer, Config
├── src/               # All .cpp implementations
├── tests/             # Unit + concurrency + benchmark tests
├── benchmarks/        # Latency & throughput harness
└── CMakeLists.txt
```

---

## 📈 Performance Targets

| Metric | Target |
|---|---|
| Throughput | 100,000+ orders / second |
| End-to-end latency | < 10 microseconds |
| Order cancel latency | O(1) — ~1 µs |
| Memory allocation on hot path | Zero (object pool) |

---

## 🗓️ Development Log

| Date | Milestone |
|---|---|
| Day 1 | Project setup, architecture & system design |
| Day 2 | *(coming soon)* |

> This table is updated with every meaningful commit.

---

## 🚀 Getting Started

> ⚠️ Build instructions will be added as the project matures.

```bash
git clone https://github.com/YOUR_USERNAME/apex-match.git
cd apex-match
mkdir build && cd build
cmake ..
make
```

---

## 📚 Background Reading

If you're curious about the concepts behind this project:

- [How Limit Order Books Work — Investopedia](https://www.investopedia.com/terms/l/limitorderbook.asp)
- [High-Frequency Trading & Market Microstructure](https://en.wikipedia.org/wiki/High-frequency_trading)
- [Lock-Free Programming — Herb Sutter (CppCon)](https://www.youtube.com/watch?v=c1gO9aB9nbs)

---

## 👨‍💻 Author

Built from scratch as a deep-dive systems programming project.  
Every component is written and understood line by line — no black boxes.

---

<div align="center">
  <sub>⚡ Speed is not a feature. It is the foundation.</sub>
</div>
