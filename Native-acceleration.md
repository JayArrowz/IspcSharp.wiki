## Choose the arithmetic you need

The default runtime is managed. Only direct half arithmetic and the fixed-size INT8 tile operation below use the optional native library. Both have managed fallbacks. The native ISPC compiler and Google Highway are benchmark competitors and are never required by these kernels.

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

## Half storage with float calculations

```csharp
[Spmd]
public static void HalfScale(ReadOnlySpan<Half> input, Span<Half> output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        float x = (float)input[i];
        if (x >= 0f)
            output[i] = (Half)(x * 1.25f);
    }
}
```

Try it inside a static method of the same class.

```csharp
Half[] src = [(Half)2f, (Half)(-3f)];
Half[] dst = new Half[2];
HalfScale_Simd(src, dst, 2);
Check((float)dst[0] == 2.5f && dst[1] == (Half)0);
```

Explicit float conversion lets you accumulate or transform in float before rounding to `Half` on store. The runtime equivalents are `HalfIO.Load`, `Store`, `Gather` and `Scatter`. Conversion costs matter for short kernels.

## Direct FP16 operations

```csharp
[Spmd]
public static void Product(Half[] left, Half[] right, Half[] output, int n)
{
    foreach (int i in Spmd.Range(n))
        output[i] = left[i] * right[i];
}
```

Try it inside a static method of the same class.

```csharp
Half[] a = Enumerable.Repeat((Half)1.5f, 65).ToArray();
Half[] b = Enumerable.Repeat((Half)2f, a.Length).ToArray();
Half[] dst = new Half[a.Length];
Product_Simd(a, b, dst, a.Length);
Check(dst.All(x => (float)x == 3f));
HalfMath.Apply(a, b, dst, HalfOperation.Divide);
Check(dst.All(x => (float)x == 0.75f));
Console.WriteLine($"Native FP16 available = {HalfMath.IsAccelerated}");
```

Direct add, subtract, multiply and divide round at each operation. A simple one-dimensional store can use Arm FP16 or AVX-512 FP16 for full vectors. `HalfMath.Apply` requires equal input lengths and a destination at least that long. `ApplyRange` accepts a half-open interval. Exact in-place buffers are allowed. Tails and shifted overlaps use scalar order.

## INT8 tile multiplication

```csharp
sbyte[] a = Enumerable.Repeat((sbyte)2, 16 * 64).ToArray();
sbyte[] b = Enumerable.Repeat((sbyte)-3, 16 * 64).ToArray();
int[] dst = new int[16 * 16];
MatrixTile.MultiplyTransposed(a, b, dst);
Check(dst.All(x => x == -384));
Console.WriteLine($"AMX available = {MatrixTile.IsAmxSupported}");
```

Both input arrays represent row-major 16×64 signed-byte matrices. Output `dst[16 * i + j]` is the dot product of row `i` of A and row `j` of B. The result is `A × Bᵀ`. Use separate output storage. The Linux x64 AMX path needs suitable hardware and OS tile-state permission. The fallback uses packed dot products.

## Build and load the optional library

Build on the target host with an FP16-capable C compiler on Apple Silicon or Linux arm64, or GCC 12+ with AMX headers on Linux x64. For a checkout, use `dotnet build IspcSharp.sln -c Release -p:IspcSharpNative=true`.

For a NuGet consumer, build the app first. From the extracted 1.3.1 runtime package directory, run the following with your app's actual output directory.

```sh
bash native/build.sh /absolute/path/to/your/app/bin/Release/net10.0
```

Look for `libispcsharp_cpu.so` on Linux or `libispcsharp_cpu.dylib` on macOS alongside the application. Restart the process after adding the library. The loader checks `AppContext.BaseDirectory` and CPU support. A false flag is expected on unsupported CPUs or platforms, or when intrinsics are disabled.

[Native sources](https://github.com/JayArrowz/IspcSharp/tree/main/src/IspcSharp/native) · [Managed dispatch](https://github.com/JayArrowz/IspcSharp/blob/main/src/IspcSharp/NativeKernels.cs) · [Benchmark results](https://github.com/JayArrowz/IspcSharp/wiki/Benchmark-results)
