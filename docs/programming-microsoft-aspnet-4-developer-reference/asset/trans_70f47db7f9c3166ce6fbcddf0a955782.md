

| Method | Description |
|---|---|
| GetTypeHashCode | 获取由 ASP.NET aspx 页面对象在运行时生成的哈希码。在基础 Page 类中，该方法实现直接返回 0；实际页面使用的类会返回有意义的数字。 |
| GetValidators | 返回指定验证组的控件验证器集合。 |
| HasControls | 确定页面是否包含任何子控件。 |
| LoadControl | 编译并加载 .ascx 文件中的用户控件，并返回一个 Control 对象。如果用户控件支持缓存，则返回的对象是 PartialCachingControl。 |
| LoadTemplate | 编译并加载 .ascx 文件中的用户控件，并将其封装在实现 ITemplate 接口的内部类实例中返回。该内部类名为 SimpleTemplate。 |
| MapPath | 获取绝对或相对虚拟路径映射到的物理完全限定路径。 |
| ParseControl | 解析格式正确的输入字符串，并返回与指定标记文本对应的控件实例。如果字符串包含多个控件，则仅考虑第一个。可以省略 runat 属性。该方法返回 Control 类型的对象，必须将其转换为更具体的类型。 |
| RegisterRequiresControlState | 将控件注册为需要控件状态的控件。 |
| RegisterRequiresPostBack | 将指定控件注册为接收回发处理通知，即使其 ID 与发布数据集合中的任何 ID 都不匹配。该控件必须实现 IPostBackDataHandler 接口。 |
| RegisterRequiresRaiseEvent | 将指定控件注册为处理传入回发事件。该控件必须实现 IPostBackEventHandler 接口。 |
| RegisterViewStateHandler | 该方法主要用于内部用途，它设置一个内部标志，导致页面视图状态被持久化。如果在预呈现阶段未调用此方法，则永远不会写入视图状态。通常，只有页面的 HtmlForm 服务器控件会调用此方法。无需在用户应用程序中调用它。 |
| ResolveUrl | 根据 TemplateSourceDirectory 属性的值，将相对 URL 解析为绝对 URL。 |
| Validate | 指示页面中包含的任何验证控件验证其分配的信息。如果在页面中定义了该方法，则它遵循 ASP.NET 验证组。 |

LoadControl 和 LoadTemplate 方法共享通用代码基础结构，但返回不同的对象，如以下伪代码所示：

```
public Control LoadControl(string virtualPath)
{
    Control ascx = GetCompiledUserControlType(virtualPath);
    ascx.InitializeAsUserControl();
    return ascx;
}

public ITemplate LoadTemplate(string virtualPath)
{
    Control ascx = GetCompiledUserControlType(virtualPath);
    return new SimpleTemplate(ascx);
}
```

这两种方法与 ParseControl 方法不同，后者从不导致编译，而只是解析字符串并推断控件信息。然后使用该信息来创建和初始化控件类的新实例。如前所述，在此上下文中不需要 runat 属性。在 ASP.NET 中，runat 属性至关重要，但在实践中，它除了标记要解析和实例化的周围标记文本外，没有其他作用。它不包含用于实例化控件的有用信息，因此可以从直接传递给 ParseControl 的字符串中省略它。

## Script-Related Methods

表 5-13 枚举了 Page 类中与要插入到客户端页面的 HTML 和脚本代码相关的所有方法。

| Method | Description |
|---|---|
| GetCallbackEventReference | 获取对客户端函数的引用，调用该函数时会启动向服务器端事件的客户端回调。 |
| GetPostBackClientEvent | 调用 GetCallbackEventReference。 |
| GetPostBackClientHyperlink | 将 javascript: 追加到从 GetPostBackEventReference 接收到的返回字符串开头。例如：javascript:_doPostBack('CtlID','') |
| GetPostBackEventReference | 返回客户端脚本函数的原型，调用该函数会导致回发。它接受一个 Control 和一个参数，并返回类似 __doPostBack('CtlID','') 的字符串。 |
| IsClientScriptBlockRegistered | 确定指定的客户端脚本是否已在页面中注册。它已标记为已弃用。 |
| IsStartupScriptRegistered | 确定指定的客户端启动脚本是否已在页面中注册。它已标记为已弃用。 |
| RegisterArrayDeclaration | 使用此方法向客户端页面添加 ECMAScript 数组。此方法接受数组名称和一个将原样用作数组主体的字符串。例如，如果使用 theArray 和 "a"、"b" 等参数调用该方法，则会得到以下 JavaScript 代码：var theArray = new Array('a', 'b'); 它已标记为已弃用。 |
| RegisterClientScriptBlock | ASP.NET 页面使用此方法在客户端页面的 HTML <form> 元素开始标记之后发出客户端脚本块。它已标记为已弃用。 |
| RegisterHiddenField | 使用此方法在页面上自动注册隐藏字段。它已标记为已弃用。 |
| RegisterOnSubmitStatement | 使用此方法发出处理客户端 OnSubmit 事件的客户端脚本代码。该脚本应为对在其他地方注册的客户端代码的 JavaScript 函数调用。它已标记为已弃用。 |
| RegisterStartupScript | ASP.NET 页面使用此方法在客户端页面的 HTML </form> 元素结束标记之前发出客户端脚本块。它已标记为已弃用。 |
| SetFocus | 将浏览器焦点设置到指定控件。 |

如您所见，表 5-13 中的一些方法被标记为已弃用，这些方法在 ASP.NET 1.x 中定义且可用，但在 ASP.NET 4 应用程序中，您应避免调用它们，而应改用 ClientScript 属性公开的同名方法。

```
// Avoid this in ASP.NET 4 Page.RegisterArrayDeclaration(...);
```

```
// Use this in ASP.NET 4 Page.ClientScript.RegisterArrayDeclaration(...);
```

ClientScript 属性返回 ClientScriptManager 类的实例，并代表在页面内以编程方式发出脚本代码的中央控制台。

表 5-13 中列出的方法可让您在客户端页面中发出 JavaScript 代码。使用这些方法中的任何一种时，您实际上是在告诉页面在呈现时插入该脚本代码。因此，当这些方法中的任何一种执行时，脚本相关信息会简单地缓存在内部结构中，并在页面对象生成其 HTML 文本时稍后使用。

## Events of the Page Class

Page 类会在页面生命周期期间触发一些事件。如表 5-14 所示，一些事件与页面的典型生命周期（初始化、回发和呈现阶段）正交，并在出现额外页面情况时触发。让我们简要回顾这些事件，然后深入讨论页面生命周期。

| Event | Description |
|---|---|
| AbortTransaction | 当标记为参与自动事务的 ASP.NET 页面中的事务中止时发生 |
| CommitTransaction | 当标记为参与自动事务的 ASP.NET 页面中的事务提交时发生 |
| DataBinding | 当在页面上调用 DataBind 方法以将所有子控件绑定到其各自的数据源时发生 |
| Disposed | 当页面从内存中释放时发生，这是页面生命周期的最后阶段 |
| Error | 当抛出未处理的异常时发生。 |
| Init | 当页面初始化时发生，这是页面生命周期的第一步 |
| InitComplete | 当所有子控件和页面都已初始化时发生 |
| Load | 页面初始化后加载时发生 |
| LoadComplete | 当页面加载完成且服务器事件已引发时发生 |
| PreInit | 在页面初始化阶段开始前立即发生 |
| PreLoad | 在页面加载阶段开始前立即发生 |
| PreRender | 当页面即将呈现时发生 |
| PreRenderComplete | 在预呈现阶段开始前立即发生 |
| SaveStateComplete | 当页面的视图状态已保存到持久化介质时发生 |
| Unload | 当页面从内存中卸载但尚未释放时发生 |

## The Eventing Model

请求页面时，其类及其包含的服务器控件负责执行请求并将 HTML 呈现回客户端。客户端与服务器之间的通信是无状态且断开连接的，因为它基于 HTTP 协议。然而，现实世界的应用程序需要在对同一页面的连续调用之间保持一些状态。使用 ASP 以及其他服务器端开发平台（如 Java Server Pages 和 PHP）时，程序员完全负责持久化状态。相比之下，ASP.NET 提供了内置基础结构，以透明的方式保存和恢复页面的状态。这样一来，尽管底层协议是无状态的，客户端体验看起来就像是一个持续执行的进程。不过，这只是一种幻觉。

