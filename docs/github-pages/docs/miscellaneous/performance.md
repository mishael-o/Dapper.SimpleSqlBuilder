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
| SqlBuilder (Dapper)              | .NET 11.0          | Simple query |    341.2 ns |  1.00 |   2.91 KB |
| Builder                          | .NET 11.0          | Simple query |    415.9 ns |  1.22 |   3.92 KB |
| FluentBuilder                    | .NET 11.0          | Simple query |    538.7 ns |  1.58 |    4.3 KB |
| Builder (Reuse parameters)       | .NET 11.0          | Simple query |    714.7 ns |  2.09 |   4.45 KB |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Simple query |    774.4 ns |  2.27 |   4.54 KB |
|                                  |                    |              |             |       |           |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Simple query |    871.0 ns |  1.00 |   3.16 KB |
| Builder                          | .NET Framework 4.8 | Simple query |  1,553.6 ns |  1.78 |   5.04 KB |
| FluentBuilder                    | .NET Framework 4.8 | Simple query |  1,901.6 ns |  2.18 |   5.25 KB |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Simple query |  2,167.6 ns |  2.49 |   5.23 KB |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Simple query |  2,404.9 ns |  2.76 |   5.16 KB |
|                                  |                    |              |             |       |           |
|                                  |                    |              |             |       |           |
| SqlBuilder (Dapper)              | .NET 11.0          | Large query  |  4,048.2 ns |  1.00 |  42.41 KB |
| Builder                          | .NET 11.0          | Large query  |  6,841.2 ns |  1.69 |  43.45 KB |
| FluentBuilder                    | .NET 11.0          | Large query  |  7,337.5 ns |  1.81 |   44.3 KB |
| Builder (Reuse parameters)       | .NET 11.0          | Large query  |  5,332.0 ns |  1.32 |  19.74 KB |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Large query  |  5,697.1 ns |  1.41 |  19.59 KB |
|                                  |                    |              |             |       |           |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Large query  |  9,913.4 ns |  1.00 |  46.78 KB |
| Builder                          | .NET Framework 4.8 | Large query  | 22,874.7 ns |  2.31 |     61 KB |
| FluentBuilder                    | .NET Framework 4.8 | Large query  | 27,837.2 ns |  2.81 |  68.44 KB |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Large query  | 16,059.0 ns |  1.62 |  22.93 KB |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Large query  | 20,356.8 ns |  2.05 |  29.38 KB |

Refer to the [benchmark project](https://github.com/mishael-o/Dapper.SimpleSqlBuilder/tree/main/src/Benchmark/SimpleSqlBuilder.BenchMark) for more information.
