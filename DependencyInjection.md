# 依赖注入

`ILogServiceClient` 作为依赖注入的组件是非常之简单的，完全支持在当前系统中集成。

并且，**`ILogServiceClient` 所有成员是线程安全的，可以使用Singleton模式减少创建对象的开销**。

## Ninject

```csharp
using Aliyun.Api.LogService;
using Ninject.Modules;

namespace Examples
{
    public class LogServiceModule : NinjectModule
    {
        public override void Load()
        {
            this.Bind<ILogServiceClient>()
                .ToMethod(ctx => LogServiceClientBuilders.HttpBuilder
                    // 服务入口<endpoint>及项目名<projectName>
                    .Endpoint("<endpoint>", "<projectName>")
                    // 访问密钥信息
                    .Credential("<accessKeyId>", "<accessKey>")
                    .Build())
                // `ILogServiceClient`所有成员是线程安全的，建议使用Singleton模式。
                .InSingletonScope();
        }
    }
}
```

## Autofac

```csharp
using Aliyun.Api.LogService;
using Autofac;

namespace Examples.DependencyInjection
{
    public static class AutofacExample
    {
        public static void Register(ContainerBuilder containerBuilder)
        {
            containerBuilder
                .Register(context => LogServiceClientBuilders.HttpBuilder
                    // 服务入口<endpoint>及项目名<projectName>
                    .Endpoint("<endpoint>", "<projectName>")
                    // 访问密钥信息
                    .Credential("<accessKeyId>", "<accessKey>")
                    .Build())
                // `ILogServiceClient`所有成员是线程安全的，建议使用Singleton模式。
                .SingleInstance();
        }
    }
}
```
