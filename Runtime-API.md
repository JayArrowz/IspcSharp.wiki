## Run one group at a time

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

The runtime works without the generator. `Spmd.Foreach` invokes a delegate for each group. `ctx.Base` is its starting index, `ctx.Index` contains the element indices and `ctx.Active` marks valid lanes. The parallel version can schedule several groups concurrently.

```csharp
public static void Tonemap(float[] input, float[] output, float exposure)
{
    Spmd.ParallelForeach(input.Length, (in SpmdContext ctx) =>
    {
        if (ctx.IsFullGang)
        {

            var x = VFloat.Load(input, ctx.Base);
            (VFloat.One - VectorMath.Exp(-(x * exposure))).Store(output, ctx.Base);
        }
        else
        {

            var x = VFloat.LoadMasked(input, ctx.Base, ctx.Active);
            (VFloat.One - VectorMath.Exp(-(x * exposure))).StoreMasked(output, ctx.Base, ctx.Active);
        }
    });
}
```

Try it inside a static method of the same class.

```csharp
int n = 3 * Spmd.LaneCount + 1;
float[] input = Enumerable.Range(0, n).Select(i => i / 10f).ToArray();
KernelVerifier.AssertMatches(n, i => 1f - MathF.Exp(-input[i] * 1.5f),
    output => Tonemap(input, output, 1.5f));
```

Use full loads and stores when the whole group fits. A mask prevents invalid tail addresses from being accessed. An unmasked load followed by a blend cannot protect an invalid read. Keep shared captures read-only and give workers disjoint output.

## Scan, shuffle and inspect lanes

```csharp
var active = VMask.FirstN(3);
var v = VInt.ProgramIndex + 1;
var offsets = Lanes.ExclusiveScanAdd(v, active);
Check(offsets.GetLane(2) == 3);
var row = Lanes.Broadcast(v, 1);
Check(Reduce.Equal(row, active, out int shared) && shared == 2);
var swapped = Lanes.Shuffle(v, v + 100, VInt.ProgramIndex + VInt.LaneCount);
Check(swapped.GetLane(0) == 101);
int total = 0;
foreach (int lane in Spmd.ForeachActive(active))
    total += v.GetLane(lane);
Check(total == 6 && active.ToBitmask() == 7UL);
```

`ExclusiveScanAdd` sums earlier active lanes. Integer lanes also have `ExclusiveScanAnd` and `ExclusiveScanOr`. A two-input shuffle indexes their concatenation and returns zero outside it. `Rotate` wraps and `ShiftLanes` zero-fills. `Reduce.Equal` returns false for an empty mask. Use `VMaskD`, `VMaskS` or `VMaskB` when the element width changes.

## Keep a separate loop condition per lane

```csharp
var remaining = VInt.ProgramIndex;
var steps = VInt.Zero;
Spmd.While(VMask.All, active => active & (remaining > VInt.Zero),
    (ref LoopState s) =>
    {
        steps = steps.Blend(s.Active, steps + 1);
        remaining = remaining.Blend(s.Active, remaining - 1);
    });
Check(steps.GetLane(3) == 3);
```

Use `s.Break(mask)`, `s.Continue(mask)` and `s.Return(mask)` to shrink the active set. Blend updates with the current `s.Active`. Propagate returned lanes when nesting runtime loops. For a conditional block, `Spmd.If(active, condition, then, else)` supplies a separate mask to each callback.

## Gather and scatter safely

```csharp
float[] table = [10, 20, 30];
float[] dst = new float[3];
var active = VMask.FirstN(3);
var indices = VInt.ProgramIndex;
var x = Memory.Gather(table, indices, active);
Memory.Scatter(dst, indices, x * 2f, active);
Check(dst.SequenceEqual(new float[] { 20, 40, 60 }));
```

Use `Memory.GatherCoherent` for groups likely to repeat a key. `LoadStrided` and `StoreStrided` address a field in interleaved records. Use plain contiguous memory when you control the layout. See [Structs and layout](https://github.com/JayArrowz/IspcSharp/wiki/Structs-and-layout) and [Filtering and lookups](https://github.com/JayArrowz/IspcSharp/wiki/Filtering-and-lookups).
