

因为应用程序已预编译为在特定类型的机器上运行，它不再依赖 .NET 组件。但也有一些 .NET 组件实际上会阻止代码被编译为完全原生的应用程序。如果需要对 .NET 应用程序进行修剪以使其与 NativeAOT 配合工作。

幸运的是，.NET 7 项目模板中添加了一个功能，使修剪库的过程变得简单。我们只需要在项目文件标记中添加以下条目：

```
<IsTrimmable>true</IsTrimmable>
```

.csproj 文件的完整内容可能如下所示：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net7.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <LangVersion>preview</LangVersion>
    <Nullable>enable</Nullable>
    <IsTrimmable>true</IsTrimmable>
  </PropertyGroup>
</Project>
```

## 中央包管理器

中央包管理器是添加到 NuGet 包管理系统的一个新功能。此功能允许我们轻松管理复杂解决方案中多个项目的常见依赖项。

要启用此功能，需要在解决方案内创建一个 Directory.Packages.props 文件。该文件将包含带有 Project 根元素的 XML。然后需要在该元素内添加以下标记以启用中央包管理器：

```
<PropertyGroup>
  <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
</PropertyGroup>
```

然后，可以添加 ItemGroup 元素，其中包含项目中要使用的每个单独包的引用。这将由 PackageVersion 元素表示，将以以下格式添加：

```
<PackageVersion Include="{ NuGet package name }" Version="{ NuGet package version }" />
```

这将是整个解决方案中特定包所需的唯一引用。要在项目中应用它，只需将以下元素添加到 .csproj 文件中的任意 ItemGroup 元素中：

```
<PackageReference Include="{ NuGet package name }" />
```

这结束了对 SDK 和生成工具改进的概述。现在，我们将转到引入到核心 .NET 库的改进。

## System 和 Microsoft 库更新

我们将现在查看添加到 .NET 使用的核心库中的一些改进，这些改进主要来自 System 和 Microsoft 命名空间。为了展示这些新功能，我们将创建一个控制台应用程序项目。我们将把项目命名为 CoreLibraryImprovements。可以通过所选 IDE 的 GUI 创建它，也可以在计算机上的任何文件夹内执行以下命令：

```
dotnet new console -o CoreLibraryImprovements
```

这将创建一个包含项目结构的 CoreLibraryImprovements 文件夹。此后，我们将开始向项目添加类以展示新的核心库功能。我们将首先查看 System 库中时间相关数据类型的改进。

## 微秒和纳秒支持

在 .NET 7 之前，毫秒是 .NET 支持的最小时间单位。但现在，您可以使用微秒和纳秒。这两个时间单位已添加到 DateTime、DateTimeOffset、TimeOnly 和 TimeSpan 对象中。

要演示如何应用这些单位，请执行以下步骤：

- 1. 我们将 TimeDataTypeImprovements.cs 文件添加到 CoreLibraryImprovements 项目文件夹。此文件的初始内容如下：namespace CorelibraryImprovements;

```
public class TimeDataTypeImprovements
{
    public static void DemoNewTimeFeatures()
    {
```

```
}
}
```

- 2. 在 **DemoNewTimeFeatures** 方法内，我们将为每个添加了微秒和纳秒的数据类型放置一些代码。首先，我们将以下代码插入到方法中以演示新的 **DateTime** API：

```
var dateTime = new DateTime(2022, 3, 2, 15, 00, 30, 30);
```

```
Console.WriteLine($"""
DateTime object is {dateTime} with {dateTime.Microsecond} microseconds and {dateTime.Nanosecond} nanoseconds.
""");
```

- 3. 在此代码中，我们在创建 **DateTime** 对象的新实例时设置微秒和纳秒值。

- 4. 然后，我们在控制台中打印这些值。

- 5. 通过将以下代码插入到方法中，对 **DateTimeOffset** 对象应用类似操作：

```
var dateTimeOffset = new DateTimeOffset(2022,
3, 2, 15, 00, 30, 30,
TimeSpan.FromMicroseconds(60 * 1000 * 1000));
```

```
Console.WriteLine($"""
DateTimeOffset object is {dateTimeOffset} with
{dateTimeOffset.Microsecond} microseconds and {dateTimeOffset.Nanosecond} nanoseconds.
""");
```

- 6. 接下来，我们将插入以下代码，演示 **TimeOnly** 对象类型上的新 API：

```
var timeOnly = new TimeOnly(15, 00, 30, 30);
```

```
Console.WriteLine($"""
TimeOnly object is {timeOnly} with {timeOnly.Microsecond} microseconds and {timeOnly.Nanosecond} nanoseconds.
""");
```

- 7. 如您可能已注意到，TimeOnly 对象与 DateTime 非常相似，但它不包含日期部分。

- 8. 最后，我们将添加以下代码以演示 TimeOffset 数据类型的新 API：

```
var timeSpan = new TimeSpan(19, 3, 40, 20, 30, 30);
Console.WriteLine($"""
TimeSpan object is {timeSpan} with {timeSpan.Microseconds} microseconds and {timeSpan.Nanoseconds} nanoseconds.
Ticks per microsecond: {TimeSpan.TicksPerMicrosecond}.
Nanoseconds per tick: {TimeSpan.NanosecondsPerTick}.
""");
```

如您可能已注意到，此数据类型有一些额外的常量静态字段，即 TicksPerMicrosecond 和 NanosecondsPerTick。

- 9. 现在，要查看代码的实际运行效果，可以将项目文件夹中 Program.cs 文件的内容替换为以下内容：

```
using CorelibraryImprovements;
```

```
Console.WriteLine("Demonstrating time-related data type improvements.");
TimeDataTypeImprovements.DemoNewTimeFeatures();
```

如果现在运行应用程序，其输出预计将与图 3.1 中显示的类似：

![](img/265a42bff2d6586a2228a1507e329219_79_0.png)

图 3.1: 新时间相关 API 的演示

这结束了对新时间相关 .NET 功能的概述。接下来，我们将检查与 JSON 处理相关的新功能。

## 新 JSON 功能

添加到 .NET 7 的 JSON 改进包括以下内容：

- 已向 System.Text.Json 库的 JsonWriterOptions 类添加 MaxDepth 属性。
- 默认的 JsonSerializerOptions 正在对外部开放访问，以便开发者可以查看选项内容。
- 针对 JSON 的 HTTP PATCH 调用实现
- 已添加 JSON 对象多态性功能。

为了演示这些 JSON 功能，我们将 NewJsonFeatures.cs 文件添加到项目文件夹，并最初用以下内容填充它：

```
using System.Net.Http.Json;
using System.Text.Json;
using System.Text.Json.Serialization;

namespace CoreLibraryImprovements;

public static class NewJsonFeatures
{
}
```

接下来，我们将向此类添加一个方法，演示如何使用 JsonWriterOptions 类的 MaxDepth。

### JsonWriterOptions 类的 MaxDepth 属性

MaxDepth 属性强制执行 JSON 输出中内部对象的最大深度。如果超过此数字且对象结构更深，将抛出异常。我们将添加的用于演示此功能的方法如下所示：

```
public static void DemoJsonWriterOptions()
{
    var options = new JsonWriterOptions
    {
        Indented = true,
        MaxDepth = 5
    };

    using var fileStream = File.Create("output.json");
    using var writer = new Utf8JsonWriter(fileStream, options: options);
    using JsonDocument document = JsonDocument.Parse("""
        "level1": {
            "level2": {
                "level3": {
                    "key": "value"
                }
            }
        }
    """);

    var root = document.RootElement;

    if (root.ValueKind == JsonValueKind.Object)
    {
        writer.WriteStartObject();
    }
    else
    {
        return;
    }

    foreach (JsonProperty property in root.EnumerateObject())
    {
        property.WriteTo(writer);
    }

    writer.WriteEndObject();
    writer.Flush();
}
```

