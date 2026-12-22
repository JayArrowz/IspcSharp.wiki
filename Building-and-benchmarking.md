## Build a checkout

Use the .NET 11 SDK and the .NET 10 and 11 runtimes. The benchmark project targets .NET 10. Run these commands in Bash.

```sh
git clone https://github.com/JayArrowz/IspcSharp.git
cd IspcSharp
dotnet build IspcSharp.sln -c Release
dotnet test tests/IspcSharp.Tests/IspcSharp.Tests.csproj -c Release
DOTNET_EnableHWIntrinsic=0 dotnet test tests/IspcSharp.Tests/IspcSharp.Tests.csproj -c Release
```

In PowerShell set `$env:DOTNET_EnableHWIntrinsic = "0"` in a separate session before running fallback tests. For optional FP16 or AMX see [Native acceleration](https://github.com/JayArrowz/IspcSharp/wiki/Native-acceleration).

## Use source references

For a project next to the cloned repository, replace the NuGet references with these project references. Adjust the paths for your solution.

```xml
<ItemGroup>
  <ProjectReference Include="../IspcSharp/src/IspcSharp/IspcSharp.csproj" />
  <ProjectReference Include="../IspcSharp/src/IspcSharp.Generators/IspcSharp.Generators.csproj"
                    OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
</ItemGroup>
```

## Run the benchmarks

Start with a single BenchmarkDotNet class. The second command compares lookups on identical arrays. The third runs the entire suite.

```sh
dotnet run -c Release --project benchmarks/IspcSharp.Benchmarks -- --filter '*DotProductBench*'
dotnet run -c Release --project benchmarks/IspcSharp.Benchmarks -- --lookup-pairs lookup-pairs.csv
dotnet run -c Release --project benchmarks/IspcSharp.Benchmarks -- --filter '*'
```

Read the banner for vector widths, architecture and enabled instruction sets. Compare the same inputs, runtime, CPU affinity and worker count. Keep instrumentation off for timing. To compare widths on AVX-512 hardware, try `DOTNET_PreferredVectorBitWidth=256` in a separate process and confirm the resulting width.

## Refresh the GitHub Actions report

Run [CI](https://github.com/JayArrowz/IspcSharp/actions/workflows/ci.yml) manually on `main`, or include `[benchmarks]` in the message of the head commit pushed to `main`. The combined report job updates the [README performance link](https://github.com/JayArrowz/IspcSharp#performance). Ordinary documentation commits leave the benchmark link alone.

The default baseline is the parent commit, skipping an automatic report-link commit when applicable. To measure a series of changes, add a `Benchmark-base` Git trailer with the full SHA of an ancestor to the benchmark request. CI measures both revisions on the same runner with tiered compilation disabled. The suite uses ten measured iterations on macOS and seven on Linux and Windows. If a benchmark changed between revisions, that change also affects the comparison.

## Source guide

| Location | Contents |
|---|---|
| [Runtime](https://github.com/JayArrowz/IspcSharp/tree/main/src/IspcSharp) | Vectors, masks, memory, math, task groups and native dispatch |
| [Generator](https://github.com/JayArrowz/IspcSharp/tree/main/src/IspcSharp.Generators) | Roslyn analysis, lowering and diagnostics |
| [Tests](https://github.com/JayArrowz/IspcSharp/tree/main/tests/IspcSharp.Tests) | Scalar references, edge cases and generator tests |
| [Benchmarks](https://github.com/JayArrowz/IspcSharp/tree/main/benchmarks/IspcSharp.Benchmarks) | General, feature and CPU benchmarks |
| [Report scripts](https://github.com/JayArrowz/IspcSharp/tree/main/.github/scripts) | Runner orchestration, report generation and link updates |

[Benchmark results](https://github.com/JayArrowz/IspcSharp/wiki/Benchmark-results) explains CI results. To reproduce the separate AVX2 library comparison use the harness on [SIMD library comparison](https://github.com/JayArrowz/IspcSharp/wiki/SIMD-library-comparison).
