## Structure of arrays or array of structs?

When each operation uses only one field, a separate array per field puts neighboring values together. When you need to preserve an interleaved format, measure the conversion cost against the number of passes you will run. The generator leaves the input layout intact.

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

## Group records into blocks

Place these types outside the partial class.

```csharp
[SpmdStruct(SoaBlockSize = 8)]
public struct SamplePoint
{
    public float Position;
    public int Id;
}
```



```csharp
float[] xyz = [1, 2, 3, 4, 5, 6, 7, 8, 9];
var separate = SoaFloat3.FromInterleaved(xyz);
Check(separate.X[1] == 4);
var blocks = BlockedSoa<float>.FromInterleaved(xyz, 3, 2);
blocks.Field(1, 0)[0] = 70;
blocks.ToInterleaved(xyz);
Check(xyz[6] == 70 && blocks.Field(1, 0).Length == 1);

var points = new SamplePoint__Soa(11);
points.Get_Id(1)[2] = 7;
points.Get_Position(1)[2] = 3.5f;
Check(points.Get_Id(1).Length == 3);
```

The first block holds two XYZ records. The second holds one, so its field span has length one. In the generated container, block size eight leaves three points in the last block. Generated blocks accept homogeneous primitive fields or a mix of `float` and `int` without array members. `SoaFloat2` and `SoaFloat3` expose `LoadGang`, `StoreGang`, `StoreGangMasked` and `ToInterleaved`.

## Pass a struct to a helper

Place these types outside the partial class.

```csharp
[SpmdStruct] public struct Complex { public float Re, Im; }
```

```csharp
[SpmdFunction]
public static Complex CMul(Complex a, Complex b)
    => new Complex { Re = a.Re * b.Re - a.Im * b.Im, Im = a.Re * b.Im + a.Im * b.Re };

[Spmd]
public static void MulSpectra(float[] ar, float[] ai, float[] br, float[] bi, float[] cr, float[] ci, int n)
{
    foreach (var i in Spmd.Range(n))
    {
        Complex a = new Complex { Re = ar[i], Im = ai[i] };
        Complex b = new Complex { Re = br[i], Im = bi[i] };
        Complex c = CMul(a, b);
        cr[i] = c.Re; ci[i] = c.Im;
    }
}
```

Try it inside a static method of the same class.

```csharp
float[] real = new float[1], imag = new float[1];
MulSpectra_Simd([1], [2], [3], [4], real, imag, 1);
Check(real[0] == -5 && imag[0] == 10);
```

Each field gets its own vector in the generated `__V` companion. Keep struct helpers in a namespace that can resolve this companion.

## Return several reductions

Place these types outside the partial class.

```csharp
[SpmdStruct] public struct Stats { public float Sum, Min, Max; }
```

```csharp
[Spmd]
public static Stats Summarize(float[] a, int count)
{
    float sum = 0f, mn = float.MaxValue, mx = float.NegativeInfinity;
    foreach (var i in Spmd.Range(count))
    {
        sum += a[i];
        mn = Math.Min(mn, a[i]);
        mx = Math.Max(mx, a[i]);
    }
    return new Stats { Sum = sum, Min = mn, Max = mx };
}
```

Try it inside a static method of the same class.

```csharp
var s = Summarize_Simd([3, 7, -2], 3);
Check(s.Sum == 8 && s.Min == -2 && s.Max == 7);
```

## Update mixed fields in place

Place these types outside the partial class.

```csharp
[SpmdStruct] public struct Hit { public float T; public int Id; }
```

```csharp
[Spmd]
public static void BumpHits(Hit[] hits, float dt, int count)
{
    foreach (var i in Spmd.Range(count))
    {
        Hit h = hits[i];
        h.T = h.T + dt;
        h.Id = h.Id + 1;
        hits[i] = h;
    }
}
```

Try it inside a static method of the same class.

```csharp
Hit[] hits = new Hit[32];
BumpHits_Simd(hits, 0.25f, hits.Length);
Check(hits.All(h => h.T == 0.25f && h.Id == 1));
```

Fields of different 32-bit types can share a struct buffer. This can incur gathers and scatters. A struct buffer can also prevent generating `_ParallelSimd`.

## Fixed arrays inside structs

Place these types outside the partial class.

```csharp
[SpmdStruct]
public struct Poly
{
    [SpmdArray(3)] public float[] Coef;
    [SpmdArray(2)] public int[]   Tag;
    public float Bias;
}
```

```csharp
[SpmdFunction]
public static float EvalPoly(Poly p, float x)
    => p.Coef[0] + p.Coef[1] * x + p.Coef[2] * (x * x) + p.Bias;

[Spmd]
public static void ApplyPoly(float[] c0, float[] c1, float[] c2, float[] bias,
                             float[] x, float[] o, int count)
{
    foreach (var i in Spmd.Range(count))
    {

        Poly p = new Poly { Coef = new float[] { c0[i], c1[i], c2[i] }, Tag = new int[2], Bias = bias[i] };
        o[i] = EvalPoly(p, x[i]);
    }
}
```

Try it inside a static method of the same class.

```csharp
float[] dst = new float[1];
ApplyPoly_Simd([1], [2], [3], [4], [2], dst, 1);
Check(dst[0] == 21);
```

A varying local expands each fixed-size member into independent vectors. Use literal member indices. A uniform struct parameter stays scalar, permits uniform expressions as indices and can gather using varying indices. Keep it read-only in the range. See [the struct test kernels](https://github.com/JayArrowz/IspcSharp/blob/main/tests/IspcSharp.Tests/StructAndFunctionTests.cs) for additional combinations.
