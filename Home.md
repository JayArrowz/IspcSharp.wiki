IspcSharp turns a C# loop into SIMD code at compile time. Write the operation for one element, then call the generated method to process several elements at once. For large independent batches you can also split the work across cores.

**[Run your first kernel](https://github.com/JayArrowz/IspcSharp/wiki/Getting-started)** · **[Download the 38-example cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip)** · [Source code](https://github.com/JayArrowz/IspcSharp)

These guides target **1.3.1**. The quickstart also works with 1.3.0. For the new CPU features use 1.3.1 or [build from source](https://github.com/JayArrowz/IspcSharp/wiki/Building-and-benchmarking). The managed runtime works without a separate native compiler.

## Start here

- [Getting started](https://github.com/JayArrowz/IspcSharp/wiki/Getting-started) · Install both packages and verify a first kernel.
- [Writing kernels](https://github.com/JayArrowz/IspcSharp/wiki/Writing-kernels) · Choose a domain, write helpers and return reductions.
- [ISPC concept map](https://github.com/JayArrowz/IspcSharp/wiki/ISPC-concept-map) · Map ISPC concepts to C# constructs and runtime calls.

## Work with data

- [Filtering and lookups](https://github.com/JayArrowz/IspcSharp/wiki/Filtering-and-lookups) · Filter a slice, compact a mask or broadcast a repeated key.
- [Spatial kernels](https://github.com/JayArrowz/IspcSharp/wiki/Spatial-kernels) · Compare rows, tiles, Mandelbrot and transposed matrices.
- [Structs and layout](https://github.com/JayArrowz/IspcSharp/wiki/Structs-and-layout) · Use fixed arrays, generated storage and structure-of-arrays layouts.
- [Integer and bit operations](https://github.com/JayArrowz/IspcSharp/wiki/Integer-and-bit-operations) · Handle narrow, signed and unsigned values, bit counts and packed dot products.
- [Vector math](https://github.com/JayArrowz/IspcSharp/wiki/Vector-math) · Pair sine and cosine, choose precision and test approximate results.

## Control execution

- [Control flow](https://github.com/JayArrowz/IspcSharp/wiki/Control-flow) · Use coherent conditions, varying loops and unmasked execution.
- [Runtime API](https://github.com/JayArrowz/IspcSharp/wiki/Runtime-API) · Control tails, masked loads, scans, shuffles and gathers directly.
- [Tasks and atomics](https://github.com/JayArrowz/IspcSharp/wiki/Tasks-and-atomics) · Launch work in phases and count repeated keys safely.
- [Native acceleration](https://github.com/JayArrowz/IspcSharp/wiki/Native-acceleration) · Choose FP16 arithmetic and INT8 matrix tiles with managed fallbacks.

## Measure and troubleshoot

- [Performance tuning](https://github.com/JayArrowz/IspcSharp/wiki/Performance-tuning) · Read profile counters and tune unrolling, prefetch and streaming.
- [Benchmark results](https://github.com/JayArrowz/IspcSharp/wiki/Benchmark-results) · Interpret the AMD, Intel and Apple Silicon CI snapshot.
- [SIMD library comparison](https://github.com/JayArrowz/IspcSharp/wiki/SIMD-library-comparison) · Compare native ISPC, Google Highway and .NET across 24 cases.
- [Diagnostics and testing](https://github.com/JayArrowz/IspcSharp/wiki/Diagnostics-and-testing) · Resolve compiler diagnostics and test boundary cases.
- [Generator reference](https://github.com/JayArrowz/IspcSharp/wiki/Generator-reference) · Check supported attributes, buffers and expressions.
- [Building and benchmarking](https://github.com/JayArrowz/IspcSharp/wiki/Building-and-benchmarking) · Build from source and reproduce performance measurements.

## How fast is it?

On one Ryzen 9 5900X core, IspcSharp came within 1% of native ISPC with unrolled reductions across 24 cases. Google Highway achieved 1.13× IspcSharp's throughput overall. See the [per-workload results](https://github.com/JayArrowz/IspcSharp/wiki/SIMD-library-comparison) before choosing a strategy for your own data.
