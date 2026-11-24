

## 从可更新面板内部执行完整回发

默认情况下，UpdatePanel 中所有会执行回发的子控件都作为隐式异步回发触发器运行。你可以通过将 ChildrenAsTriggers 设置为 false 来阻止它们全部触发面板更新。请注意，当 ChildrenAsTriggers 为 false 时，来自子控件的回发会被处理为异步回发，它们会修改相关服务器控件的状态，但不会更新面板的用户界面。

可能会出现这种情况：你需要响应控件事件，从 UpdatePanel 控件内部执行完整的常规回发。在这种情况下，你使用 PostBackTrigger 组件，如下所示：

```
<asp:UpdatePanel runat="server" ID="UpdatePanel1">
<ContentTemplate>
</ContentTemplate>
<Triggers>
<asp:AsyncPostBackTrigger ControlID="DropDownList1"
    EventName="SelectedIndexChanged" />
<asp:PostBackTrigger ControlID="Button1" />
</Triggers>
</asp:UpdatePanel>
```

前面的面板同时具有同步和异步回发触发器。当用户更改下拉列表的选择时，面板会更新；当用户单击按钮时，整个宿主页面会刷新。

`PostBackTrigger` 组件会导致 `UpdatePanel` 控件内部引用的控件执行常规回发。这些触发器必须是受影响的 `UpdatePanel` 的子元素。

`PostBackTrigger` 对象不支持 `EventName` 属性。如果某个同名控件正在导致表单提交，ASP.NET AJAX 客户端脚本会照常让请求通过。然后，ASP.NET 运行时会通过查看其 `IPostBackEventHandler` 实现，确定回发控件需要引发哪个服务器回发事件。

> **注意** 什么时候应该使用 `PostBackTrigger` 组件从可更新面板内部触发完整回发？例如，如果你需要一个按钮来刷新给定的面板，为什么不将按钮的 `Click` 事件列为异步触发器，并让按钮位于面板之外呢？
>
> 尤其是在涉及复杂和模板控件时，可能不容易将用户界面块分离到不同的面板和单个控件中。因此，最简单且通常是唯一的解决方案是将整个用户界面块包装在可更新面板中。如果面板中的单个控件需要触发完整回发，你需要使用 `PostBackTrigger` 组件。

## 向用户提供反馈

异步回发的机制使显示的页面保持运行。因此，让计算机执行可能耗时较长的任务可能会出现问题。用户能否抵制反复单击该按钮的诱惑？用户能否耐心等待结果显示？最后，用户是否会因为在不知道发生了什么的情况下等待而感到沮丧和恼火？毕竟，如果页面正在执行完整回发，浏览器本身通常会提供一些用户反馈来指示正在发生这种情况。使用 ASP.NET AJAX 时，回调不会强制执行浏览器主导的回发，浏览器的可视反馈系统也不会被调用来告知用户正在发生事情。

持续的体验带来了新问题。应向用户提供反馈，让他们知道正在进行某项操作。此外，如果用户通过单击元素启动新操作，则应禁用用户界面元素。ASP.NET AJAX 提供了 `UpdateProgress` 控件，用于在页面中的任何面板正在刷新时显示模板化内容。

## UpdateProgress 控件

`UpdateProgress` 控件旨在在一个或多个 `UpdatePanel` 控件正在更新时，在浏览器上提供任何类型的反馈。如果页面中有多个面板，你可能希望在页面中为进度控件找到一个方便的位置，或者（如果可能）以编程方式将其移动到正在更新的面板相关的正确位置。你可以使用层叠样式表（CSS）随意设置控件的样式和位置。

与 UpdateProgress 控件关联的用户界面由 ASP.NET AJAX 框架显示和隐藏，无需你亲自操作。UpdateProgress 控件具有表 20-6 中列出的属性。

| 属性 | 说明 |
| :--- | :--- |
| AssociatedUpdatePanelID | 获取和设置与此控件关联的 UpdatePanel 控件的 ID。 |
| DisplayAfter | 获取和设置显示进度模板后的时间（以毫秒为单位）。默认值为 500。 |
| DynamicLayout | 指示进度模板是否在页面中动态呈现。默认值为 true。 |
| ProgressTemplate | 指示在异步回发持续时间超过 DisplayAfter 属性指定的时间时显示的模板。 |

UpdateProgress 控件可以绑定到特定的 UpdatePanel 控件。你通过 AssociatedUpdatePanelID 字符串属性设置绑定。如果未指定可更新面板，则进度控件会针对页面中的任何面板显示。进度条的用户界面在页面呈现时插入到宿主页面中。但是，它最初使用 CSS display 属性隐藏。

当设置为 none 时，CSS display 属性不会显示给定的 HTML 元素，并重用页面中的其空间，以便其他元素可以正确向上移动。当 display 属性的值切换为开启时，现有元素会移动以给新元素腾出空间。

如果你想为进度控件保留空间，并在没有更新操作进行时将其留空，只需将 DynamicLayout 属性设置为 false 即可。

## 组合进度屏幕

控件在等待面板更新时显示 ProgressTemplate 属性的内容。你可以以声明方式或以编程方式指定模板。在后一种情况下，你将属性分配给任何实现 ITemplate 接口的对象。在前一种情况下，你可以轻松地以声明方式指定进度控件的标记，如下面的代码所示：

```
<asp:UpdateProgress runat="server" ID="UpdateProgress1">
    <ProgressTemplate>
    ...
    </ProgressTemplate>
</asp:UpdateProgress>
```

你可以在进度模板中放置任意组合的控件。但是，大多数时候，你可能只会在那里放一些文本和一个动画 GIF。（参见图 20-3。）

![](img/d5885b58b7e505fdf2c39c12f41dce6f_894_0.png)

图 20-3 一个告知用户正在执行某项工作的进度模板。

请注意，UpdateProgress 控件并非设计为仪表组件，而是一个用户定义的面板，ScriptManager 控件在面板刷新开始前显示它，并在完成后立即将其隐藏。

> **重要** 如果你正在寻找一个用于监视服务器端任务进度的真实仪表条，那么部分呈现和 UpdateProgress 控件都不是合适的工具。如本章后面所述，轮询是部分呈现的主要缺点之一，而从客户端监视服务器任务时，轮询是不可避免的。

## 用于更丰富反馈的客户端事件

每个异步回发都通过脚本在客户端触发。整个操作由 PageRequestManager 客户端对象执行，它在底层调用 XMLHttpRequest 对象。开发人员对底层操作有什么样的控制？如果直接管理 XMLHttpRequest，你可以完全控制请求和响应。但是，当这些关键步骤由系统为你管理时，除非请求管理器支持事件模型，否则你能做的事情不多。

Sys.WebForms.PageRequestManager 对象提供了一些事件，以便你可以自定义请求和响应的处理。表 20-7 列出了支持的事件，这些事件会指示部分更新页面的 Ajax 回发过程中的主要步骤。事件按其发送到客户端页面的顺序列出。

| 事件 | 事件参数 | 说明 |
| :--- | :--- | :--- |
| initializeRequest | InitializeRequestEventArgs | 在请求准备发送之前发生 |
| beginRequest | BeginRequestEventArgs | 在请求发送之前发生 |
| pageLoading | PageLoadingEventArgs | 在响应已获取但页面上的任何内容尚未更新时发生 |
| pageLoaded | PageLoadedEventArgs | 在异步回发导致页面上所有内容刷新后发生 |
| endRequest | EndRequestEventArgs | 在异步回发完成且控件已返回到浏览器后发生 |

