<div align="center">
<h1>codspeed-cpp</h1>

[![CI](https://github.com/CodSpeedHQ/codspeed-cpp/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/CodSpeedHQ/codspeed-cpp/actions/workflows/ci.yml)
[![Discord](https://img.shields.io/badge/chat%20on-discord-7289da.svg)](https://discord.com/invite/MxpaCfKSqF)
[![CodSpeed Badge](https://img.shields.io/endpoint?url=https://codspeed.io/badge.json)](https://codspeed.io/CodSpeedHQ/codspeed-cpp)

</div>

This mono-repo contains the integration libraries for using CodSpeed in C++:

- [`codspeed-google-benchmark`](./google_benchmark/): Google Benchmark compatibility layer for CodSpeed
- [`codspeed-core`](./core/): The CodSpeed core library used to integrate with Codspeed runners

## Instruments

`codspeed-cpp` supports three CodSpeed instruments:

- **[CPU Simulation](https://codspeed.io/docs/instruments/cpu)**: deterministic, low-variance measurements for CPU-bound code on standard CI runners.
- **[Walltime](https://codspeed.io/docs/instruments/walltime)**: real elapsed wall-clock time on bare-metal [Macro Runners](https://codspeed.io/docs/features/macro-runners), covering I/O, database queries, network calls, and multithreading.
- **[Memory](https://codspeed.io/docs/instruments/memory)**: native heap allocation counts and peak RSS tracking.

## Usage

The library can be used with both [CMake](https://codspeed.io/docs/benchmarks/cpp#cmake) and [Bazel](https://codspeed.io/docs/benchmarks/cpp#bazel). If you need further information to integrate CodSpeed to your project, please feel free to open an issue or ask for help on our discord server.
