

> 注意 在 .NET Core 1.1 中，BuildServiceProvider 返回的是接口 IServiceProvider，而不是具体类 ServiceProvider。在 .NET Core 1.1 中，ServiceProvider 被声明为 internal，因此只能通过其公共接口 IServiceProvider 在外部使用。随着 .NET Core 2.0 的实现发生了变化，ServiceProvider 类变为公共，且 BuildServiceProvider 方法的声明被更改为返回 ServiceProvider。这样可以直接访问 ServiceProvider 的 Dispose 方法，而无需将返回的对象强制转换为 IDisposable 来调用 Dispose。

> 注意 如果将相同的接口契约多次添加到服务集合中，则从容器获取接口时，最后添加的那个生效。这使得在需要其他功能（例如由 ASP.NET Core 或 Entity Framework Core 实现的服务）时，可以轻松用不同的实现替换契约。另一方面，使用 ServiceCollection 类还可以移除服务，并检索特定契约的所有服务列表。

接下来，让我们修改 Main 方法，以调用 RegisterServices 方法在 DI 容器内进行注册，然后调用 ServiceProvider 的 GetRequiredService 方法来获取 HomeController 实例的引用（代码文件 WithDICcontainer/Program.cs）：

```csharp
static void Main()
{
    using (ServiceProvider container = RegisterServices())
    {
        var controller = container.GetRequiredService<HomeController>();
        string result = controller.hello("Katharina");
        Console.WriteLine(result);
    }
}
```

> 注意 在 ServiceProvider 类中，GetService 和 GetRequiredService 存在不同的重载。ServiceProvider 类中直接实现的方法是带有 Type 参数的 GetService。泛型方法 GetService<T> 是一个扩展方法，它获取泛型类型参数并将其传递给 GetService 方法。如果服务在容器中不可用，GetService 返回 null。扩展方法 GetRequiredService 会检查 null 结果，如果找不到服务，则抛出 InvalidOperationException。如果服务提供程序实现了 ISupportsRequiredService 接口，则扩展方法 GetRequiredService 会调用提供程序的 GetRequiredService。.NET Core 2.0 的容器不实现此接口，但某些第三方容器会实现。

启动应用程序时，在 GetRequiredService 方法的请求下，DI 容器会创建 HomeController 类的实例。HomeController 构造函数需要一个实现 IGreetingService 的对象。该接口也已在容器中注册；对于 IGreetingService，需要返回一个 GreetingService 对象。GreetingService 类具有默认构造函数，因此容器可以创建一个实例，并将该实例传递给 HomeController 的构造函数。此实例与 controller 变量一起使用，并像以前一样用于调用 Hello 方法。

如果不是每个依赖项都已在 DI 容器中注册，会发生什么情况？要查看此操作，可以从 DI 容器中移除 IGreetingService 的配置。在这种情况下，容器会抛出 InvalidOperationException。将显示以下错误消息：Unable to resolve service for type 'WithDiContainer.IGreetingService' while attempting to activate 'WithDiContainer.HomeController'。

## 服务的生存期

服务的生存期定义了服务实例存在的时间长短。它是否存在于整个应用程序的生命周期内？每个请求是否都会创建一个新实例？还有介于两者之间的情况，如你将在此处看到。

将服务注册为单例始终返回相同的实例，而将服务注册为瞬态则在每次注入服务时返回一个新对象。还有更多可用选项和需要考虑的问题。让我们从另一个示例开始，展示生存期的特性和问题。该示例还对服务实现了 IDisposable 接口，因此你可以看到如何处理此问题。

示例 ServicesLifetime 使用以下 NuGet 包和命名空间：

- **包**：Microsoft.Extensions.DependencyInjection
- **命名空间**：System, Microsoft.Extensions.DependencyInjection

为了轻松区分不同的实例，每个实例化的服务都会被赋予一个不同的编号。该编号由一个共享服务创建。这个共享服务定义了一个简单的接口 INumberService 来返回一个数字（代码文件 ServicesLifetime/INumberService.cs）：

```csharp
public interface INumberService
{
    int GetNumber();
}
```

INumberService 的实现始终在 GetNumber 方法中返回一个新数字。此服务将注册为单例，以便在其他服务之间共享该数字（代码文件 ServicesLifetime/NumberService.cs）：

```csharp
public class NumberService : INumberService
{
    private int _number = 0;
    public int GetNumber() => Interlocked.Increment(ref _number);
}
```

将要查看的其他服务由接口契约 IServiceA、IServiceB 和 IServiceC 及其对应的方法 A、B 和 C 定义。以下代码片段显示了 IServiceA 的契约（代码文件 ServicesLifetime/IServiceA.cs）：

```csharp
public interface IServiceA
{
    void A();
}
```

在 ServiceA 的实现中，构造函数需要注入 INumberService。使用此服务，会检索数字并将其分配给私有字段 _n。通过构造函数、方法 A 以及实现 IDisposable 接口的 Dispose 方法的实现，会写入控制台输出，以便你可以查看生存期信息（代码文件 ServicesLifetime/ServiceA.cs）：

```csharp
public class ServiceA : IServiceA, IDisposable
{
    private int _n;
    private INumberService numberService;

    public ServiceA(INumberService numberService)
    {
        _n = numberService.GetNumber();
        Console.WriteLine($"{nameof(ServiceA)} ctor, {_n}");
    }

    public void A() => Console.WriteLine($"{nameof(A)}, {_n}");

    public void Dispose() =>
        Console.WriteLine($"{nameof(ServiceA)} dispose, {_n}");
}
```

> 注意 IDisposable 接口在第 17 章“托管和非托管内存”中有详细说明。

除了服务之外，还实现了控制器 ControllerX。ControllerX 需要构造函数注入三个服务：IServiceA、IServiceB 和 INumberService。通过方法 M，会调用两个注入的服务。此外，构造函数和 Dispose 信息也会写入控制台（代码文件 ServicesLifetime/ControllerX.cs）：

```csharp
public class ControllerX : IDisposable
{
    private readonly IServiceA _serviceA;
    private readonly IServiceB _serviceB;
    private readonly int _n;
    private int _count;

    public ControllerX(IServiceA serviceA, IServiceB serviceB,
        INumberService numberService)
    {
        _n = numberService.GetNumber();

        Console.WriteLine($"{nameof(ControllerX)} ctor, {_n}");
        _serviceA = serviceA;
        _serviceB = serviceB;
    }

    public void M()
    {
        Console.WriteLine($"invoked {nameof(M)} for the {++_count} time");
        _serviceA.A();
        _serviceB.B();
    }

    public void Dispose() => Console.WriteLine(
        $"{nameof(ControllerX)} dispose, {_n}");
}
```

## 使用单例和瞬态服务

让我们开始注册单例和瞬态服务。RegisterServices 作为 SingletonAndTransient 方法内的局部函数实现。在此处，注册了服务 ServiceA、ServiceB 和 NumberService 以及控制器类 ControllerX。NumberService 需要注册为单例以拥有共享状态。ServiceC 也注册为单例。ServiceB 和 ControllerX 注册为瞬态（代码文件 ServicesLifetime/Program.cs）：

```csharp
private static void SingletonAndTransient()
{
    Console.WriteLine(nameof(SingletonAndTransient));

    ServiceProvider RegisterServices()
    {
        IServiceCollection services = new ServiceCollection();
        services.AddSingleton<IServiceA, ServiceA>();
        services.AddTransient<IServiceB, ServiceB>();
        services.AddTransient<ControllerX>();
        services.AddSingleton<INumberService, NumberService>();
        return services.BuildServiceProvider();
    }
    //...
}
```

AddSingleton 和 AddTransient 是扩展方法，可更轻松地使用 Microsoft.Extensions.DependencyInjection 框架注册服务。除了使用这些有用的方法，还可以使用 Add 方法注册服务（该方法由便捷方法本身调用）。Add 方法需要一个 ServiceDescriptor，其中包含服务类型、实现类型和服务类型。服务类型是使用 ServiceLifetime 枚举类型指定的。ServiceLifetime 定义了 Singleton、Transient 和 Scoped 值：

```csharp
services.Add(new ServiceDescriptor(typeof(IControllerX),
    typeof(ControllerX), ServiceLifetime.Transient));
```

> 注意 ServiceCollection 类的 Add 方法为接口 IServiceCollection 显式实现。因此，只有在使用接口 IServiceCollection 时才能看到该方法，而当拥有 ServiceCollection 类型的变量时则看不到。显式接口实现在第 4 章“使用 C# 进行面向对象编程”中有介绍。

调用局部方法 RegisterServices 以获取 ServiceProvider，两次获取 ControllerX，并在 ServiceProvider 被释放之前调用方法 M（代码文件 ServicesLifetime/Program.cs）：

```csharp
private static void SingletonAndTransient()
{
    //...
    using (ServiceProvider container = RegisterServices())
    {
        ControllerX x = container.GetRequiredService<ControllerX>();
        x.M();
        x.M();
    }
}
```

