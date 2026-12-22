## Coherent branches

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

Use `Spmd.Coherent` when neighboring elements usually take the same branch. An entire group can skip an expensive arm. A simple arithmetic selection may instead compile to a blend. Always compare with ordinary `if` on representative data.

```csharp
[Spmd]
public static void CheapBranch(float[] input, float[] output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        float x = input[i];
        if (Spmd.Coherent(x > 0f))
            output[i] = (x * 2f) + 1f;
        else
            output[i] = x - 1f;
    }
}
```

Try it inside a static method of the same class.

```csharp
float[] a = [-2, 0, 1, 3];
float[] dst = new float[4];
CheapBranch_Simd(a, dst, a.Length);
Check(dst.SequenceEqual(new float[] { -3, -1, 3, 7 }));
```

## Different trip counts

The two loops each sum the integers from zero up to the limit, exclusive. A lane with a nonnegative limit `n` ends at `n * (n - 1)`. While all lanes run, the generator can skip mask updates. Once a lane stops, it resumes with masks at the current iteration. Nested loops or early exits can keep the ordinary masked implementation.

```csharp
[Spmd]
public static void CoherentLoops(int[] limits, int[] output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        int j = 0;
        int x = 0;
        while (Spmd.Coherent(j < limits[i]))
        {
            x += j;
            j++;
        }

        for (int k = 0; Spmd.Coherent(k < limits[i]); k++)
            x += k;
        output[i] = x;
    }
}
```

Try it inside a static method of the same class.

```csharp
int[] limits = Enumerable.Range(0, 37).Select(i => 5 + i % 4).ToArray();
int[] dst = new int[limits.Length];
CoherentLoops_Simd(limits, dst, limits.Length);
Check(dst.SequenceEqual(limits.Select(n => n * (n - 1))));
```

## When an inactive lane must participate

`Spmd.Unmasked()` temporarily runs the block across the entire gang when at least one lane reaches it. The surrounding mask then resumes. Here one positive input causes **all** lanes to receive 10. Only the positive lane increments to 11. An all-zero gang skips the block.

```csharp
[Spmd]
public static void Unmasked(int[] input, int[] output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        int x = 0;
        if (input[i] > 0)
        {
            if (Spmd.Unmasked())
                x = 10;
            x++;
        }

        output[i] = x;
    }
}
```

Try it inside a static method of the same class.

```csharp
int[] src = new int[Spmd.LaneCount];
src[0] = 1;
int[] dst = new int[src.Length];
Unmasked_Simd(src, dst, src.Length);
Check(dst[0] == 11 && dst.Skip(1).All(x => x == 10));
```

Every address and divisor in this block must be valid for every lane. Scalar tails run one element at a time. The scalar version of this example cannot reproduce a cross-lane effect. The marker excludes compact tiles, early exits and an attached `else`.

## Early exits

- `continue` skips the rest of the current iteration. Prefer it for a top-level element guard.
- `break` leaves a varying loop for the affected lanes.
- A bare `return;` in a generated kernel retires the affected lanes. In the scalar source it exits the whole method. Use an independent reference if this difference matters.
- Put value returns after the range. Use `LoopState` to manage the same decisions with the [Runtime API](https://github.com/JayArrowz/IspcSharp/wiki/Runtime-API).
