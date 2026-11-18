
{paramValuesConfig.MaxIncrementValue
    } are not allowed!", new[]{ validationContext.
MemberName });
    return ValidationResult.Success;
}
}
```

```
public class ParamValuesConfig
{
    public int MaxIncrementValue { get; set; } = 5;
}
```

在这个类中，我们检查整数值是否不大于特定数量。我们将其比较的数量是从 ParamValuesConfig 服务的实例中提取的，默认值为 5。我们通过 ValidationContext 参数解析此服务。要注册此服务，我们只需在 Program.cs 文件中添加以下行：

```
builder.Services.AddScoped<ParamValuesConfig>();
```

接下来，我们需要向表单添加一个模型，以便可以将此特性应用到该模型上。在我们的示例中，我们将在项目内创建一个 Models 文件夹，并向其中添加 CounterModel.cs 文件，内容如下：

```
namespace HostedBlazorWasmDemo.Client.Models;
public class CounterModel
{
    [MaxIncrementValidator]
    public int IncrementBy { get; set; } = 1;
}
```

如您所见，我们有一个名为 IncrementBy 的整数字段。这是我们要应用该特性的字段。

接下来，我们将用以下内容替换 Counter.razor 文件的内容：

```
@page "/counter"
@using HostedBlazorWasmDemo.Client.Models;
<PageTitle>Counter</PageTitle>

<h1>Counter</h1>

<p role="status">Current count: @currentCount</p>

<button class="btn btn-primary" @onclick="IncrementCount">Click me</button>

<EditForm Model="@counterModel" >
    <DataAnnotationsValidator />
    <ValidationSummary />
    <label for="incrementBy">Increment by:</label>
    <InputNumber id="incrementBy" @bind-Value="counterModel.IncrementBy" />
</EditForm>
```

在这里，我们有一个 EditForm Razor 组件，它代表一个 Blazor 表单。在其中，我们有 DataAnnotationsValidator 和 ValidationSummary 组件，它们提供验证表单和显示验证错误的功能。还有一个 InputNumber Razor 组件，我们将其绑定到 CounterModel 实例的 IncrementBy 字段。

现在，我们需要对 @code 块进行一些更改。它应该如下所示：

```
@code {
    private CounterModel counterModel = new();

    private int currentCount = 0;

    private async Task IncrementCount()
    {
        currentCount += counterModel.IncrementBy;
    }
}
```

现在，如果我们构建并启动 Server 项目并导航到 Counter 页面，就可以测试我们的验证逻辑。如果在 IncrementBy 字段中输入高于 5 的任何数字，我们应该会看到验证错误，如图 7.2 所示：

![](img/265a42bff2d6586a2228a1507e329219_224_0.png)

图 7.2：Blazor 表单上的验证错误

这结束了 Blazor 中表单验证的概述。现在，我们将查看其导航功能以及在一个 Razor 组件之间传递状态的能力。

## NavigationManager 和页面之间的状态传递

Blazor 自带 NavigationManager 类，允许在页面之间导航。从 .NET 7 版本开始，您还可以使用它在页面之间传递信息。

为了演示这一点，我们用以下内容替换了 Index.razor 组件的内容：

```
@page "/"
@inject NavigationManager NavigationManager

<button class="btn btn-primary" @onclick="NavigateToCounterComponent">
    Go to Counter
</button>

@code {
    private void NavigateToCounterComponent()
    {
        NavigationManager.NavigateTo("counter",
        new NavigationOptions
        {
            HistoryEntryState = "Navigated here from Index page"
        });
    }
}
```

因此，我们的索引页面现在有一个按钮，将重定向到 Counter 页面。Counter 页面预计会收到一条消息，内容为“Navigated here from Index page”。

现在，我们将对 Counter.razor 文件进行一些更改，以查看是否有效。首先，我们将通过在 @using 指令下方立即放置以下语句，将 NavigationManager 实例注入到其中：

```
@inject NavigationManager NavigationManager
```

然后，我们将在标记区域的任何位置添加以下元素：

```
<p>History entry state : @NavigationManager.HistoryEntryState</p>
```

现在，如果我们启动 Server 应用程序并单击主页上新添加的导航按钮，我们应该会看到带有从 Index 页面传递的消息的 Counter 元素，如图 7.3 所示：

## Counter

![](img/265a42bff2d6586a2228a1507e329219_225_0.png)

图 7.3：从另一个 Razor 组件传递的导航状态

这结束了托管 Blazor WebAssembly 的概述。现在，我们将了解 Blazor Server 的基础知识，并演示一些其他 Blazor 功能。

## 设置 Blazor Server

我们现在将创建一个名为 BlazorServerDemo 的 Blazor Server 项目。可以通过 IDE 中的 Blazor Server 项目模板创建，也可以通过执行以下 CLI 命令创建：

```
dotnet new blazorserver -o BlazorServerDemo
```

创建后，我们可以查看该项目在结构上与我们的 Blazor WebAssembly 有何不同。首先要注意的是，这个项目只不过是一个标准的 ASP.NET Core 应用程序，只是添加了一些额外的 Blazor 依赖项。它在服务器上运行。您可以向其中添加任何标准 ASP.NET Core 组件，例如 MVC 组件、Razor Pages、API 控制器等等。

Blazor Server 组件通过在 Program.cs 文件中添加以下行来配置：

```
builder.Services.AddServerSideBlazor();
```

并将以下步骤添加到中间件管道中：

```
app.MapBlazorHub();
app.MapFallbackToPage("*/_Host");
```

项目结构中还存在一些其他差异。如您可能已注意到，wwwroot 文件夹中没有 index.html 文件。相反，基础级 HTML 位于 _Host.cshtml 文件中，该文件位于 Pages 文件夹内。如您可能已注意到，此文件的名称是 Program.cs 文件中 app.MapFallbackToPage 调用中的默认参数。

其余结构与 Blazor WebAssembly 项目中的结构相似。App.razor 是 Blazor 应用程序的根元素。Shared 文件夹中的 MainLayout.razor 是默认布局，以此类推。

Razor 组件本身使用与 Blazor WebAssembly 项目中相同的语法。这就是为什么您可以从两种 Blazor 应用程序类型引用 Blazor 类库的原因。但是，这些组件不再编译为可在浏览器中执行的程序集。它们被编译为服务器端类，编译器会完成额外工作来生成将与这些类交互的 HTML 和 JavaScript。SignalR 用作浏览器与服务器之间的通信机制。我们将在第 8 章：SignalR 和双向通信中更详细地介绍它。

由于您已经熟悉 Blazor WebAssembly 和 Blazor Server 的项目结构，我们将查看 Blazor 生成自定义 HTML 元素的能力，这取决于您使用的是哪种类型的 Blazor 应用程序，略有不同。

## Blazor 中的自定义元素

HTML 规范允许您向文档添加自定义元素。您可以将 Blazor 组件转换为纯自定义 HTML 元素。为此，您需要安装以下 NuGet 包：

```
Microsoft.AspNetCore.Components.CustomElements
```

然后，如果您使用的是 Blazor WebAssembly，需要将以下脚本引用添加到 index.html 文件中；如果使用的是 Blazor Server，则添加到 _Host.cshtml 文件中：<script src="_content/Microsoft.AspNetCore.Components.CustomElements/BlazorCustomElements.js"></script>

请注意，与任何其他与 Blazor 互操作的脚本一样，此引用需要插入到对主 Blazor JavaScript 库的引用之后。

然后，您的操作将取决于您使用的是哪种类型的 Blazor 项目。如果我们想将 Counter Razor 组件转换为名为 custom-counter 的 HTML 元素，在 Blazor Server 应用程序的 Program.cs 文件中，我们可以这样做：

```
builder.Services.AddServerSideBlazor(options =>
{
    options.RootComponents.RegisterCustomElement<Counter>("custom-counter");
});
```

同样，在 Blazor WebAssembly 应用程序的 Program.cs 文件中，我们可以这样做：

```
builder.RootComponents.RegisterCustomElement<Counter>("custom-counter");
```

然后，要应用此自定义 HTML 元素，我们只需将其插入到任何页面的标记中，就像插入任何标准 HTML 元素一样：<custom-counter></custom-counter>

接下来，我们将介绍 Razor 组件生命周期以及表示您可以重写的生命周期事件的方法。

## Razor 组件生命周期

ComponentBase 类具有在特定生命周期事件期间触发的可重写方法。通过重写它们，您可以在各种加载阶段添加一些自定义逻辑。这些方法具有同步和异步变体。

其中第一个方法是 SetParameters。在其中，您可以访问 ParameterView 输入参数，它允许您拦截和修改正在 Razor 组件上设置的参数。

下一个方法是 OnInitialized。当组件内部的代码已初始化但组件尚未呈现时，它会被触发。

下一个方法是 OnParametersSet。它允许您在组件类的成员已填充为作为参数传递给它们的值后应用任何自定义逻辑。
