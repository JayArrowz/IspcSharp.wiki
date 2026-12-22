## Start with a measured loop

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

Keep the scalar loop, verify it, and compare it with `_Simd` before adding threads. Repeat with realistic inputs, including a partial group, a large working set and patterns that make neighboring lanes disagree.

## Inspect a kernel

```csharp
[Spmd(Instrument = true)]
public static void ProfiledLookup(int[] indices, int[] table, int[] output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        int key = indices[i];
        if (Spmd.Coherent(key >= 0))
            output[i] = table[Spmd.CoherentIndex(key)];
        else
            output[i] = 100 / key;
    }
}
```

Try it inside a static method of the same class.

```csharp
int[] ids = Enumerable.Range(0, 65).Select(i => i % 2 == 0 ? 0 : -1).ToArray();
int[] output = new int[ids.Length];
ProfiledLookup_Profile.Reset();
ProfiledLookup_Simd(ids, [42], output, ids.Length);
var m = ProfiledLookup_Profile.Snapshot();
Check(m.Calls == 1 && output[0] == 42 && output[1] == -100);
Console.WriteLine($"Active {m.ActiveLanePercent:F1}% / tail {m.ScalarTailPercent:F1}%");
```

`[Spmd(Instrument = true)]` shares counters between generated variants. Call `Reset` before starting work and `Snapshot` after workers join. Disable instrumentation when measuring speed.

| Signal | What to try |
|---|---|
| High `ScalarTailPercent` | Batch small calls. This also counts alignment peeling. |
| Many `DivergentBranches` or low `ActiveLanePercent` | Group similar work and compare `Spmd.Coherent` or compact tiles. |
| Many `Gathers` or `Scatters` | Store fields separately, reorder keys or transpose a reused matrix. |
| More workers bring little improvement | Measure memory bandwidth, chunk size and contention. |

Lane utilization counts loop steps and branch arms. It does not weight them by instruction cost. A shared lookup can count as one gather even if it broadcasts.

## Compare cache hints

```csharp
int w = System.Numerics.Vector<int>.Count;
int[] src = Enumerable.Range(0, w * 4).ToArray();
Memory.Prefetch<int>(src, 2 * w, PrefetchHint.L1);
var v = Memory.LoadStreaming<int>(src, w);
Check(v[0] == w && v[w - 1] == 2 * w - 1);
```

Prefetch hints `L1`, `L2`, `L3` and `NonTemporal` are best effort. A future gather can pass a `VInt` and active mask. An unsupported CPU or out-of-range hint does nothing. The actual load still requires a full valid vector. Streaming reads target write-combining memory. They lost to cached reads across all six configurations in the [CI snapshot](https://github.com/JayArrowz/IspcSharp/wiki/Benchmark-results).

## Stream large outputs

```csharp
[Spmd(Streaming = true)]
public static void WriteOnce(float[] src, float[] dst, int n)
{
    foreach (int i in Spmd.Range(n))
        dst[i] = src[i] + 1f;
}
```

Try it inside a static method of the same class.

```csharp
float[] src = new float[4097], dst = new float[src.Length];
WriteOnce_Simd(src, dst, src.Length);
Check(dst.All(v => v == 1f));
```

Non-temporal stores may help large float or double outputs that will not be reused soon. The generator handles alignment, ordinary stores where needed and a final fence. The low-level `Memory.AddStreaming` and `Memory.MultiplyHigh` bulk helpers return the first unprocessed index. Always finish the remainder, which can be the whole range.

## Tune reductions and startup separately

The default `Unroll = 0` lets the generator choose. Straight-line reductions can split a dependency chain across up to four independent accumulators. A pair such as `VDouble2` uses two registers. Multiple reductions, large helpers or control flow can reduce the factor. Try `[Spmd(Unroll = 2)]` or another factor from 1 to 4 and measure both small and large buffers.

For repeated short calls, `[Spmd(AggressiveOptimization = true)]` requests optimized code on first use. This raises compilation cost and bypasses tiered profile-guided optimization. Measure startup separately from sustained throughput. For local commands see [Building and benchmarking](https://github.com/JayArrowz/IspcSharp/wiki/Building-and-benchmarking).
