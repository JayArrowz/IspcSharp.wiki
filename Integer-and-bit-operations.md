## Saturation, widening and narrowing

The [runnable cookbook](https://raw.githubusercontent.com/wiki/JayArrowz/IspcSharp/assets/Cookbook.zip) puts methods in `public static partial class Recipes` and uses `System`, `System.Linq` and `IspcSharp`. Run `dotnet run -c Release` in the extracted directory. The examples use `Check(condition)` to throw if a result differs.

The generator uses **native byte or short lanes** for a single compatible pointwise store. On AVX2 this processes 32 bytes or 16 shorts per gang. Recognized operations include full-range saturating add/subtract, signed high-half multiplication (`>> 16`), wrapping addition and subtraction, bitwise operations, min/max and simple comparisons with a ternary selection. Operands must fit the lane type. Other expressions use `VInt` lanes, so mixed buffers and intermediate results follow C# integer promotion.

A single `sum += input[i]` over bytes with an `int` or `long` accumulator uses `Reduce.SumBytes` unless you set an explicit unroll factor. On x86 the partial sums accumulate in 64-bit lanes until the loop ends. The result follows the accumulator type's wrapping behavior.

```csharp
[Spmd]
public static void Brighten(byte[] input, byte[] output, byte amount, int count)
{
    foreach (int i in Spmd.Range(count))
        output[i] = (byte)Math.Min(input[i] + amount, 255);
}

[Spmd]
public static void SumBytes(byte[] input, int[] result, int count)
{
    int sum = 0;
    foreach (int i in Spmd.Range(count))
        sum += input[i];
    result[0] = sum;
}

[Spmd]
public static void Q15Mul(short[] a, short[] b, short[] output, int count)
{
    foreach (int i in Spmd.Range(count))
        output[i] = (short)((a[i] * b[i]) >> 15);
}
```

Try it inside a static method of the same class.

```csharp
byte[] pixels = [0, 100, 254];
byte[] dst = new byte[3];
Brighten_Simd(pixels, dst, 20, pixels.Length);
Check(dst.SequenceEqual(new byte[] { 20, 120, 255 }));
int[] result = new int[1];
SumBytes_Simd(dst, result, 3);
Check(result[0] == 395 && Reduce.SumBytes(dst) == 395);
short[] product = new short[1];
Q15Mul_Simd([16384], [16384], product, 1);
Check(product[0] == 8192);
```

The explicit `>> 15` uses a widened product. For the signed high half use `>> 16` or `VShort.MultiplyHigh`. The ordinary narrow operations wrap. `AddSaturate` and `SubtractSaturate` clamp instead.

```csharp
var bytes = new VByte(240);
var brighter = VByte.AddSaturate(bytes, new VByte(40));
var (lo, hi) = VByte.Widen(brighter);
var (ints, _) = VShort.Widen(lo);
Check(ints.GetLane(0) == 255 && VByte.Narrow(lo, hi).GetLane(0) == 255);
```

## Guard unsigned arithmetic

Unsigned kernels accept same-width `ushort`, `uint` or `ulong` arrays and spans. Use explicit lane locals of that type. Multiple assignments, comparisons, `if`, `while`, ternaries, min/max, arithmetic (including division and remainder), shifts and bitwise operations are supported. Use casts when narrowing to `ushort`. Short intermediates widen for comparisons and division. Indexed loads/stores and varying shifts such as `x >> (int)counts[i]` use 32- or 64-bit unsigned lanes. Mixed-width buffers, general unsigned reductions and arbitrary signed/unsigned promotions remain outside this generator path. `UnsignedLanes` exposes index vectors, gather, scatter, shifts and horizontal sum/min/max directly.

```csharp
[Spmd]
public static void Arithmetic(uint[] input, uint[] divisor, uint[] output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        uint x = input[i];
        uint d = divisor[i];
        uint v = d != 0u ? x / d : x;
        if (d > 0u)
            v ^= x % d;
        else
            v += 7u;
        v = v >> (int)x;
        output[i] = LaneBits.Deposit(LaneBits.Extract(v, 0x55555555u), 0x55555555u);
    }
}
```

Try it inside a static method of the same class.

```csharp
uint[] src = Enumerable.Range(0, 37).Select(i => uint.MaxValue - (uint)i).ToArray();
uint[] d = src.Select(x => x % 5u).ToArray();
uint[] dst = new uint[src.Length], expected = new uint[src.Length];
Arithmetic(src, d, expected, src.Length);
Arithmetic_Simd(src, d, dst, src.Length);
Check(dst.SequenceEqual(expected));
```

`Extract` packs selected bits into the low positions. `Deposit` puts them back into the selected positions, clearing the rest. The scalar operations use BMI2 where available. Guard every active divisor, including remainder operations.

## Skip invalid 64-bit indices

```csharp
[Spmd]
public static void Lookup(ulong[] source, ulong[] indices, ulong[] output, int n)
{
    foreach (int i in Spmd.Range(n))
    {
        ulong k = indices[i];
        if (k != ulong.MaxValue)
            output[k] = Math.Max(source[k], 7UL) ^ (k * 3UL);
    }
}
```

Try it inside a static method of the same class.

```csharp
ulong[] src = [2, 4, 8];
ulong[] keys = [0, ulong.MaxValue, 2];
ulong[] dst = new ulong[3];
Lookup_Simd(src, keys, dst, keys.Length);
Check(dst.SequenceEqual(new ulong[] { 7, 0, 14 }));
```

For manual control, `UnsignedLanes.Index<uint>(0)` creates consecutive indices. `Gather`, `Scatter`, `Shift`, `Load16` and `Store16` work with `System.Numerics.Vector<T>`. Use `UnsignedLanes.Sum`, `Min` or `Max` for horizontal results.

## Count bits and multiply packed values

```csharp
var bits = new VInt(0b10100);
Check(LaneBits.PopCount(bits).GetLane(0) == 2);
Check(LaneBits.TrailingZeros(bits).GetLane(0) == 2);
Check(LaneBits.LeadingZeros(bits).GetLane(0) == 27);
sbyte[] a = [1, -2, 3], b = [-4, 5, 6];
Check(PackedMath.Dot(a, b) == 4);
Check(PackedMath.Dot(new byte[] { 255, 255 }, new sbyte[] { 127, 127 }) == 64770);
Check(PackedMath.Dot(new short[] { 1000 }, new short[] { 300 }) == 300000);
```

The three dot products accumulate into a wrapping `int`. The byte implementations avoid saturating intermediate pairs. Use equal input lengths. For high bits of a 32-bit unsigned product use `Spmd.MultiplyHighUnsigned(a, b)`. For fixed-size matrices see [Native acceleration](https://github.com/JayArrowz/IspcSharp/wiki/Native-acceleration).
