# 性能报告

## CentOS 7.4 x64 (Aliyun ecs.t5-c1m1.large)

``` ini

BenchmarkDotNet=v0.10.14, OS=centos 7
Intel Xeon CPU E5-2682 v4 2.50GHz, 1 CPU, 2 logical cores and 1 physical core
.NET Core SDK=2.1.200
  [Host]     : .NET Core 2.0.7 (CoreCLR 4.6.0.0, CoreFX 4.6.26403.03), 64bit RyuJIT
  DefaultJob : .NET Core 2.0.7 (CoreCLR 4.6.0.0, CoreFX 4.6.26403.03), 64bit RyuJIT


```

|                      Method | SizeK |      Mean |     Error |    StdDev |    Median | Scaled | ScaledSD |
|---------------------------- |------ |----------:|----------:|----------:|----------:|-------:|---------:|
|       **PostLogStoreLogs_Base** |     **5** |  **6.892 ms** | **0.1698 ms** | **0.4705 ms** |  **6.836 ms** |   **1.00** |     **0.00** |
| PostLogStoreLogs_10Parallel |     5 |  1.576 ms | 0.0489 ms | 0.1404 ms |  1.528 ms |   0.23 |     0.03 |
|                             |       |           |           |           |           |        |          |
|       **PostLogStoreLogs_Base** |   **500** | **39.929 ms** | **1.6561 ms** | **4.6981 ms** | **38.467 ms** |   **1.00** |     **0.00** |
| PostLogStoreLogs_10Parallel |   500 | 28.028 ms | 0.7121 ms | 2.0661 ms | 27.898 ms |   0.71 |     0.09 |

### 资源情况

- CPU/内存/负载

  ![CPU/内存/负载](benchmarks/ecs.t5-c1m1.large/cpu-mem-load.png)

- 网络

  ![网络](benchmarks/ecs.t5-c1m1.large/network.png)

- 进程

  ![进程](benchmarks/ecs.t5-c1m1.large/dotnet-usage.png)

## MacOS (MacBook Pro Late 2015)

> 此报告在公网环境下生成

``` ini

BenchmarkDotNet=v0.10.14, OS=macOS High Sierra 10.13.4 (17E202) [Darwin 17.5.0]
Intel Core i7-4770HQ CPU 2.20GHz (Haswell), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=2.1.4
  [Host]     : .NET Core 2.0.5 (CoreCLR 4.6.0.0, CoreFX 4.6.26018.01), 64bit RyuJIT
  DefaultJob : .NET Core 2.0.5 (CoreCLR 4.6.0.0, CoreFX 4.6.26018.01), 64bit RyuJIT


```

|                      Method | SizeK |      Mean |     Error |    StdDev | Scaled | ScaledSD |
|---------------------------- |------ |----------:|----------:|----------:|-------:|---------:|
|       **PostLogStoreLogs_Base** |     **5** | **23.937 ms** | **0.4752 ms** | **1.2181 ms** |   **1.00** |     **0.00** |
| PostLogStoreLogs_10Parallel |     5 |  3.437 ms | 0.1167 ms | 0.3154 ms |   0.14 |     0.01 |
|                             |       |           |           |           |        |          |
|       **PostLogStoreLogs_Base** |   **500** | **59.937 ms** | **1.1762 ms** | **1.1552 ms** |   **1.00** |     **0.00** |
| PostLogStoreLogs_10Parallel |   500 | 27.245 ms | 0.5836 ms | 0.9751 ms |   0.45 |     0.02 |
