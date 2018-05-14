# Aliyun LogService SDK for .NET Core

## 简介

阿里云 LogService Rest API 的 .NET Core SDK。

基于 [Microsoft.AspNet.WebApi.Client](https://www.nuget.org/packages/Microsoft.AspNet.WebApi.Client) on [.NetStandard 2.0](https://github.com/dotnet/standard/blob/master/docs/versions/netstandard2.0.md) 构建。

不支持 **.NetStandard 2.0** 以下的平台！

### 平台支持

关于 .NetStandard 的实现支持请参考 https://docs.microsoft.com/en-us/dotnet/standard/net-standard ，当前支持：

- .NET Core 2.0
- .NET Framework (with .NET Core 1.x SDK) 4.6.2
- .NET Framework (with .NET Core 2.0 SDK) 4.6.1
- Mono 5.4
- Xamarin.iOS 10.14
- Xamarin.Mac 3.8
- Xamarin.Android 8.0
- Universal Windows Platform 10.0.16299

### 功能依赖

| 功能 | 依赖 |
| :-- | :-- |
| Http | [Microsoft.AspNet.WebApi.Client &bull; 5.2.4](https://www.nuget.org/packages/Microsoft.AspNet.WebApi.Client/5.2.4) |
| Json | [Json.Net &bull; 11.0.2](https://www.nuget.org/packages/Newtonsoft.Json/11.0.2) |
| Protobuf | [Google.Protobuf &bull; 3.5.1](https://www.nuget.org/packages/Google.Protobuf/3.5.1) |
| Zlib | [DotNetZip &bull; 1.10.1](https://www.nuget.org/packages/DotNetZip/1.10.1) |
| Lz4 | [lz4net &bull; 1.0.15.93](https://www.nuget.org/packages/lz4net/1.0.15.93) |

## 示例

- [[快速开始|QuickStart]]
- [[构建客户端|BuildClient]]
  - [STS 认证方式](BuildClient#构建使用-sts-的-ilogserviceclient)
- [[调用接口|Invocation]]
- [[处理响应结果|HandleResponse]]
- [[依赖注入|DependencyInjection]]

## 性能

```ini
BenchmarkDotNet=v0.10.14, OS=macOS High Sierra 10.13.4 (17E202) [Darwin 17.5.0]
Intel Core i7-4770HQ CPU 2.20GHz (Haswell), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=2.1.4
  [Host]     : .NET Core 2.0.5 (CoreCLR 4.6.0.0, CoreFX 4.6.26018.01), 64bit RyuJIT
  DefaultJob : .NET Core 2.0.5 (CoreCLR 4.6.0.0, CoreFX 4.6.26018.01), 64bit RyuJIT
```

|                       Method |        Mean |     Error |     StdDev | Scaled | ScaledSD |
|----------------------------- |------------:|----------:|-----------:|-------:|---------:|
|        PostLogStoreLogs_Base |    63.16 ms |  1.254 ms |   3.327 ms |   1.00 |     0.00 |
|  PostLogStoreLogs_10Parallel |   271.49 ms |  5.259 ms |   6.458 ms |   4.31 |     0.24 |
| PostLogStoreLogs_100Parallel | 2,467.60 ms | 49.280 ms | 108.170 ms |  39.18 |     2.62 |
