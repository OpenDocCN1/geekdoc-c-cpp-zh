Before .NET Core 3.0, only self-contained deployments included an executable. Framework-dependent deployments had to be run with the dotnet command line tool. In .NET Core 3.0, framework-dependent deployments can also include an executable for a specific target platform.

Additionally, in .NET Core 3.0, self-contained deployments support assembly trimming. This can be used to make the deployment package smaller by only including the assemblies from the .NET Core runtime which are used by the application.

However, dynamically accessed assemblies (through Reflection) can't be automatically detected which can cause the application to break because of a missing assembly. The project can be manually configured to include such assemblies, but this approach requires the deployment package to be thoroughly tested to make sure that no required assembly is missing.

Both deployment models now also support the creation of single-file executables which include all their dependencies (only third-party dependencies in framework-dependent deployments, also the .NET Core runtime in self-contained deployments). Of course, these executables are always platform specific.

In the field of performance, the following features focus on reducing the application startup-time:

+   • The Two-tier JIT (just-in-time) compiler has been available for a while, but with .NET Core 3.0, it is enabled by default, although it can still be disabled. To improve startup-time, two-tier JIT performs a faster lower quality compilation first and makes a slower second pass at full quality later when the application is already running.

+   • Ready-to-run images introduce AOT (ahead-of-time) compilation to .NET Core. Such deployment packages are larger because they include a native binary alongside the regular IL (intermediate language) assemblies which are still needed. Because there's no need for JIT compilation before startup, the application can start even faster. For now, there's no cross-targeting support for creating ready-to-run images, therefore they must be built on their target platform.

A closer look at .NET Core 3.0 makes it clear that .NET Core is maturing.

Since there's no further development planned for .NET framework, .NET Core is now