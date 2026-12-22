## How close is C# to native ISPC?

On one Ryzen 9 5900X core, IspcSharp finished **within 1% of native ISPC with unrolled reductions** across 24 matched cases. Google Highway delivered **1.13× the throughput of IspcSharp** overall. The three process averages against unrolled ISPC were 1.037×, 0.992× and 1.000×. Treat the overall difference as a near tie.

[Download all timings and ratios](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/simd-results.csv) · [Download the benchmark harness, raw rounds and interactive report](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/SIMD-comparison.zip)

## Overall comparison

**Speedup = competitor time ÷ IspcSharp time.** A result above 1× favors IspcSharp. The overall ratio is the geometric mean across the matched cases in each row. Compare implementations on shared cases when coverage differs.

| Competitor | Cases | IspcSharp speedup | IspcSharp leads | Close or variable | Competitor leads |
|---|---:|---:|---:|---:|---:|
| Native ISPC 1.32.0 | 24 | 1.08× | 8 | 7 | 9 |
| Native ISPC with four accumulators | 24 | 1.01× | 6 | 9 | 9 |
| Google Highway 1.4.0 | 24 | 0.88× | 6 | 7 | 11 |
| Handwritten .NET SIMD | 17 | 1.20× | 10 | 5 | 2 |
| TensorPrimitives 10.0.10 | 7 | 1.33× | 5 | 1 | 1 |
| Scalar C# | 24 | 9.22× | 24 | 0 | 0 |

A lead requires a speed advantage greater than 5% in the same direction in all three processes. This practical threshold leaves close or changing results in the middle column. It differs from the [CI slowdown rule](https://github.com/JayArrowz/IspcSharp/wiki/Benchmark-results).

## What drives the result?

- **Reduction strategy matters.** Native ISPC used one accumulator in the ordinary dot product and sum of squares. Giving each four independent accumulators moved IspcSharp's relative scores from 1.69× and 3.08× to 0.98× and 0.99×. Only those two rows differ between the ISPC columns.
- **Filter density changes the winner.** IspcSharp beat Highway by 3.55× at 1% selectivity. Highway was about 1.84× as fast at 50%. Both preserve unused output. The separate full-store experiments changed unused output at 1% and 50%, so they are excluded here.
- **Random access costs vary.** The large random gather was close to Highway. The range-minimum query needs several dependent lookups. It achieved 1.75× over scalar C# while trailing both native implementations.
- **Other gaps remain.** Highway achieved about 2.57× IspcSharp's throughput for bit counting. IspcSharp led for the packed dot product and large vector addition.

## All 24 cases

The time column is IspcSharp's median in microseconds. The next columns are relative speedups for IspcSharp. `Filter` percentages mean the target match rate. `SharedLookup` percentages mean the probability of a group sharing a key. The shared table has 16,384 floats and the random gather table has 1,048,576.

| Workload | Elements | Ours (µs) | vs ISPC | vs ISPC unrolled | vs Highway |
|---|---:|---:|---:|---:|---:|
| ArrayMax | 4,194,304 | 290.05 | 0.84× | 0.84× | 0.51× |
| BitCounts | 262,147 | 85.49 | 1.12× | 1.12× | 0.39× |
| ByteSaturateAdd | 4,194,304 | 120.45 | 0.80× | 0.80× | 0.94× |
| ByteSaturateAdd | 65,536 | 1.27 | 0.76× | 0.76× | 0.75× |
| ClampScale | 4,194,304 | 715.91 | 0.74× | 0.74× | 0.77× |
| ClampScale | 65,536 | 10.57 | 0.55× | 0.55× | 0.51× |
| CoherentLoop | 65,536 | 527.80 | 0.94× | 0.94× | 0.90× |
| DotProduct | 1,048,576 | 71.01 | 1.69× | 0.98× | 0.98× |
| Filter 1% | 1,048,576 | 136.13 | 1.38× | 1.38× | 3.55× |
| Filter 50% | 1,048,576 | 900.62 | 3.01× | 3.01× | 0.54× |
| Filter 99% | 1,048,576 | 449.38 | 0.88× | 0.88× | 1.10× |
| IntMix | 4,194,304 | 631.10 | 0.95× | 0.95× | 0.87× |
| NewtonSqrt | 1,048,576 | 2,112.22 | 0.92× | 0.92× | 0.75× |
| PackedDot | 262,147 | 5.50 | 1.59× | 1.59× | 1.12× |
| RandomGather | 1,048,576 | 740.26 | 1.18× | 1.18× | 1.01× |
| RmqQuery | 1,048,576 | 4,118.01 | 0.76× | 0.76× | 0.68× |
| SharedLookup 0% | 1,048,576 | 401.01 | 1.42× | 1.42× | 1.18× |
| SharedLookup 100% | 1,048,576 | 238.55 | 0.93× | 0.93× | 0.95× |
| SharedLookup 90% | 1,048,576 | 357.64 | 0.99× | 0.99× | 0.85× |
| ShortFixedPoint | 4,194,304 | 212.49 | 1.02× | 1.02× | 1.01× |
| ShortFixedPoint | 65,536 | 3.26 | 1.01× | 1.01× | 0.99× |
| SumOfSquares | 1,048,576 | 38.31 | 3.08× | 0.99× | 1.06× |
| UnsignedMix | 262,147 | 45.65 | 0.67× | 0.67× | 0.67× |
| VectorAdd | 16,777,216 | 4,513.63 | 1.42× | 1.42× | 1.41× |

## Reproduce the experiment

The harness uses the [3a61e79 benchmark source](https://github.com/JayArrowz/IspcSharp/tree/3a61e7912c467db6b48f1fa770ae9c71a7d91a6b/benchmarks/IspcSharp.Benchmarks) and handcrafted ports. The measured host used Linux, AVX2, .NET 10.0.10, Clang 23.1.7, Highway 1.4.0 and ISPC 1.32.0. The C++ build targets Zen 3. These comparisons cover one CPU, one thread and the inputs shown. Intel, Apple Silicon and multicore CI figures use different baselines.

1. Extract the harness and follow its `README.md`. Use the top-level results. The `first` subdirectory holds an exploratory run with different filter stores.
2. Build the pinned benchmark project in Release. Run `bash build.sh /path/to/IspcSharp` in the harness directory with the ISPC compiler on your path and Highway headers installed.
3. Run `CPU=4 bash run.sh` with an available logical CPU. Run `python3 report.py` and open `SIMD-comparison.html`. The report includes selectable competitors, absolute timings and run ranges.

All variants used the same pinned arrays in each case. Setup, allocation and validation were excluded. Native calls include the managed transition. Each process warmed up the methods and collected 20 timed batches per method with alternating order in randomized pairs. Tiered compilation was off. The per-case result is the median of three ratios of process medians. Individual times are independent medians, so dividing rounded cells may differ slightly.

Checks compared exact outputs for these inputs, except floating sums checked against a double accumulator with a relative error ceiling of 0.01% for SIMD and 0.1% for scalar. Handwritten .NET code used `Vector<T>` and AVX2 intrinsics. TensorPrimitives required separate clamp and scale passes. Other implementations or data distributions may change the rankings.
