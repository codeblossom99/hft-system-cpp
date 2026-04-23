# hft-system-cpp

A C++ project for learning high-frequency trading system design.

## Goal
Build a small interview-oriented HFT-style system with:
- market data handling
- strategy engine
- order flow simulation
- latency-aware architecture

## Initial milestone
Market Data Simulator -> Strategy Engine -> Console Output

## Build

```bash
cmake -S . -B build
cmake --build build
./build/hft_system