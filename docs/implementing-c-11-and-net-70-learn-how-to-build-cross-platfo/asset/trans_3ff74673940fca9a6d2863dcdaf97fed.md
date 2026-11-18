

## Blazor WebAssembly 概述

这完成了适用于 Blazor WebAssembly 和 Blazor Server 的功能基本概述。现在，我们将查看设置 Blazor WebAssembly 项目的过程。

我们可以通过 IDE 中的相应模板或运行以下命令来创建新的 Blazor WebAssembly 项目，该命令将创建名为 BlazorWasmDemo 的项目：

```
dotnet new blazorwasm -o BlazorWasmDemo
```

WASM 是 WebAssembly 的常用缩写。因此，我们在前面的命令中使用了它。

项目创建完成后，让我们来看看它的结构。我们首先要看的是最顶层的布局，它由 `wwwroot` 文件夹中的 `index.html` 文件提供。这个纯 HTML 文件为 Blazor WebAssembly 应用程序提供结构；它被所有 Blazor 组件用作外壳。HTML 标头在此定义，同时还包括任何占位符元素、附加脚本和样式引用。

值得注意的脚本引用是对 `_framework/blazor.webassembly.js` 文件的引用。该文件提供了呈现客户端 Razor 组件以及在它们与纯 JavaScript 之间提供互操作功能所需的所有 JavaScript。因此，如果您需要添加任何旨在与 Blazor 一起工作的 JavaScript，则需要在此脚本文件引用之后添加此代码（或对 JS 文件的引用）。

接下来，我们在项目文件夹根目录下有 `_Imports.razor` 文件。此文件用于列出我们希望可导入到 Razor 组件的任何命名空间。

然后，有 `App.razor` 文件，它充当 Blazor 应用程序本身的根元素。此文件决定使用哪个布局文件，以及当浏览器中指定的路径与任何 Razor 组件不匹配时显示什么。此外，这是您不会为其他错误响应（例如用户未授权）添加自定义逻辑的文件。此文件在 `Program.cs` 文件中注册，并在以下行插入到适当的 HTML 元素中：

```
builder.RootComponents.Add<App>("#app");
```

默认情况下，这将是 id 属性设置为 app 的元素，位于 index.html 文件中。

默认情况下，`App.razor` 文件将 `MainLayout` 作为布局组件。此布局位于 `Shared` 文件夹中的 `MainLayout.razor` 文件中。除非使用 @layout 指令覆盖，否则这将是 Razor 组件将使用的默认布局。布局包含一些顶级 HTML 和 Razor 元素。我们导航到的 Razor 组件的内容将替换布局中的 @Body 指令。

然后，我们有单独的 Razor 组件。它们位于 Pages 文件夹中，并带有 Razor 扩展名。除此之外，进入 Blazor WebAssembly 应用编译部分的入口点是 Program.cs，就像大多数 .NET 应用程序类型一样。

这完成了基本 Blazor WebAssembly 项目结构的概述。到目前为止，我们已介绍标记和代码放在同一文件中的场景。但是，当您有复杂的标记和复杂的代码时，这种安排不一定能确保最佳可读性。因此，Blazor 允许您将标记和代码拆分为单独的文件。这称为代码隐藏方法。我们将在下一节中查看此方法。

## 使用代码隐藏方法

如果您想将 C# 代码从 Razor 文件移动到单独的文件中，则需要创建与 Razor 文件同名但带有额外 CS 扩展名的文件。为了演示这一点，我们将 FetchData.razor 文件的内容拆分为两个单独的文件。为此，我们将在原始 FetchData.razor 文件旁边创建 FetchData.razor.cs 文件，并用以下内容填充它：

```
using Microsoft.AspNetCore.Components;
using System.Net.Http.Json;

namespace BlazorWasmDemo.Pages;

public class FetchDataBase : ComponentBase
{
    [Inject] HttpClient Http { get; set; }

    protected WeatherForecast[]? forecasts;

    protected override async Task OnInitializedAsync()
    {
        forecasts =
        await Http.GetFromJsonAsync<WeatherForecast[]>
        ("sample-data/weather.json");
    }
}

public class WeatherForecast
{
    public DateOnly Date { get; set; }

    public int TemperatureC { get; set; }

    public string? Summary { get; set; }

    public int TemperatureF => 32 + (int)(TemperatureC / 0.5556);
}
```

我们从 ComponentBase 类继承，因为每个 Razor 组件都必须从 ComponentBase 继承。请注意，我们还将类命名为 FetchDataBase，这与我们的原始 FetchData 组件不同。这是因为 Blazor 仍然会将这两个文件视为两个独立的类。代码隐藏功能的实现是通过继承完成的。这也是我们将所有成员的访问修饰符从 private 更改为 protected 的原因。

请注意带有 [Inject] 特性的字段。此特性用于将服务注入 Razor 组件的代码隐藏文件中，而不是使用构造函数注入。此特性相当于在 Razor 组件中使用 @Inject。

在此类中，我们在组件初始化时从 sample-data 文件夹中可找到的 weather.json 文件加载一些数据。文件内容如下：

```
[
    {
        "date": "2022-01-06",
        "temperatureC": 1,
        "summary": "Freezing"
    },
    {
        "date": "2022-01-07",
        "temperatureC": 14,
        "summary": "Bracing"
    },
    {
        "date": "2022-01-08",
        "temperatureC": -13,
        "summary": "Freezing"
    },
    {
        "date": "2022-01-09",
        "temperatureC": -16,
        "summary": "Balmy"
    },
    {
        "date": "2022-01-10",
        "temperatureC": -2,
        "summary": "Chilly"
    }
]
```

现在，我们将用以下内容替换 FetchData.razor 文件的内容：

```
@page "/fetchdata"
@inherits FetchDataBase

<PageTitle>Weather forecast</PageTitle>

<h1>Weather forecast</h1>

<p>This component demonstrates fetching data from the server.</p>

@if (forecasts == null)
{
    <p><em>Loading...</em></p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Date</th>
                <th>Temp. (C)</th>
                <th>Temp. (F)</th>
                <th>Summary</th>
            </tr>
        </thead>
        <tbody>
@foreach (var forecast in forecasts)
{
    <tr>
        <td>@forecast.Date.ToShortDateString()</td>
        <td>@forecast.TemperatureC</td>
        <td>@forecast.TemperatureF</td>
        <td>@forecast.Summary</td>
    </tr>
}
        </tbody>
    </table>
}
```

如我们所见，整个 @code 部分已被删除。该文件现在从 FetchDataBase 类继承。否则，它在功能上与之前相同。

Blazor 的另一个有趣功能是它能够与网页上的 JavaScript 进行互操作，我们将在下一节中查看此功能。

## JavaScript 互操作

Blazor 中的 JavaScript 互操作功能允许 C# 代码调用 JavaScript 方法，也允许 JavaScript 代码调用 C# 方法。让我们演示一下它的工作原理。首先，我们将以下脚本元素添加到 wwwroot 文件夹中的 index.html 文件中，位置在对 Blazor JavaScript 库的引用下方的任何位置：

```
<script>
window.displayAlert = () => {
    alert('Counter successfully increased');
}
</script>
```

请注意，**displayAlert** 方法已添加到 window 的作用域中。这是 Blazor 使用的作用域。否则，该方法对 Blazor 代码不可达。

然后，我们将打开 **Pages** 文件夹中的 **Counter.razor** 文件，并用以下内容替换其内容：

```
@page "/counter"
@inject IJSRuntime JS

<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

@code {
    private int currentCount = 0;

    private async Task IncrementCount()
    {
        currentCount++;

        await JS.InvokeVoidAsync("displayAlert");
    }
}
```

为了使 JavaScript 互操作正常工作，我们注入了一个 **IJSRuntime** 对象，该对象会与所有其他 Blazor 依赖项一起自动注册。此服务允许我们调用任何合适的 JavaScript 方法。在我们的示例中，我们通过 **InvokeVoidAsync** 调用 **displayAlert** 方法，因为它不返回任何值。但是，如果我们想从 JavaScript 方法中提取值，则会改用 **InvokeAsync**。另外，如果 JavaScript 方法接受任何参数，我们会在方法名之后传递它们。例如，如果我们有一个名为 **getFullName** 的方法，它接受两个字符串参数并返回一个字符串，我们将以以下方式调用它：
