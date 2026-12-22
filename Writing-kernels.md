## From a branch to a masked store

Put the method in a partial class and import `IspcSharp`. The input below can contain negative values and values above one. Each lane chooses its clamped value before scaling it.

```csharp
using IspcSharp;

public static partial class Kernels          // must be partial
{
    [Spmd]
    public static void ClampScale(float[] input, float[] output, float scale, int count)
    {
        foreach (var i in Spmd.Range(count))
        {
            float x = input[i];
            if (x < 0f)      x = 0f;
            else if (x > 1f) x = 1f;
            output[i] = x * scale;
        }
    }
}
```

Call `Kernels.ClampScale_Simd(input, output, 2.5f, input.Length)`. A uniform `if` selects a path for the group. A varying condition can select different results in each lane. Inspect `ctx.Active` in the [Runtime API](https://github.com/JayArrowz/IspcSharp/wiki/Runtime-API) when you need direct control.

## Return a reduction

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

```csharp
[Spmd]
public static float SumOfSquares(float[] input, int count)
{
    float sum = 0f;
    foreach (var i in Spmd.Range(count))
        sum += input[i] * input[i];
    return sum;
}

[Spmd]
public static long WideSum(int[] input, int count)
{
    long sum = 0;
    foreach (var i in Spmd.Range(count))
        sum += input[i];
    return sum;
}
```

Try it inside a static method of the same class.

```csharp
float[] values = [1, 2, 3, 4];
Check(SumOfSquares_Simd(values, 4) == 30);
int[] big = [int.MaxValue, int.MaxValue, 1];
Check(WideSum_Simd(big, 3) == 4294967295L);
```

Initialize the accumulator before the range. Use `+=`, `Math.Min` or `Math.Max` with the accumulator on the left. A `long` accumulator avoids overflowing an `int` sum. For a more precise sum of float data, use a `double` accumulator. Parallel reductions combine partial results and can round differently.

## Reuse a helper

```csharp
private const float Scale = 1.1920929e-7f;
private const int LowBits = 9;

[SpmdFunction]
public static float Unit(int bits) => (bits >>> LowBits) * Scale;

[Spmd]
public static void Units(int[] bits, float[] o, int count)
{
    foreach (var i in Spmd.Range(count))
        o[i] = Unit(bits[i]) * 2.5f;
}
```

Try it inside a static method of the same class.

```csharp
int[] bits = [0, 512, 1024];
float[] output = new float[3];
Units_Simd(bits, output, 3);
Check(output[1] == 2.5f * Scale);
```

The constants are uniform. Helpers operate on values and can call other helpers. Qualify a helper in another partial class with its type name. Keep helpers free of side effects, recursion and buffer parameters. For structured arguments see [Structs and layout](https://github.com/JayArrowz/IspcSharp/wiki/Structs-and-layout).

## Choose an iteration domain

| Marker | Iteration space |
|---|---|
| `Range(n)` or `Range(start, end)` | One dimension. The end is exclusive. |
| `Range2D(w, h)` | Consecutive x coordinates within each row. |
| `Range2DTiled(w, h)` | Cache blocks, 64×64 by default. Supply tile width and height to tune. |
| `Range2DCompact(w, h)` | Groups spanning neighboring rows. See [Spatial kernels](https://github.com/JayArrowz/IspcSharp/wiki/Spatial-kernels). |

Only the innermost range vectorizes. Keep counters, swaps and setup in uniform C# outside it. A recurrence such as `a[i] = a[i - 1] + x` is unsafe across independent lanes. Use a scan when appropriate.

## Parallel execution

For a top-level range over ordinary arrays the generator usually emits `_ParallelSimd`. The one-dimensional path defaults to `minChunkSize = 16384`. Parallel starts and joins cost time, so measure small jobs with `_Simd`. Use `[Spmd(GenerateParallel = false)]` to opt out. Spans, rectangular arrays, struct buffers and loops inside uniform control flow can limit generation to `_Simd`. Parallelize independent outer work with [Tasks and atomics](https://github.com/JayArrowz/IspcSharp/wiki/Tasks-and-atomics).
