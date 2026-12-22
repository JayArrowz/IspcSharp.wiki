## Build your first kernel

Use a .NET 11 SDK for this walkthrough. The sample targets .NET 10, so install that runtime as well. The runtime package has builds for .NET 8, 9, 10 and 11. The generator runs in the compiler, so its compiler requirements are separate from the application's target framework.

```sh
dotnet new console -n SimdDemo -f net10.0
cd SimdDemo
```

Add this group directly inside `<Project>` in `SimdDemo.csproj`. Keep the versions of the [runtime](https://www.nuget.org/packages/IspcSharp) and [generator](https://www.nuget.org/packages/IspcSharp.Generators) together. Use 1.3.1 for the new CPU features. The example below also runs on 1.3.0.

```xml
<ItemGroup>
  <PackageReference Include="IspcSharp" Version="1.3.1" />
  <PackageReference Include="IspcSharp.Generators" Version="1.3.1"
                    OutputItemType="Analyzer" ReferenceOutputAssembly="false" PrivateAssets="all" />
</ItemGroup>
```

Replace `Program.cs` with this complete program.

```csharp
using System;
using IspcSharp;

float[] input = [-2, 0, 1, 3, 5, 8, 13, 21, 34];
float[] output = new float[input.Length];
Kernels.Scale_Simd(input, output, 2f, input.Length);
Console.WriteLine(string.Join(", ", output));

public static partial class Kernels
{
    [Spmd]
    public static void Scale(float[] src, float[] dst, float gain, int count)
    {
        foreach (int i in Spmd.Range(count))
            dst[i] = src[i] * gain;
    }
}
```

Run `dotnet run -c Release`. Expect `-4, 0, 2, 6, 10, 16, 26, 42, 68`.

## What just ran?

A **kernel** is the function you want to apply to a collection. In the example, `i` identifies one element. `gain` is uniform, so every lane uses the same value. `src[i]` varies between lanes. The generator processes a group of lanes (a **gang**) together. On an eight-float vector, eight elements fit in the first group and the ninth goes through the tail.

| Call | When to use it |
|---|---|
| `Kernels.Scale(...)` | Step through the original scalar loop in a debugger. |
| `Kernels.Scale_Simd(...)` | Vectorize the work on one thread. Start here. |
| `Kernels.Scale_ParallelSimd(...)` | Split large independent batches across workers. Try this after measuring the single-thread version. |

Keep the input and output at least `count` elements long. A write to `dst[i]` must be independent of other iterations. Shifted views of the same array can violate this rule.

## Check the output

Insert this before the class declaration to test a partial final group.

```csharp
int n = 3 * Spmd.LaneCount + 1;
float[] data = new float[n];
for (int i = 0; i < n; i++) data[i] = i - 5;
KernelVerifier.AssertMatches(n, i => 2f * data[i],
    dst => Kernels.Scale_Simd(data, dst, 2f, n));
```

## More examples

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs. Start with `Filter.cs` for compaction, `Tiles.cs` for spatial work or `Half.cs` for half precision. Run the app with the managed implementation first. [Native acceleration](https://github.com/JayArrowz/IspcSharp/wiki/Native-acceleration) describes the optional library.

If the compiler cannot find `Scale_Simd`, see [Diagnostics and testing](https://github.com/JayArrowz/IspcSharp/wiki/Diagnostics-and-testing). To build against a checkout, see [Building and benchmarking](https://github.com/JayArrowz/IspcSharp/wiki/Building-and-benchmarking).
