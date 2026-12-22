## Compute sine and cosine together

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

When the two calls use the same expression in adjacent local declarations the generator can share range reduction. The runtime API returns a tuple for float or double vectors.

```csharp
[Spmd]
public static void Trig(float[] input, float[] output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        float angle = input[i];
        float c = MathF.Cos(angle);
        float s = MathF.Sin(angle);
        output[i] = c - s + (MathF.Sin(angle) * MathF.Cos(angle));
    }
}
```

Try it inside a static method of the same class.

```csharp
float[] angles = Enumerable.Range(0, 35).Select(i => i / 10f).ToArray();
KernelVerifier.AssertMatches(angles.Length, i =>
{
    float x = angles[i];
    return MathF.Cos(x) - MathF.Sin(x) + MathF.Sin(x) * MathF.Cos(x);
}, dst => Trig_Simd(angles, dst, angles.Length));
var (sin, cos) = VectorMath.SinCos(VFloat.Zero);
Check(MathF.Abs(sin.GetLane(0)) < 1e-5f && MathF.Abs(cos.GetLane(0) - 1f) < 1e-5f);
```

## Accumulate floats in double precision

```csharp
[Spmd]
public static double SumPrecise(float[] input, int count)
{
    double sum = 0d;
    foreach (int i in Spmd.Range(count))
        sum += input[i];
    return sum;
}
```

Try it inside a static method of the same class.

```csharp
float[] values = [16777216f, 1f, -16777216f];
Check(SumPrecise_Simd(values, 3) == 1d);
```

A double buffer uses half as many lanes as a float buffer. A double accumulator over floats instead uses a `VDouble2` pair at full float width. The integer equivalent is `VLong2`. Wider intermediates can reduce rounding or overflow, but they require more registers.

## Choose a math operation

| Purpose | Runtime methods |
|---|---|
| Roots and reciprocals | `Sqrt`, `Rsqrt`, `Rcp`, `Cbrt`, `Hypot` |
| Trigonometry | `Sin`, `Cos`, `SinCos`, `SinCosProduct`, `Tan`, `Asin`, `Acos`, `Atan`, `Atan2` |
| Growth and activation | `Exp`, `Log`, `Pow`, `Sigmoid`, `Tanh` |
| Bounds and interpolation | `Abs`, `Min`, `Max`, `Clamp`, `Lerp` |
| Rounding | `Floor`, `Truncate`, `Round`, `RoundToEven` |

Use the available overloads in [VectorMath.cs](https://github.com/JayArrowz/IspcSharp/blob/main/src/IspcSharp/VectorMath.cs). Generated `Math.Round(x)` uses ties to even. `MidpointRounding.AwayFromZero` selects `VectorMath.Round`. SIMD transcendental functions use approximations. A fused multiply-add can round once, and reductions can reorder terms. Test over your own input range with an appropriate tolerance. Check NaNs and infinities explicitly.
