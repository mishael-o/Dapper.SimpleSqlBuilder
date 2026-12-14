# Benchmark

The benchmark project is mainly to help with development and code optimisations.

The benchmark below shows the performance of the `Builder` and `Fluent Builder` compared to Dapper's [SqlBuilder](https://github.com/DapperLib/Dapper/tree/main/Dapper.SqlBuilder) for building queries only (**this does not benchmark SQL execution**).
The benchmark was done with the [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) library. The results may vary depending on the system configuration, OS, and other factors, so they are indicative rather than absolute.

To run the benchmark you will need to ensure you have the **corresponding SDKs for the frameworks** installed, then you can execute the commands below in the benchmark project directory.

Run each framework separately, so that `Ratio` and `Alloc Ratio` compare against Dapper's `SqlBuilder` on the same runtime.

```cli
dotnet run -c release -f net11.0 -- --filter '*'
dotnet run -c release -f net48 -- --filter '*'
```

## Result

Each runtime was benchmarked separately, so `Ratio` and `Alloc Ratio` compare against Dapper's `SqlBuilder` on the **same runtime**.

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
  Error       : Half of 99.9% confidence interval
  StdDev      : Standard deviation of all measurements
  Ratio       : Mean of the ratio distribution ([Current]/[Baseline])
  RatioSD     : Standard deviation of the ratio distribution ([Current]/[Baseline])
  Gen0        : GC Generation 0 collects per 1000 operations
  Gen1        : GC Generation 1 collects per 1000 operations
  Allocated   : Allocated memory per single operation (managed only, inclusive, 1KB = 1024B)
  Alloc Ratio : Allocated memory ratio distribution ([Current]/[Baseline])
  1 ns        : 1 Nanosecond (0.000000001 sec)

```

| Method                           | Runtime            | Categories   | Mean        | Error     | StdDev    | Ratio | RatioSD | Gen0    | Gen1   | Allocated | Alloc Ratio |
|--------------------------------- |------------------- |------------- |------------:|----------:|----------:|------:|--------:|--------:|-------:|----------:|------------:|
| SqlBuilder (Dapper)              | .NET 11.0          | Simple query |    341.2 ns |   1.66 ns |   1.55 ns |  1.00 |    0.00 |  0.1583 | 0.0005 |   2.91 KB |        1.00 |
| Builder                          | .NET 11.0          | Simple query |    415.9 ns |   1.91 ns |   1.69 ns |  1.22 |    0.01 |  0.2131 | 0.0024 |   3.92 KB |        1.35 |
| FluentBuilder                    | .NET 11.0          | Simple query |    538.7 ns |  10.51 ns |  12.91 ns |  1.58 |    0.04 |  0.2337 | 0.0019 |    4.3 KB |        1.48 |
| Builder (Reuse parameters)       | .NET 11.0          | Simple query |    714.7 ns |   3.71 ns |   3.29 ns |  2.09 |    0.01 |  0.2422 | 0.0029 |   4.45 KB |        1.53 |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Simple query |    774.4 ns |   3.45 ns |   3.23 ns |  2.27 |    0.01 |  0.2460 | 0.0029 |   4.54 KB |        1.56 |
|                                  |                    |              |             |           |           |       |         |         |        |           |             |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Simple query |    871.0 ns |   2.44 ns |   2.16 ns |  1.00 |    0.00 |  0.5131 | 0.0038 |   3.16 KB |        1.00 |
| Builder                          | .NET Framework 4.8 | Simple query |  1,553.6 ns |   5.67 ns |   5.30 ns |  1.78 |    0.01 |  0.8183 | 0.0095 |   5.04 KB |        1.60 |
| FluentBuilder                    | .NET Framework 4.8 | Simple query |  1,901.6 ns |   4.98 ns |   4.66 ns |  2.18 |    0.01 |  0.8526 | 0.0114 |   5.25 KB |        1.66 |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Simple query |  2,167.6 ns |   7.07 ns |   5.90 ns |  2.49 |    0.01 |  0.8469 | 0.0153 |   5.23 KB |        1.65 |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Simple query |  2,404.9 ns |   4.62 ns |   4.09 ns |  2.76 |    0.01 |  0.8354 | 0.0114 |   5.16 KB |        1.63 |
|                                  |                    |              |             |           |           |       |         |         |        |           |             |
|                                  |                    |              |             |           |           |       |         |         |        |           |             |
| SqlBuilder (Dapper)              | .NET 11.0          | Large query  |  4,048.2 ns |  19.00 ns |  15.86 ns |  1.00 |    0.00 |  2.3041 | 0.0992 |  42.41 KB |        1.00 |
| Builder                          | .NET 11.0          | Large query  |  6,841.2 ns | 132.40 ns | 130.04 ns |  1.69 |    0.03 |  2.3575 | 0.2594 |  43.45 KB |        1.02 |
| FluentBuilder                    | .NET 11.0          | Large query  |  7,337.5 ns |  47.03 ns |  44.00 ns |  1.81 |    0.01 |  2.4109 | 0.2594 |   44.3 KB |        1.04 |
| Builder (Reuse parameters)       | .NET 11.0          | Large query  |  5,332.0 ns |  28.84 ns |  24.08 ns |  1.32 |    0.01 |  1.0681 | 0.0381 |  19.74 KB |        0.47 |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Large query  |  5,697.1 ns |  31.49 ns |  26.30 ns |  1.41 |    0.01 |  1.0605 | 0.0381 |  19.59 KB |        0.46 |
|                                  |                    |              |             |           |           |       |         |         |        |           |             |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Large query  |  9,913.4 ns |  74.93 ns |  66.42 ns |  1.00 |    0.00 |  7.5989 | 0.7477 |  46.78 KB |        1.00 |
| Builder                          | .NET Framework 4.8 | Large query  | 22,874.7 ns |  90.67 ns |  84.82 ns |  2.31 |    0.02 |  9.9182 | 1.1292 |     61 KB |        1.30 |
| FluentBuilder                    | .NET Framework 4.8 | Large query  | 27,837.2 ns |  97.51 ns |  86.44 ns |  2.81 |    0.02 | 11.1084 | 1.2817 |  68.44 KB |        1.46 |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Large query  | 16,059.0 ns |  32.94 ns |  29.20 ns |  1.62 |    0.01 |  3.7231 | 0.1831 |  22.93 KB |        0.49 |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Large query  | 20,356.8 ns |  72.53 ns |  67.84 ns |  2.05 |    0.01 |  4.7607 | 0.2136 |  29.38 KB |        0.63 |
