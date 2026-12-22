## Split work into phases

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

Use `_ParallelSimd` for one independent array operation. Use `SpmdTaskGroup` for a grid or multiple launches that share a synchronization point. In this example a second phase consumes the first phase's output.

```csharp
int[] values = new int[24];
using var tasks = new SpmdTaskGroup();
tasks.Launch(4, 3, 2, t => values[t.Index] = t.X + 10 * t.Y + 100 * t.Z);
tasks.Sync();
tasks.Launch(values.Length, t => values[t.Index] *= 2);
tasks.Sync();
Check(values[23] == 246);
```

`X` varies fastest. `Index` is `(Z * SizeY + Y) * SizeX + X`. The one- and two-dimensional overloads fill missing dimensions with one. Use a single producer. `Sync()` waits for workers and propagates failures. Disposal joins outstanding work. Use single-threaded SIMD inside a worker to avoid nested parallel loops.

## Avoid races in a histogram

A scatter to repeated keys can lose updates. `Atomic.Add` can update a shared integer bin even when two lanes or threads choose the same key. This kernel ignores negative keys. The caller bounds the remaining keys to the bin count.

```csharp
[Spmd]
public static void Histogram(int[] keys, int[] bins, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        if (keys[i] >= 0)

            Atomic.Add(bins, keys[i], 1);

    }
}
```

Try it inside a static method of the same class.

```csharp
int[] keys = Enumerable.Range(0, 65536).Select(i => i % 4).ToArray();
int[] bins = new int[4];
Histogram_ParallelSimd(keys, bins, keys.Length);
Check(bins.All(x => x == 16384));
```

## Combine duplicates before an atomic update

```csharp
int[] bins = new int[2];
var keys = VInt.ProgramIndex & VInt.One;
foreach (var (key, group) in Spmd.ForeachUnique(keys, VMask.All))
    Atomic.Add(bins, key, group.CountActive());
Check(bins[0] == VInt.LaneCount / 2 && bins[0] == bins[1]);
```

`ForeachUnique` visits distinct active integer keys in first-occurrence order. Use the actual active mask for a partial group. `Atomic.Min`, `Max` and `CompareExchange` also accept `int[]`. The vector overloads take an active mask last. With many hot bins, compare against per-worker histograms followed by a merge.
