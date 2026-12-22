## Method shape

Write a static method in a partial type. Place one `foreach` over a `Spmd.Range*` marker in the method. Setup, reductions and trailing statements are supported. Uniform `if`, `for` and `while` around the range remain scalar. Start with [Writing kernels](https://github.com/JayArrowz/IspcSharp/wiki/Writing-kernels).

| Attribute | Purpose |
|---|---|
| `[Spmd]` | Generate `_Simd` and, where supported, `_ParallelSimd`. |
| `[Spmd(GenerateParallel = false)]` | Request only the single-threaded companion. |
| `[Spmd(Instrument = true)]` | Emit a shared `Name_Profile` with counters. |
| `[Spmd(AggressiveOptimization = true)]` | Request optimized JIT compilation on the first call. |
| `[Spmd(Streaming = true)]` | Request non-temporal stores for suitable float or double output. |
| `[Spmd(Unroll = 2)]` | Override reduction unrolling. Use 1 through 4, or 0 for automatic. |
| `[SpmdFunction]` | Generate a varying helper from a side-effect-free method on values. |
| `[SpmdStruct]` | Generate a companion with a vector per field. |
| `[SpmdStruct(SoaBlockSize = 8)]` | Also generate a blocked storage type. |
| `[SpmdArray(3)]` | Expand a fixed-size member in a varying struct. |

## Types and memory

| Data | How it is represented |
|---|---|
| `float` and `int` | `VFloat` and `VInt` with `VMask`. Use scalar parameters for uniform values. |
| `double` or `long` buffers | `VDouble` or `VLong` with `VMaskD`. Keep buffers within a compatible width. |
| Wider intermediates over 32-bit data | `VDouble2` or `VLong2` keeps the full number of input lanes. |
| `byte` and `short` | Native-width lanes for recognized pointwise operations. Mixed expressions generally promote to int lanes. |
| `ushort`, `uint` and `ulong` | Use same-width buffers. See [Integer and bit operations](https://github.com/JayArrowz/IspcSharp/wiki/Integer-and-bit-operations). |
| `Half` | Explicit float conversion for wider calculation or direct half arithmetic. |
| `Span<T>` or `ReadOnlySpan<T>` | Single-threaded generated code. |
| Rectangular primitive arrays | Row-major views of `float[,]`, `int[,]`, `long[,]` or `double[,]`. Narrow rectangular buffers are unsupported. |
| Struct buffers | Use supported same-width fields. See [Structs and layout](https://github.com/JayArrowz/IspcSharp/wiki/Structs-and-layout). |

A contiguous index such as `a[i + offset]` can stay contiguous when assigned to a local. A varying index such as `a[ids[i]]` requires a gather. Indexed stores require scatters. Supply valid ranges and handle repeated destinations explicitly.

## Expressions

- Arithmetic, comparisons, boolean conditions, ternaries and integer bitwise operations work in the relevant lane types. Use `<<`, `>>` or `>>>` with uniform or varying counts where supported. Integer division, remainder and some wide conversions can be costly.
- Use `=`, `+=`, `-=`, `*=`, `/=`, integer compound bitwise assignments and increment or decrement on locals. A pre-loop reduction variable has stricter rules than a lane local.
- Numeric `const` and `static readonly` fields can broadcast even when declared on another type. Names like `MathF.PI` and `float.MaxValue` also work. Avoid shadowing `Math` or `Span`. Rename a local if it competes with a constant and produces `ISPC003`.
- Use supported `Math` and `MathF` calls. See [Vector math](https://github.com/JayArrowz/IspcSharp/wiki/Vector-math) for pairs, rounding and precision.
- Use [masked branches and loops](https://github.com/JayArrowz/IspcSharp/wiki/Control-flow), the [conditional append pattern](https://github.com/JayArrowz/IspcSharp/wiki/Filtering-and-lookups) or [atomic updates](https://github.com/JayArrowz/IspcSharp/wiki/Tasks-and-atomics) for writes that need special handling.

## Wide integer example

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

```csharp
[Spmd]
public static void Hash(long[] input, long[] output, int count)
{
    foreach (var i in Spmd.Range(count))
    {
        long x = input[i];
        x = x ^ (x >> 33);
        x = x * 0x5555555555555555L;
        x = x ^ (x >> 29);
        output[i] = x;
    }
}
```

Try it inside a static method of the same class.

```csharp
long[] src = Enumerable.Range(0, 35).Select(i => (long)i).ToArray();
long[] dst = new long[src.Length], expected = new long[src.Length];
Hash(src, expected, src.Length);
Hash_Simd(src, dst, src.Length);
Check(dst.SequenceEqual(expected));
```

The arithmetic assumes unchecked wraparound. Integer multiply and divide can require multiple instructions or scalar work on some CPUs. See [Diagnostics and testing](https://github.com/JayArrowz/IspcSharp/wiki/Diagnostics-and-testing).
