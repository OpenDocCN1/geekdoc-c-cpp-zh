

| Property | Description |
| :--- | :--- |
| AuthenticationService | 获取一个对象，通过该对象可以为客户端身份验证服务设置首选项。 |
| ClientNavigateHandler | 指示处理客户端上 Sys.Application.navigate 事件的 JavaScript 方法的名称，当用户从历史记录列表导航回页面时。 |
| CompositeScript | 获取当前页面的复合脚本（如果有）的引用。 |
| EmptyPageUrl | 在历史记录导航期间目标 Web 页面为空时使用的 URL。 |
| EnableCdn | 指示客户端脚本引用是否从内容分发网络 (CDN) 路径加载。 |
| EnableHistory | 指示页面是否支持历史记录点管理。 |
| EnablePageMethods | 指示 ASP.NET 页面上的静态页面方法是否可以从客户端脚本调用。该属性默认设置为 false。 |
| EnablePartialRendering | 指示页面是否启用部分呈现。该属性默认设置为 true。 |
| EnableScriptGlobalization | 指示 ScriptManager 控件是否呈现支持解析和格式化特定于区域性的信息的客户端脚本。该属性默认设置为 false。 |
| EnableScriptLocalization | 指示 ScriptManager 控件是否为当前区域性检索脚本文件（如果存在）。该属性默认设置为 false。 |
| EnableSecureHistoryState | 指示是否加密历史记录状态字符串。 |
| IsDebuggingEnabled | 指示是否将呈现客户端脚本库的调试版本。@Page 指令上的 debug 特性不影响此属性。 |
| IsInAsyncPostBack | 指示当前页面请求是否是异步回发的结果。 |
| IsNavigating | 指示当前是否正在处理 Navigate 事件。 |
| LoadScriptsBeforeUI | 指示脚本是在页面 UI 标记加载之前还是之后加载。 |
| ProfileService | 获取一个对象，通过该对象可以为客户端配置文件服务设置首选项。 |
| RoleService | 获取一个对象，通过该对象可以为客户端角色服务设置首选项。 |
| ScriptMode | 获取和设置在多种类型可用时要加载的脚本类型（调试或零售）。可能的值来自 ScriptMode 枚举类型：Auto、Inherit、Debug 或 Release。默认值为 Auto，意味着脚本类型是动态确定的。 |
| ScriptPath | 指示应从此路径加载脚本，而不是从程序集 Web 资源加载。 |
| Scripts | 获取 ScriptManager 控件应在页面中包含的脚本引用集合。 |
| Services | 获取 ScriptManager 控件应在页面中包含的服务引用集合。 |
| SupportsPartialRendering | 指示特定浏览器或浏览器版本是否可以支持部分页面呈现。如果此属性设置为 false，则无论 EnablePartialRendering 属性的值如何，页面都不支持部分呈现。该属性默认设置为 true。 |

The script manager is the nerve center of any ASP.NET AJAX pages and does all the work that is necessary to make AJAX features function as expected. Enabling AJAX features mostly means injecting the right piece of script in the right place. The script manager saves ASP.NET developers from dirtying their hands with JavaScript.

## ScriptManager 控件的方法

表 20-2 列出了在 ScriptManager 控件上定义的方法。

| Method | Description |
| :--- | :--- |
| AddHistoryPoint | 创建历史记录点，并将其添加到浏览器的历史记录栈中。 |
| GetCurrent | 静态方法，返回当前页面上活动的 ScriptManager 控件实例。 |
| GetRegisteredArrayDeclarations | 返回以前与页面注册的 ECMAScript 数组声明的只读集合。 |
| GetRegisteredClientScriptBlocks | 返回以前与 ScriptManager 控件注册的客户端脚本块的只读集合。 |
| GetRegisteredDisposeScripts | 返回以前与页面注册的释放脚本的只读集合。 |
| GetRegisteredExpandoAttributes | 返回以前与页面注册的自定义（expando）特性的只读集合。 |
| GetRegisteredHiddenFields | 返回以前与页面注册的隐藏字段的只读集合。 |
| GetRegisteredOnSubmitStatements | 返回以前与页面注册的 onsubmit 语句的只读集合。 |
| GetRegisteredStartupScripts | 返回以前与页面注册的启动脚本的只读集合。 |
| GetStateString | 检索包含表示来自浏览器历史记录的页面状态的键/值对的字符串。 |
| RegisterArrayDeclaration | 静态方法，确保在部分呈现页面中发出 ECMAScript 数组。 |
| RegisterAsyncPostBackControl | 记录指定控件可以从可更新面板内触发异步回发事件。 |
| RegisterClientScriptBlock | 静态方法，确保在部分呈现页面中发出指定的脚本。 |
| RegisterClientScriptInclude | 静态方法，确保通过 <script> 标记的 src 特性导入外部脚本文件的标记在部分呈现页面中发出。 |
| RegisterClientScriptResource | 静态方法，确保从页面资源导入外部脚本的标记在部分呈现页面中发出。 |
| RegisterDataItem | 注册一段数据，该数据将与部分呈现页面的输出一起发送到客户端。 |
| RegisterDispose | 注册需要在异步回发结束时运行客户端脚本以释放客户端资源的控件。 |
| RegisterExpandoAttribute | 静态方法，确保导入自定义非标准特性的标记在部分呈现页面中发出。 |
| RegisterExtenderControl | 将扩展器控件注册到当前 ASP.NET AJAX 页面。 |
| RegisterHiddenField | 静态方法，确保在部分呈现页面中发出指定的隐藏字段。 |
| RegisterOnSubmitStatement | 静态方法，确保与表单 OnSubmit 事件关联的客户端脚本在部分呈现页面中发出。 |
| RegisterPostBackControl | 记录指定控件可以从可更新面板内触发完整回发事件。 |
| RegisterScriptControl | 将脚本控件注册到当前 ASP.NET AJAX 页面。 |
| RegisterScriptDescriptors | 将脚本描述符注册到当前 ASP.NET AJAX 页面。 |
| RegisterStartupScript | 静态方法，确保客户端脚本在部分呈现页面的 <form> 标记末尾发出。这样，脚本将在页面刷新完成时执行。 |
| SetFocus | 允许在异步回发后将输入焦点移动到指定的客户端元素。 |

All static methods emit some form of script or markup in the client page. These static methods are the AJAX counterpart of similar methods defined on the page's ClientScript object that you should know from earlier versions of ASP.NET. The static RegisterXXX methods on the ScriptManager class ensure that the given piece of script and markup is properly emitted only once in each partial update of the ASP.NET AJAX page. Similarly, other nonstatic RegisterXXX methods should be seen as tools to emit proper script code in ASP.NET AJAX pages—especially script code that is associated with custom controls.

Note: What's the difference between RegisterXXX methods in the ScriptManager control and the page's ClientScript object, which is an instance of the ClientScriptManager class? The registration methods of ClientScriptManager and ScriptManager serve the same purpose but in radically different scenarios.

You need to use the ScriptManager's methods only if you need to emit script code during an AJAX partial rendering postback operation. An AJAX partial-rendering postback operation is processed by the run time as usual, except for the rendering stage. At this time, the markup is generated and any registered script is emitted. Because during AJAX postbacks the ScriptManager is responsible for the markup rendering, it's the ScriptManager that needs to know about registered scripts to emit.

If you stick to using ClientScriptManager's methods in an AJAX page, you risk the possibility that no script will be emitted during the refresh of an updatable panel. As a result, a portion of your page might display strange behaviors.

## ScriptManager 控件的事件

表 20-3 详细介绍了 ScriptManager 控件引发的事件。

| Event | Description |
| :--- | :--- |
| AsyncPostBackError | 在异步回发期间服务器上未处理的异常时发生。 |
| Navigate | 当用户单击浏览器的“后退”或“前进”按钮时发生。 |
| ResolveCompositeScriptReference | 当 ScriptManager 控件即将解析复合脚本引用时发生。 |
| ResolveScriptReference | 当 ScriptManager 控件即将解析脚本引用时发生。 |

These events are much more than mere notifications of something that has happened on the server. Both give you good chances to intervene effectively in the course of the application.

For example, by handling the ResolveScriptReference event, you can change the location from where the script is going to be downloaded on the client:

```
protected void ResolveScript(object sender, ScriptReferenceEventArgs e)
{
    // Check Path or Name on the e.Script object based on what you've put in Scripts.
    // Next, you specify the real file to load
    if (String.Equals(e.Script.Path, "personal.js", StringComparison.OrdinalIgnoreCase))
        e.Script.Path = "person.js";
}
```

