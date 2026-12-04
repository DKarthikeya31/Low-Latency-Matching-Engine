# Low Latency Matching Engine

A C++20 implementation of a limit order book and matching engine, inspired by the core systems used in electronic trading platforms.

The goal of this project is to understand how buy and sell orders are maintained, how trades are executed, and how an order matching system can be made faster and more efficient.

I'll start with a simple working implementation and gradually improve its performance by studying memory allocation, CPU caches, data structures, and Linux profiling tools.

## What am I building?

In an electronic exchange, buyers and sellers submit orders for financial instruments.

For example:

- A buyer wants to purchase 10 shares at $100.
- Another buyer wants to purchase 5 shares at $99.
- A seller wants to sell 8 shares at $100.

The exchange maintains these orders in an order book and matches compatible buy and sell orders.

This project implements that process.

The matching engine will support:

- Adding new buy and sell orders.
- Matching compatible orders.
- Handling partially filled orders.
- Cancelling existing orders.
- Maintaining price-time priority.
- Generating trade execution records.

## Why this project?

I'm interested in low-latency systems and the engineering behind high-frequency trading platforms.

Building a matching engine provides an opportunity to work with problems that are important in performance-critical software:

- Choosing efficient data structures.
- Reducing unnecessary memory allocations.
- Understanding CPU cache behaviour.
- Avoiding unnecessary overhead in critical code paths.
- Measuring latency instead of relying on assumptions.
- Finding and fixing performance bottlenecks.

The main focus is to understand the engineering decisions behind a fast system, not just to make the code work.

## Technology Stack

| Technology | Purpose |
|---|---|
| C++20 | Core implementation |
| Linux | Development and execution environment |
| CMake | Build configuration |
| GoogleTest | Unit testing |
| Google Benchmark | Performance benchmarks |
| Linux perf | CPU profiling |
| Python | Benchmark result visualization |
| Git | Version control |

Additional technologies I'll explore as the project develops:

- AVX2 / AVX-512
- Custom memory allocators
- Object pools
- C++ atomics
- Lock-free queues
- epoll and io_uring
- CPU affinity and NUMA

## How the system works

The matching engine receives orders, checks whether they can be executed, and updates the order book.

### Architecture

```text
              Incoming Orders
                     |
                     v
              Order Validation
                     |
                     v
               Order Manager
                     |
                     v
              Matching Engine
                     |
              +------+------+
              |             |
              v             v
           Buy Book      Sell Book
              |             |
              +------+------+
                     |
                     v
               Trade Execution
                     |
                     v
               Trade Reports
```

### Main components

**1. Order Manager**

Responsible for accepting and managing incoming orders.

**2. Order Book**

Maintains outstanding buy and sell orders.

Buy orders are arranged from highest price to lowest price. Sell orders are arranged from lowest price to highest price.

**3. Matching Engine**

Checks whether an incoming order can be matched with an existing order.

It follows price-time priority:

- Better prices get priority.
- When prices are equal, the earlier order gets priority.

**4. Trade Execution**

Records the quantity and price at which a trade takes place.

**5. Trade Reports**

Provides information about completed executions.

## Understanding the Order Book

An order book contains two sides:

- Bids: Orders from buyers.
- Asks: Orders from sellers.

Example:

| Buy Orders (Bids) | Price | Sell Orders (Asks) |
|---:|---:|---:|
| 20 | 99 | - |
| 15 | 98 | - |
| - | 100 | 10 |
| - | 101 | 25 |

The best bid is 99, and the best ask is 100.

A new buy order at 100 or higher can match against the best available ask.

## Matching Example

Suppose the order book contains:

```text
Sell Order:
Price = 100
Quantity = 10
```

A new buy order arrives:

```text
Buy Order:
Price = 100
Quantity = 15
```

The matching engine executes:

```text
Trade 1:
Price = 100
Quantity = 10
```

The sell order is completely filled.

The buy order still has 5 units remaining, so the remaining quantity is inserted into the buy book at price 100.

This is called a partial fill.

## Data Structures

I'll begin with straightforward data structures and improve them after benchmarking.

Initial design:

```cpp
struct Order {
    uint64_t orderId;
    int64_t price;
    uint32_t quantity;
    uint64_t timestamp;
};
```

The initial implementation will use:

- An ordered map to maintain price levels.
- A FIFO list to maintain orders at each price.
- An unordered map to find orders using their IDs.

After establishing a working implementation, I'll compare alternative data structures and measure their performance.

## Project Structure

```text
low-latency-matching-engine/
│
├── include/
│   ├── order.hpp
│   ├── trade.hpp
│   ├── order_book.hpp
│   └── matching_engine.hpp
│
├── src/
│   ├── main.cpp
│   ├── order_book.cpp
│   └── matching_engine.cpp
│
├── tests/
│   ├── order_book_test.cpp
│   ├── matching_test.cpp
│   └── cancellation_test.cpp
│
├── benchmarks/
│   ├── insertion_benchmark.cpp
│   ├── matching_benchmark.cpp
│   └── cancellation_benchmark.cpp
│
├── docs/
│   ├── architecture.md
│   ├── matching_algorithm.md
│   └── performance_analysis.md
│
├── CMakeLists.txt
├── README.md
└── .gitignore
```

## Development Plan

I'll develop the project in stages so that each part can be tested independently.

### Stage 1: Basic Order Book

- Define order and trade structures.
- Create buy and sell order books.
- Insert orders at different price levels.
- Maintain price priority.

### Stage 2: Matching Engine

- Implement price-time priority.
- Match incoming buy and sell orders.
- Handle partial and complete executions.
- Generate trade records.

### Stage 3: Order Management

- Implement order cancellation.
- Implement order modification.
- Handle invalid orders.
- Maintain order ID indexing.

### Stage 4: Testing

Test different scenarios, including:

- Multiple orders at the same price.
- Orders with different prices.
- Partial executions.
- Complete executions.
- Order cancellations.
- Empty order books.
- Invalid order requests.

### Stage 5: Performance Optimization

Once the implementation is correct, I'll focus on improving performance.

Areas to investigate:

- Dynamic memory allocation.
- Cache locality.
- Memory alignment.
- Pointer chasing.
- Branch prediction.
- Object pools.
- Custom allocators.

I'll use Linux profiling tools to understand where the actual bottlenecks occur.

### Stage 6: Benchmarking

I'll measure the performance of individual operations:

- Order insertion.
- Order cancellation.
- Order matching.
- Trade execution.

The measurements will include:

- Orders processed per second.
- Average latency.
- p50 latency.
- p95 latency.
- p99 latency.
- p99.9 latency.

I'll compare the initial implementation against optimized versions and document the results.

### Stage 7: Advanced Improvements

After completing the core engine, I'll explore:

- Market data processing.
- Binary communication protocols.
- Single-producer/single-consumer queues.
- Multithreading.
- CPU pinning.
- NUMA awareness.
- Linux networking with epoll and io_uring.

These are extensions, not requirements for the initial matching engine.

## Building the Project

Requirements:

- Linux
- GCC or Clang with C++20 support
- CMake

Clone the repository:

```bash
git clone <repository-url>
cd low-latency-matching-engine
```

Configure and build:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

Run:

```bash
./build/matching_engine
```

Run tests:

```bash
ctest --test-dir build --output-on-failure
```

## Performance Analysis

One of the main goals is to understand how different implementation choices affect performance.

For example:

- Does an object pool reduce allocation overhead?
- Does a different order book data structure improve cache locality?
- How does the number of price levels affect matching latency?
- How does CPU pinning affect latency variation?

I'll use benchmarks and profiling results to answer these questions.

Performance results will be added here as the implementation progresses.

## Current Progress

- [ ] Project setup and build configuration
- [ ] Order and trade structures
- [ ] Buy and sell order books
- [ ] Price-time priority
- [ ] Matching engine
- [ ] Partial and complete executions
- [ ] Order cancellation
- [ ] Unit testing
- [ ] Initial benchmarks
- [ ] Memory optimization
- [ ] CPU profiling
- [ ] Tail-latency analysis
- [ ] Advanced networking

## Final Goal

Build a working matching engine, understand its performance at the CPU and memory level, and gradually turn it into a more efficient low-latency system.

The emphasis throughout this project is on understanding the implementation, measuring results, and explaining why each optimization makes a difference.
