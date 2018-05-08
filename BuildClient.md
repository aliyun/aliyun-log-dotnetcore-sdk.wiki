# 构建客户端

## 构建最简单的 `ILogServiceClient`

构建 `ILogServiceClient` 最少需要 **服务入口**、**项目名**和**访问密钥**。

```csharp
public static ILogServiceClient BuildSimpleClient()
{
    return LogServiceClientBuilders.HttpBuilder
        // 服务入口<endpoint>及项目名<projectName>。
        .Endpoint("<endpoint>", "<projectName>")
        // 访问密钥信息。
        .Credential("<accessKeyId>", "<accessKey>")
        .Build();
}
```

## 构建使用 STS 的 `ILogServiceClient`

如果需要访问其它用户的资源，可以使用[STS 访问方式](https://help.aliyun.com/document_detail/47277.html)进行访问。
由于 STS 每隔一段时间需要重新刷新 **访问密钥** 和 **STS Token**，所以只能使用动态提供者的形式。

> 注意：此示例为简单起见，仅演示如何使用动态服务凭据，并不保证生产上的可靠性。
> 如需要在生产上使用请务必确保 `credential` 的 **线程安全性**、**首次访问可用性** 及 **定时器释放问题**。

```csharp
using System;
using System.Threading;
using Aliyun.Api.LogService;
using Aliyun.Api.LogService.Infrastructure.Authentication;

public static class LogServiceClientFactory
{
    private static Credential credential;

    public static ILogServiceClient BuildClientUsingStsToken()
    {
        var client = LogServiceClientBuilders.HttpBuilder
            // 服务入口<endpoint>及项目名<projectName>
            .Endpoint("<endpoint>", "<projectName>")
            // 动态服务凭据
            // 请注意此处提供的是委托，而非变量，此委托会在**每次执行**时被调用，请务必注意性能问题！
            .Credential(() => credential)
            .Build();

        // 创建定时任务刷新服务凭据。
        var timer = new Timer
        (
            _ => credential = AssumeRoleOrThrow(), // 从 STS 服务获取凭据并更新当前凭据（注：此调用假定有返回值时总是成功，在失败时抛出异常）。
            null,
            0,                                     // 立即启动。
            3600 * 1000                            // 每10分钟执行。
        );

        return client;
    }
}
```

## 构建完整的 `ILogServiceClient`

当前版本构建 `ILogServiceClient` 支持如下设置，更多信息请参阅 [HttpLogServiceClientBuilder](../blob/master/Aliyun.Api.LogService/Infrastructure/Protocol/Http/HttpLogServiceClientBuilder.cs) 的文档。

```csharp
public static ILogServiceClient BuildFullClient()
{
    return LogServiceClientBuilders.HttpBuilder
        // 服务入口<endpoint>及项目名<projectName>。
        .Endpoint("<endpoint>", "<projectName>")
        // 访问密钥信息。
        .Credential("<accessKeyId>", "<accessKey>")
        // 设置每次请求超时时间。
        .RequestTimeout(1000)
        // 设置是否使用代理，为false时将会绕过系统代理。
        .UseProxy(true)
        // 设置代理信息，（可选）支持需要身份验证的代理设置。
        .Proxy("<proxyHost>", proxyUserName: "<username>", proxyPassword: "<password>")
        .Build();
}
```

## 构建自定义的 `ILogServiceClient`

在单元测试的场景下，可能需要使用 mock 的 `HttpClient`。
此时可直接创建 `HttpLogServiceClient` 的实例，并注入 **`HttpClient` 实例** 及 **访问密钥信息提供者**。

```csharp
public static ILogServiceClient BuildCustomClient()
{
    return new HttpLogServiceClient
    (
        // 支持自定义 `HttpClient` 实例。
        new HttpClient(),
        // 访问密钥信息提供者。
        () => new Credential("<accessKeyId>", "<accessKey>")
    );
}
```

## 更多

更多内容，请参考：[Aliyun.Api.LogService.Examples/BuildClient](../tree/master/Aliyun.Api.LogService.Examples/BuildClient)
