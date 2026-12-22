## Choose rows or tiles

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

Start with `Spmd.Range2D(width, height)` for row-major data. Use `Range2DTiled` to revisit a smaller neighborhood while it is in cache. Use `Range2DCompact` when nearby rows have similar loop counts. Compact tiles group 4, 8 or 16 lanes into 2×2, 4×2 or 4×4 pixels. Both x and y vary. Edge masks cover incomplete tiles.

```csharp
[Spmd(Instrument = true)]
public static void TileSteps(int[] counts, int[] output, int width, int height)
{
    foreach (var (x, y) in Spmd.Range2DCompact(width, height))
    {
        int index = (y * width) + x;
        int remaining = counts[index];
        int sum = 0;
        while (remaining > 0)
        {
            sum += 120 / remaining;
            remaining--;
        }

        output[index] = sum;
    }
}
```

Try it inside a static method of the same class.

```csharp
const int width = 13, height = 7;
int[] steps = Enumerable.Range(0, width * height).Select(i => i % 5).ToArray();
int[] dst = new int[steps.Length], expected = new int[steps.Length];
TileSteps(steps, expected, width, height);
TileSteps_Simd(steps, dst, width, height);
Check(dst.SequenceEqual(expected));
TileSteps_ParallelSimd(steps, dst, width, height);
Check(dst.SequenceEqual(expected));
```

The generator can choose a row path for short or irregular countdowns. Compare the same inputs with the row marker. `Spmd.Foreach2DCompact` gives runtime code the two coordinate vectors and the mask.

## Render a Mandelbrot tile

Each pixel can finish on a different iteration. Start with contiguous rows and vary the domain marker to measure the effect of grouping similar pixels.

```csharp
[Spmd]
public static void Mandelbrot(int[] iters, float minX, float minY, float dx, float dy,
                              int maxIter, int width, int height)
{
    foreach (var (x, y) in Spmd.Range2D(width, height))
    {
        float cx = minX + x * dx, cy = minY + y * dy;
        float zx = 0f, zy = 0f;
        int i = 0;
        while (zx * zx + zy * zy < 4f && i < maxIter)
        {
            float n = zx * zx - zy * zy + cx;
            zy = 2f * zx * zy + cy;
            zx = n;
            i++;
        }
        iters[y * width + x] = i;
    }
}
```

Try it inside a static method of the same class.

```csharp
int[] image = new int[32 * 16];
Mandelbrot_Simd(image, -2f, -1f, 0.125f, 0.125f, 64, 32, 16);
Check(image[8 * 32 + 16] == 64);
```

## Matrix multiplication

The outer loops run as ordinary C#. A column read in `b` is strided, which can emit `ISPC101`. Transpose once to make both reads contiguous when the right matrix is reused.

```csharp
[Spmd]
public static void MatMulT(float[,] a, float[,] bT, float[,] c, int n, int m, int p)
{
    for (int row = 0; row < n; row++)
        for (int col = 0; col < p; col++)
        {
            float sum = 0f;
            foreach (var k in Spmd.Range(m))
                sum += a[row, k] * bT[col, k];
            c[row, col] = sum;
        }
}
```

Try it inside a static method of the same class.

```csharp
float[,] a = { { 1, 2, 3 } };
float[,] b = { { 4 }, { 5 }, { 6 } };
var result = new float[1, 1];
MatMulT_Simd(a, Memory.Transposed(b), result, 1, 3, 1);
Check(result[0, 0] == 32);
```

Use `Memory.Transpose(source, destination)` with a preallocated destination for repeated conversions. Rectangular arrays and outer scaffolding keep this kernel single-threaded. The [benchmark source](https://github.com/JayArrowz/IspcSharp/blob/main/benchmarks/IspcSharp.Benchmarks/Benchmarks.cs) also shows the FFT stages and how to distribute independent rows.
