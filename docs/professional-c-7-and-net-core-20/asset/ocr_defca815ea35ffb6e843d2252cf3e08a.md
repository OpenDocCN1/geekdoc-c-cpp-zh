not different from the code you've seen before. You just need to be aware that the container is not responsible for invoking the Dispose method in this case. With objects creating and passing to the container, it's your responsibility to dispose these objects (if the objects need disposing at all). You also can use a factory method that is used to create the instance instead of letting the service be created from the container. In case the service needs a custom initialization or defines constructors that aren't supported by the DI container, this is a useful option. You can pass a delegate with an IServiceProvider parameter and return the service instance to the AddSingleton, AddScoped, and AddTransient methods. With the sample code, the local function named CreateServiceFactory returns a ServiceB object. In case the constructor of the service implementation needs other services, these can be retrieved using the passed IServiceProvider instance (code file ServicesUsingOptions/Program.cs):

```
private static void CustomFactories()
{
    Console.WriteLine(nameof(CustomFactories));

    IServiceB CreateServiceBFactory(IServiceProvider provider) =>
        new ServiceB(provider.GetService<INumberService>());

    ServiceProvider RegisterServices()
    {
        var numberService = new NumberService();

        var services = new ServiceCollection();
        services.AddSingleton<INumberService>(numberService); // add existing

        services.AddTransient<IServiceB, CreateServiceBFactory>(); // use a factory
        services.AddSingleton<IServiceA, ServiceA>();
        return services.BuildServiceProvider();
    }

    using (ServiceProvider container = RegisterServices())
    {
        IServiceA a1 = container.GetService<IServiceA>();
        IServiceA a2 = container.GetService<IServiceA>();
        IServiceB b1 = container.GetService<IServiceB>();
        IServiceB b2 = container.GetService<IServiceB>();
    }

    Console.WriteLine();
}
```

# INITIALIZATION OF SERVICES USING OPTIONS

You've already seen that a service can be injected in another service. This can also be used to initialize a service with options. You cannot define non-service contracts with the constructor of a service for initialization because the container does not know how to initialize this. Services are needed. However, to pass options for a service, you can also use a service that is already available with .NET Core.

The sample DIWithOptions makes use of these NuGet packages and namespaces:

+   Packages
+   Microsoft.Extensions.DependencyInjection
+   Microsoft.Extensions.Options

+   Namespaces
+   System
+   Microsoft.Extensions.DependencyInjection
+   Microsoft.Extensions.Options