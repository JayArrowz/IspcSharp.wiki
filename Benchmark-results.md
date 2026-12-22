## Choose a comparison

- **SIMD against scalar C#** shows the benefit of vectorizing a workload. The table below includes parallel SIMD speedup over the same scalar reference.
- **Feature against feature** isolates a decision such as compact tiles versus rows.
- **Revision against revision** compares the same method before and after changes. A method can slow down and still beat the scalar version.
- **IspcSharp against native ISPC, Google Highway and .NET SIMD** uses a separate [single-core AVX2 experiment](https://github.com/JayArrowz/IspcSharp/wiki/SIMD-library-comparison).

## Cross-platform snapshot

These geometric means come from [CI run 51099008624](https://github.com/JayArrowz/IspcSharp/actions/runs/51099008624/attempts/1#summary-157815805836) at [7ec8b9f](https://github.com/JayArrowz/IspcSharp/commit/7ec8b9fa2d256ca7b36acbeaf5252f45fc828311). Follow the [README](https://github.com/JayArrowz/IspcSharp#performance) for the most recent combined report. Each ratio divides a runner's own scalar time by its SIMD time. These ratios cannot rank the CPUs by absolute speed.

| CI runner | Single thread | Parallel SIMD |
|---|---:|---:|
| Linux · AMD EPYC 9V45 | 9.11× | 14.4× |
| Linux · same model, AVX-512 disabled | 8.82× | 14.3× |
| Windows · AMD EPYC 9V74 | 9.31× | 15.9× |
| Windows · same model, AVX-512 disabled | 9.10× | 15.6× |
| macOS · Intel Core i7-8700B | 7.24× | 9.97× |
| macOS · Apple M1 VM | 6.78× | 10.4× |

## What changed by workload?

- Compact traversal achieved **1.33–1.87×** over rows across those configurations. Coherent loops measured **1.21–2.10×** over ordinary varying loops. Different input distributions can change the outcome.
- Streaming reads achieved **0.61–0.92×** against normal cached reads. Prefetching ranged from **0.77× to 1.65×**. Leave hints off until measurements support them.
- On the Apple M1 VM, direct FP16 multiplication of 262,144 values took **15.06 µs** versus **2,575.3 µs** for scalar .NET `Half`. The **171×** ratio is specific to this kernel and reference. The Intel Mac used managed half arithmetic.
- All CI machines used the packed-dot fallback for the INT8 matrix tile. These timings do not establish AMX hardware performance.

## Read slowdown warnings

A warning requires more than 3% extra elapsed time, non-overlapping BenchmarkDotNet mean ± error intervals and relative standard deviations of at most 10%. This is a screening rule. Inspect raw time, variability and repeated measurements before attributing a difference to code.

The snapshot flagged 25 of 846 matched revision comparisons. Four repeated across two Windows runs with AVX-512 disabled. The final differences were `IntMix` +10.5%, `RmqBuild` +10.7% single-threaded and +3.6% parallel at different sizes, and `ShortFixedPoint` +5.7%. These did not consistently reproduce on the local Ryzen. See the [flagged cases and repeat checks](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/revision-checks.csv).

Parallel scaling divides single-thread SIMD time by parallel SIMD time. Parallel efficiency divides scaling by the reported logical processor count. Neither includes the initial gain over scalar code.

[Feature benchmark history](https://github.com/JayArrowz/IspcSharp/blob/main/benchmarks/FeatureResults.md) · [Building and benchmarking](https://github.com/JayArrowz/IspcSharp/wiki/Building-and-benchmarking) · [Performance tuning](https://github.com/JayArrowz/IspcSharp/wiki/Performance-tuning)
