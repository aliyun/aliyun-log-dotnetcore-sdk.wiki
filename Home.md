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

详见 [[性能报告|Benchmark]]