

net47. 针对目标框架的代码差异，定义了不同的条件编译符号（项目文件 CreateNuGet/SampleLib/SampleLib.csproj）：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFrameworks>netstandard2.0;net47</TargetFrameworks>
    <!-- Metadata information -->
  </PropertyGroup>
  <PropertyGroup Condition="'$(TargetFramework)' == 'netstandard2.0'">
    <DefineConstants>NETSTANDARD2_0;/Debug;DefineConstants</DefineConstants>
  </PropertyGroup>
  <PropertyGroup Condition="'$(TargetFramework)' == 'net47'">
    <DefineConstants>DOTNET47;/Debug;DefineConstants</DefineConstants>
  </PropertyGroup>
</Project>
```

> 注意 目标框架单名称列表显示于 https://docs.microsoft.com/nuget/schema/target-frameworks。

使用此代码，您可以轻松查看不同的功能，不同的字符串使用不同的值进行初始化，并且该值由 Show 方法返回（代码文件 CreateNuGet/SampleLib/Demo.cs）：

```
public class Demo
{
#if NETSTANDARD2_0
    private static string s_info = ".NET Standard 2.0";
#elif DOTNET47
    private static string s_info = ".NET 4.7";
#else
    private static string s_info = "Unknown";
#endif
    public static string Show() => s_info;
}
```

使用此设置，您可以针对多个目标框架生成应用程序，并为每个目标框架创建一个 DLL。创建 NuGet 包时，将创建一个包含所有库的包。

创建库应用程序时，您也可以针对多个目标框架生成应用程序。与之前的库一样，控制台应用程序配置了多个目标框架。控制台应用程序将针对 .NET Core 2.0 和 .NET Framework 4.7 进行生成（项目文件 CreateNuGet/DotnetCaller/DotnetCaller.csproj）：

```
<TargetFrameworks>netcoreapp2.0;net47</TargetFrameworks>
```

还可以仅为特定目标框架添加包。您可以使用 dotnet add package 命令并添加 --framework 选项来实现：

```
> dotnet add package SampleLib --framework net47 --source c:/MyPackages
```

这会在项目文件中显示基于目标框架的条件，如下所示：

```
<ItemGroup Condition="'$(TargetFramework)' == 'net47'">
  <PackageReference Include="SampleLib" Version="1.2.0" />
</ItemGroup>
```

使用示例应用程序时，需要相同的包，但需要从包中选择不同的程序集。这会根据项目自动完成，只需将包添加到项目中即可。控制台应用程序的完整项目文件如下所示（项目文件 CreateNuGet/DotnetCaller/DotnetCaller.csproj）：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0;net47</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="SampleLib" Version="1.2.0" />
  </ItemGroup>
</Project>
```

生成控制台应用程序会创建包含对不同库引用的多个二进制文件。

```
> dotnet run --framework net47
```

会产生以下输出

.NET 4.7

使用 .NET Core 变体

```
> dotnet run --framework netcoreapp2.0
```

会产生以下输出

.NET Standard 2.0

请注意，选择不同的 .NET Framework 版本（例如 .NET 4.6.1）也会产生 .NET Standard 2.0。这是因为使用 .NET Framework 4.7 生成的库与 .NET 4.6.1 不兼容（只有较新版本的 .NET Framework 兼容），但 .NET 4.6.1 与 .NET Standard 2.0 兼容，因此此库匹配。

## 使用 Visual Studio 创建 NuGet 包

Visual Studio 2017 允许您创建包。在解决方案资源管理器中，选择项目后，可以打开上下文菜单并选择打包来创建 NuGet 包。在包设置的项目属性中，您还可以选择在每次生成时创建 NuGet 包。如果您不打算在每次生成时分发包，这可能有点过度。但是，使用此设置时，您还应配置包元数据以及程序集和包版本（请参见图 19-9）。

您可以在 Visual Studio 中使用包：在解决方案资源管理器中选择依赖项，打开上下文菜单，然后选择管理 NuGet 包。这将打开 NuGet 包管理器（请参见图 19-10），您可以在其中选择包源（如果您通过单击设置图标配置了本地文件夹，则包括本地文件夹中的包）。您可以浏览可用包，查看项目中安装的包，并检查是否有包更新可用。

![](img/f39ef1cbdb002552be11a83e02969baf_627_0.png)

### 图 19-9

> 注意 如果您希望创建的 NuGet 包不仅用于内部使用，还要发布到 NuGet 服务器，仅将库添加到 NuGet 文件中是不够的。您可以添加自述文件、添加相关项目的库、定义依赖项并创建生成脚本。为此，您需要来自 www.nuget.org 的 NuGet 实用程序。访问 https://docs.microsoft.com/nuget 以获取有关如何执行此操作的更多信息。

![](img/f39ef1cbdb002552be11a83e02969baf_628_0.png)

### 图 19-10

## 摘要

本章解释了 DLL、程序集和 NuGet 包之间的区别。您了解了如何使用 NuGet 包创建和分发库。

.NET Standard 定义了由不同 .NET 平台实现的一组 API。您了解了如何从 .NET Core 和 .NET Framework 使用 .NET Standard 库，以及类型如何来自不同的库，例如 `macrolib` 和 `System.Runtime`。

下一章将深入介绍一个重要模式：依赖注入。在本章中，您将了解通过注入平台特定功能来与不同平台共享代码的另一种方式。

## 依赖注入

## 本章内容

- 定义依赖注入
- 使用 Microsoft.Extensions.DependencyInjection 进行依赖注入
- 使用服务生存期
- 使用选项和配置初始化服务
- 使用 DI 为 WPF、UWP 和 Xamarin 创建平台独立性
- 使用其他依赖注入容器

## 本章 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 www.wrox.com 的下载代码选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 DependencyInjection 目录中找到。本章代码分为以下主要示例：

- NoDI
- WithDI
- WithDIContainer
- Services.Lifetime
- DIWithOptions
- DIWithConfigurations
- PlatformIndependenceSample
- DIWithAutofac

## 什么是依赖注入？

更快的开发周期需要单元测试和更好的可更新性。对代码进行一些更改不应导致意外位置出现错误。创建更模块化的应用程序并减少依赖有助于实现这一点。

依赖注入 (DI) 允许从类外部注入依赖项，因此注入依赖项的类只需了解一个契约（通常是 C# 接口）。该类可以独立于其对象的创建。

依赖注入使单元测试更加容易。使用单元测试时，只需测试特定类，所需的依赖项可以由包含测试数据的特殊模拟类替换。

您还可以使用不同的实现来区分生产模式和开发模式。例如，在生产环境中，您可能需要访问 SAP 服务器，或者可能需要使用特定的活动目录进行身份验证，而该目录并非所有开发人员都可访问。在开发过程中，每次调试会话时，您都不希望等待成功身份验证，并且不需要 SAP 服务器来开发用户界面。在这里，您可以针对相同的契约拥有不同的实现，其中身份验证是模拟的，您可以使用测试数据而不是访问 SAP 服务器。

您还可以针对不同平台使用不同的实现。例如，您可以创建一个 .NET Standard 库，其中为 UWP、WPF 和 Xamarin 应用程序实现所有常见功能，并根据需要重定向到平台特定代码。

依赖注入还允许您使用自定义功能替换标准功能。ASP.NET Core 和 Entity Framework Core 在很大程度上基于依赖注入。这些技术使用数百个契约——例如，查找控制器、将 HTTP 请求映射到控制器、将接收到的数据转换为参数、将数据库表映射到实体类型等等。您可以通过使用不同的实现来轻松替换自定义功能。

DI 是敏捷软件开发和持续软件交付实践的核心模式。

依赖注入不需要依赖注入容器，但它有助于管理依赖项。一旦您拥有由依赖注入容器管理的不断增长的服务列表，就可以看到其优势。ASP.NET Core 和 Entity Framework Core 使用 Microsoft.Extensions.DependencyInjection 作为容器来管理所有依赖项，以管理数百个服务。

虽然依赖注入和依赖注入容器会增加非常小型应用程序的复杂性，但一旦您的应用程序变得更大且需要更多服务，依赖注入就会降低复杂性，并促进不紧密绑定的实现。

本章从一个不使用依赖注入的小型应用程序开始；在后续示例中，它将转变为使用依赖注入和依赖注入容器的应用程序。本章还涵盖服务的生存期管理和配置。在本章的最后几个部分中，您将了解如何使用依赖注入来涵盖使用 WPF、UWP 和 Xamarin 的平台特定服务。最后，本章讨论了将第三方容器与 Microsoft.Extensions.DependencyInjection 集成。

## 不使用依赖注入使用服务

让我们先从一个不使用依赖注入的示例开始；稍后我们将更改它以使用依赖注入。使用的服务实现定义在 GreetingService 类中。该类定义了返回字符串的 Greet 方法（代码文件 NoDI/GreetingService.cs）：

```
public class GreetingService
{
    public string Greet(string name) => $"Hello, {name}";
}
```

HomeController 类使用此服务。在 Hello 方法中，实例化 GreetingService 并调用 Greet 方法（代码文件 NoDI/HomeController.cs）：

```
public class HomeController
{
    public string Hello(string name)

