# Performance

Performance is always relative, depending on the scenario and other factors such as hardware, operating system, etc. The results below are therefore indicative rather than absolute.

The benchmark below compares the performance of building SQL queries using the [Builder](../builders/builder.md), [Fluent Builder](../builders/fluent-builder/fluent-builder.md), and Dapper's [SqlBuilder](https://github.com/DapperLib/Dapper/tree/main/Dapper.SqlBuilder).

> [!NOTE]
> This benchmark does not measure SQL execution times.

Each runtime was benchmarked separately, so `Ratio` compares against Dapper's `SqlBuilder` on the same runtime.

``` ini

BenchmarkDotNet v0.16.0-preview.2, Windows 11 (10.0.26300.9974)
Intel Core Ultra 9 275HX 2.70GHz, 1 CPU, 24 logical and 24 physical cores
.NET SDK 11.0.100
  [Host]             : .NET 11.0.0 (11.0.0, 11.0.26.53018), X64 RyuJIT x86-64-v3
  .NET 11.0          : .NET 11.0.0 (11.0.0, 11.0.26.53018), X64 RyuJIT x86-64-v3
  .NET Framework 4.8 : .NET Framework 4.8 (4.8.10009.0), X64 RyuJIT VectorSize=256

Legends:
  Categories  : All categories of the corresponded method, class, and assembly
  Mean        : Arithmetic mean of all measurements
  Ratio       : Mean of the ratio distribution ([Current]/[Baseline])
  Allocated   : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)
  1 ns        : 1 Nanosecond (0.000000001 sec)

```

| Method                           | Runtime            | Categories   | Mean        | Ratio | Allocated |
|--------------------------------- |------------------- |------------- |------------:|------:|----------:|
| SqlBuilder (Dapper)              | .NET 11.0          | Simple query |    337.8 ns |  1.00 |   2.91 KB |
| Builder                          | .NET 11.0          | Simple query |    486.3 ns |  1.44 |   4.22 KB |
| FluentBuilder                    | .NET 11.0          | Simple query |    534.1 ns |  1.58 |    4.3 KB |
| Builder (Reuse parameters)       | .NET 11.0          | Simple query |    702.1 ns |  2.08 |   4.45 KB |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Simple query |    769.5 ns |  2.28 |   4.54 KB |
|                                  |                    |              |             |       |           |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Simple query |    866.0 ns |  1.00 |   3.16 KB |
| Builder                          | .NET Framework 4.8 | Simple query |  1,646.7 ns |  1.90 |   5.32 KB |
| FluentBuilder                    | .NET Framework 4.8 | Simple query |  1,888.1 ns |  2.18 |   5.25 KB |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Simple query |  2,144.0 ns |  2.48 |   5.23 KB |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Simple query |  2,393.6 ns |  2.76 |   5.16 KB |
|                                  |                    |              |             |       |           |
|                                  |                    |              |             |       |           |
| SqlBuilder (Dapper)              | .NET 11.0          | Large query  |  3,952.0 ns |  1.00 |  42.41 KB |
| Builder                          | .NET 11.0          | Large query  |  6,491.3 ns |  1.64 |  44.47 KB |
| FluentBuilder                    | .NET 11.0          | Large query  |  7,265.9 ns |  1.84 |   44.3 KB |
| Builder (Reuse parameters)       | .NET 11.0          | Large query  |  5,128.2 ns |  1.30 |  19.74 KB |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Large query  |  5,710.1 ns |  1.44 |  19.59 KB |
|                                  |                    |              |             |       |           |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Large query  |  9,629.0 ns |  1.00 |  46.78 KB |
| Builder                          | .NET Framework 4.8 | Large query  | 23,135.7 ns |  2.40 |  61.98 KB |
| FluentBuilder                    | .NET Framework 4.8 | Large query  | 27,981.4 ns |  2.91 |  68.44 KB |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Large query  | 16,056.8 ns |  1.67 |  22.93 KB |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Large query  | 20,387.2 ns |  2.12 |  29.38 KB |

Refer to the [benchmark project](https://github.com/mishael-o/Dapper.SimpleSqlBuilder/tree/main/src/Benchmark/SimpleSqlBuilder.BenchMark) for more information.
