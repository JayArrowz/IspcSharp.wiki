## Keep matching values in order

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

This example keeps values above a threshold and doubles them. Use only the returned prefix. The sentinel after it remains unchanged.

```csharp
[Spmd]
public static int Filter(float[] input, float[] output, float threshold, int n)
{
    int written = 0;
    foreach (int i in Spmd.Range(n))
    {
        if (input[i] > threshold)
            output[written++] = input[i] * 2f;
    }

    return written;
}
```

Try it inside a static method of the same class.

```csharp
float[] src = [0, 7, 1, 9, 3];
float[] dst = [-1, -1, -1];
int count = Filter_Simd(src, dst, 4f, src.Length);
Check(count == 2 && dst.SequenceEqual(new float[] { 14, 18, -1 }));
```

Use a top-level 1-D range, an explicit `int` cursor and a single `if` with no `else`. The loop can only use the cursor and output in the append. Destinations can hold floats or ints. The parallel version counts matches per chunk, computes offsets in order and writes disjoint slices. Aliased input and output arrays use the serial SIMD path. For in-place filtering, keep the cursor at or behind the current source position.

Allocate for the worst case unless you know the match count. For sparse matches the generator can combine several masks before visiting selected lanes. Dense inputs can benefit from copying entire groups. Measure sparse, mixed and dense data separately.

## Filter a slice without copying

```csharp
[Spmd]
public static int FilterSpan(ReadOnlySpan<float> values, Span<float> output, float cutoff, int count)
{
    int written = 0;
    foreach (int i in Spmd.Range(count))
    {
        if (values[i] > cutoff)
            output[written++] = values[i];
    }

    return written;
}
```

Try it inside a static method of the same class.

```csharp
float[] src = [99, 2, 8, 1, 99];
Span<float> dst = stackalloc float[3];
int count = FilterSpan_Simd(src.AsSpan(1, 3), dst, 5f, 3);
Check(count == 1 && dst[0] == 8);
```

## Repeated lookup keys

Use `Spmd.CoherentIndex` for runs of equal keys. It preserves the index value. A shared lookup can broadcast one table entry when active keys agree. Different keys still produce individual results. All active keys must be valid.

```csharp
[Spmd]
public static void DirectLookup(int[] table, int[] keys, int[] output, int start, int end)
{
    foreach (int i in Spmd.Range(start, end))
        output[i] = table[Spmd.CoherentIndex(keys[i])];
}
```

Try it inside a static method of the same class.

```csharp
int[] table = [15, 24, 37];
int[] keys = Enumerable.Repeat(1, 4 * Spmd.LaneCount).Append(2).ToArray();
int[] dst = new int[keys.Length];
DirectLookup_Simd(table, keys, dst, 0, keys.Length);
Check(dst.SequenceEqual(keys.Select(i => table[i])));
```

Ordinary `table[keys[i]]` produces a gather. For random keys, benchmark both forms with the same arrays. Changing table size changes cache behavior. For a histogram where multiple keys write one destination, see [Tasks and atomics](https://github.com/JayArrowz/IspcSharp/wiki/Tasks-and-atomics).

## Pack and expand a mask by hand

```csharp
var indices = VInt.ProgramIndex;
var selected = indices < new VInt(3);
int[] packed = new int[3];
int count = Memory.PackedStoreActive(packed, 0, indices + 10, selected);
var expanded = Memory.PackedLoadActive(packed, 0, selected);
Check(count == 3 && expanded.GetLane(2) == 12 && expanded.GetLane(3) == 0);
```

Use the same mask to expand a packed prefix. Inactive positions become zero. For rank offsets and shuffles, see [Runtime API](https://github.com/JayArrowz/IspcSharp/wiki/Runtime-API).
