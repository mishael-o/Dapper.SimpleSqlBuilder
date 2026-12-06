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

| Method                           | Runtime            | Categories   | Mean        | Error    | StdDev   | Ratio | RatioSD | Gen0    | Gen1   | Allocated | Alloc Ratio |
|--------------------------------- |------------------- |------------- |------------:|---------:|---------:|------:|--------:|--------:|-------:|----------:|------------:|
| SqlBuilder (Dapper)              | .NET 11.0          | Simple query |    337.8 ns |  4.25 ns |  3.98 ns |  1.00 |    0.00 |  0.1583 | 0.0005 |   2.91 KB |        1.00 |
| Builder                          | .NET 11.0          | Simple query |    486.3 ns |  5.77 ns |  5.40 ns |  1.44 |    0.02 |  0.2289 | 0.0029 |   4.22 KB |        1.45 |
| FluentBuilder                    | .NET 11.0          | Simple query |    534.1 ns |  7.80 ns |  7.29 ns |  1.58 |    0.03 |  0.2337 | 0.0019 |    4.3 KB |        1.48 |
| Builder (Reuse parameters)       | .NET 11.0          | Simple query |    702.1 ns |  5.02 ns |  4.45 ns |  2.08 |    0.03 |  0.2422 | 0.0029 |   4.45 KB |        1.53 |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Simple query |    769.5 ns |  2.79 ns |  2.61 ns |  2.28 |    0.03 |  0.2460 | 0.0029 |   4.54 KB |        1.56 |
|                                  |                    |              |             |          |          |       |         |         |        |           |             |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Simple query |    866.0 ns |  2.41 ns |  2.25 ns |  1.00 |    0.00 |  0.5131 | 0.0038 |   3.16 KB |        1.00 |
| Builder                          | .NET Framework 4.8 | Simple query |  1,646.7 ns |  6.23 ns |  5.52 ns |  1.90 |    0.01 |  0.8640 | 0.0114 |   5.32 KB |        1.68 |
| FluentBuilder                    | .NET Framework 4.8 | Simple query |  1,888.1 ns |  6.08 ns |  5.39 ns |  2.18 |    0.01 |  0.8526 | 0.0114 |   5.25 KB |        1.66 |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Simple query |  2,144.0 ns |  6.17 ns |  5.47 ns |  2.48 |    0.01 |  0.8469 | 0.0153 |   5.23 KB |        1.65 |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Simple query |  2,393.6 ns |  8.24 ns |  7.31 ns |  2.76 |    0.01 |  0.8354 | 0.0114 |   5.16 KB |        1.63 |
|                                  |                    |              |             |          |          |       |         |         |        |           |             |
|                                  |                    |              |             |          |          |       |         |         |        |           |             |
| SqlBuilder (Dapper)              | .NET 11.0          | Large query  |  3,952.0 ns | 23.22 ns | 19.39 ns |  1.00 |    0.00 |  2.3041 | 0.1068 |  42.41 KB |        1.00 |
| Builder                          | .NET 11.0          | Large query  |  6,491.3 ns | 59.59 ns | 49.76 ns |  1.64 |    0.01 |  2.4185 | 0.2670 |  44.47 KB |        1.05 |
| FluentBuilder                    | .NET 11.0          | Large query  |  7,265.9 ns | 64.47 ns | 57.15 ns |  1.84 |    0.02 |  2.4109 | 0.2670 |   44.3 KB |        1.04 |
| Builder (Reuse parameters)       | .NET 11.0          | Large query  |  5,128.2 ns | 28.98 ns | 25.69 ns |  1.30 |    0.01 |  1.0681 | 0.0381 |  19.74 KB |        0.47 |
| FluentBuilder (Reuse parameters) | .NET 11.0          | Large query  |  5,710.1 ns | 47.36 ns | 44.30 ns |  1.44 |    0.01 |  1.0605 | 0.0381 |  19.59 KB |        0.46 |
|                                  |                    |              |             |          |          |       |         |         |        |           |             |
| SqlBuilder (Dapper)              | .NET Framework 4.8 | Large query  |  9,629.0 ns | 59.70 ns | 52.92 ns |  1.00 |    0.00 |  7.5989 | 0.7477 |  46.78 KB |        1.00 |
| Builder                          | .NET Framework 4.8 | Large query  | 23,135.7 ns | 50.68 ns | 44.92 ns |  2.40 |    0.01 | 10.0708 | 1.2817 |  61.98 KB |        1.32 |
| FluentBuilder                    | .NET Framework 4.8 | Large query  | 27,981.4 ns | 97.67 ns | 91.36 ns |  2.91 |    0.02 | 11.1084 | 1.3123 |  68.44 KB |        1.46 |
| Builder (Reuse parameters)       | .NET Framework 4.8 | Large query  | 16,056.8 ns | 31.45 ns | 27.88 ns |  1.67 |    0.01 |  3.7231 | 0.1831 |  22.93 KB |        0.49 |
| FluentBuilder (Reuse parameters) | .NET Framework 4.8 | Large query  | 20,387.2 ns | 72.88 ns | 68.18 ns |  2.12 |    0.01 |  4.7607 | 0.2136 |  29.38 KB |        0.63 |
