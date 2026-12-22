Use this table to translate an ISPC programming pattern into C#. IspcSharp works with a subset of C# and an explicit runtime API. Existing `.ispc` files require a port.

| ISPC | IspcSharp |
|---|---|
| `varying float` / `int` / `double` / `long` | `VFloat` / `VInt` / `VDouble` / `VLong` (+ `VDouble2` / `VLong2` for double / 64-bit-int precision at float-gang width) |
| `varying int8` / `int16` | Native byte/short lanes for compatible pointwise stores. General expressions use widening loads into int lanes and narrowing stores. |
| `varying bool` / execution mask | `VMask` (32-bit float/int gangs) / `VMaskD` (64-bit double/long gangs) / `VMaskS` / `VMaskB` (16/8-bit gangs), `Widen`/`Narrow` to convert |
| `uniform float` | plain `float` (broadcasts implicitly in mixed expressions) |
| `programIndex` / `programCount` | `VInt.ProgramIndex` / `Spmd.LaneCount` |
| `foreach (i = 0 ... n)` | `Spmd.Foreach(n, kernel)` or `[Spmd]` + `Spmd.Range(n)` |
| `foreach` 2D / `foreach_tiled` | `Spmd.Range2D(w, h)` / `Spmd.Range2DTiled(w, h[, tw, th])` in `[Spmd]` · `Spmd.Foreach2D` at runtime |
| Task parallelism | `_ParallelSimd` (eligible kernels) / `Spmd.ParallelForeach(n, kernel)` |
| divergent `while` / `break` / `continue` / `return` | plain C# statements in `[Spmd]` (per-lane masks) · `Spmd.While` + `LoopState` at runtime |
| `cfor` / `cwhile` | `Spmd.Coherent(condition)` in a varying loop |
| `unmasked` | `if (Spmd.Unmasked()) { ... }` |
| `launch` / `sync` | `SpmdTaskGroup.Launch` / `Sync` |
| `cif` (coherent if) | `if (Spmd.Coherent(cond))` in `[Spmd]` / `Spmd.If` / `mask.Any()` |
| `select(cond, a, b)` | ternary `?:` in `[Spmd]` · `VFloat.Select(mask, a, b)` / `x.Blend(mask, v)` |
| `reduce_add/min/max` | `sum += x` / `m = Math.Min(m, x)` patterns in `[Spmd]` · `Reduce.Add/Min/Max` (masked overloads) |
| gather / scatter | `a[expr]` / `a[expr] = x` in `[Spmd]` · `Memory.Gather` / `Memory.Scatter` (masked, float/int/double/long) |
| 2-D arrays (`float m[][]`) | `float[,]`/`int[,]`/`double[,]` params in `[Spmd]` (`a[row, col]`, row-major flat view) |
| `struct` + member functions | `[SpmdStruct]` + `[SpmdFunction]` (varying companion held SoA in registers) |
| Uniform struct parameter | Fields broadcast across the gang. Uniform member indices can be expressions. A varying index requires a gather (ISPC101). |
| Fixed array member | Use `[SpmdArray(3)]` and a literal member index inside a varying local. |
| return / export a `struct` | `[Spmd]`/`[SpmdFunction]` returning a `[SpmdStruct]` (`return new Stats { … };`) |
| array of structs (AoS) | `S[]` buffer param (`buf[i].field` · same-width fields, incl. mixed `float`+`int`) |
| uniform scaffolding (FFT, matmul) | `Spmd.Range` loop nested in uniform `for`/`while`/`if`, scaffolding runs as scalar C# |
| stdlib (`sin`, `exp`, `rsqrt`, ...) | `VectorMath`, branch-free approximations, float + double |
| `shuffle` / `rotate` / `broadcast` / `shift` | `Lanes.Shuffle` / `Rotate` / `Broadcast` / `ShiftLanes` |
| `soa<N>` | `BlockedSoa<T>`, `[SpmdStruct(SoaBlockSize = N)]`, `SoaFloat2` / `SoaFloat3` |
| `foreach_active` / `foreach_unique` | `Spmd.ForeachActive` / `Spmd.ForeachUnique` |
| `packed_load_active` / `packed_store_active` | `Memory.PackedLoadActive` / `Memory.PackedStoreActive` |
| `reduce_equal` / `exclusive_scan_*` | `Reduce.Equal` / `Lanes.ExclusiveScanAdd`, `And`, `Or` |
| `--instrument` | `[Spmd(Instrument = true)]` |

## Where to go next

- [Generator reference](https://github.com/JayArrowz/IspcSharp/wiki/Generator-reference) covers types, expressions and attributes.
- [Runtime API](https://github.com/JayArrowz/IspcSharp/wiki/Runtime-API) covers explicit vector and mask operations.
- [Control flow](https://github.com/JayArrowz/IspcSharp/wiki/Control-flow) explains per-lane exits and unmasked execution.
- [SIMD library comparison](https://github.com/JayArrowz/IspcSharp/wiki/SIMD-library-comparison) compares matched native ISPC, Highway and .NET implementations.
