## My generated method is missing

1. Check that the project containing the annotated method references both packages. Verify the analyzer settings in [Getting started](https://github.com/JayArrowz/IspcSharp/wiki/Getting-started).
2. Run `dotnet --info` and check which SDK the project selected. If Roslyn reports an analyzer built for a newer compiler, try the .NET 11 SDK. Check any `global.json` that pins an older SDK.
3. Build from the command line and resolve the first generator diagnostic. A missing method can be a consequence of another error.
4. Inspect the generated files in `obj/Release/<framework>/generated/` after running `dotnet build -c Release -t:Rebuild -p:EmitCompilerGeneratedFiles=true`. Search for the kernel name.

## What the diagnostics mean

| Code | Action |
|---|---|
| `ISPC001` | Mark the containing type `partial`. |
| `ISPC002` | Reduce the method to a supported range loop and setup. |
| `ISPC003` | Simplify the expression named in the message or move unsupported work outside the range. |
| `ISPC004` | Check parameter types in the [Generator reference](https://github.com/JayArrowz/IspcSharp/wiki/Generator-reference). |
| `ISPC005` | Only the single-threaded companion is available. Check for spans, rectangular arrays, struct buffers or outer control flow. |
| `ISPC100` | Field access in an array of structs. Compare separate arrays for frequently read fields. |
| `ISPC101` | Indexed read. Try contiguous storage, a transposed matrix or grouping related keys. |
| `ISPC102` | Indexed write. Check for repeated destinations before parallelizing. |
| `ISPC103` | Integer division or remainder. Check cost and the semantics of negative operands before substituting shifts. |
| `ISPC104` | A double/integer conversion may execute per lane. Try moving it out of the loop. |

The 100-series messages flag potential performance costs. The cookbook deliberately triggers some of them, including gathers and scatters on compact tiles. Verify that an alternative is actually faster before changing the algorithm.

## Test boundaries and assumptions

- Include zero and one element, a full group, one less and one more. Use the lane count for the actual type.
- Include all-true, all-false and mixed masks. For filters check the count, order and unused destination. For lookups test repeated and random keys. For parallel work include a size above the chunk threshold.
- Compare finite float results with `KernelVerifier.AssertMatches` or inspect `KernelVerifier.Verify` for mismatch indices. The default tolerance scales as `1e-5 × max(1, abs(expected))`. Test nonfinite values explicitly. For integer data compare the entire result exactly.
- Use an independent expected result for `Spmd.Unmasked` or a per-lane `return`. The scalar source can have different semantics in those cases.

## Check hardware and software paths

Run the cookbook from [Getting started](https://github.com/JayArrowz/IspcSharp/wiki/Getting-started) in Release. On Bash, use `DOTNET_EnableHWIntrinsic=0 dotnet run -c Release` for a separate software-fallback process. To see the vector width, print `VFloat.LaneCount` or `VByte.LaneCount`. For the full test suite see [Building and benchmarking](https://github.com/JayArrowz/IspcSharp/wiki/Building-and-benchmarking).
