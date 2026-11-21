

![](img/2f7f6d57daf7bad0a388e880ce82d059_339_0.png)

图 17.5：带条件的顺序工作流

## (I) 如何在工作流中处理异常？

工作流中的异常处理与我们在普通 .NET 应用程序中的做法略有不同。下面是如何在工作流中处理异常的带编号快照。

- 1 - 我们有一个标有“查看异常”的小选项卡。如果单击“查看异常”，您将被重定向到仅用于异常的工作流设计器，如带编号快照 2 所示。
- 2 - 这是发生异常时将执行的工作流。我们放置了一个指向名为 raiseException 的方法的代码活动。如果工作流中发生异常，将遵循此路径。

![](img/2f7f6d57daf7bad0a388e880ce82d059_340_0.png)

图 17.6：带异常处理的工作流

## (I) XOML 文件的用途是什么？

变体：如何序列化工作流？

Windows Workflow Foundation 为开发人员提供了一种使用 XAML 创建工作流的声明式方式。有关 XAML 的更多详细信息，请参阅 WPF 章节。这些标记文件以 XOML（可扩展对象标记语言）扩展名存储。在下面的快照中，您可以看到设计器创建的 Workflow1.xoml 文件。标记文件也可以有代码隐藏。为 XOML 文件提供代码隐藏的整个概念是为了将表示与逻辑分离。

在下面的代码快照中，我们制作了一个简单的 XOML 示例。以下是按编号的说明：

- 1 - 要创建 XOML 文件，您需要添加带分离的顺序工作流。这意味着 XOML 文件将与后台代码一起创建。
- 2 - 目前我们有两个活动 code3 和 code1。以下是 XOML 文件内容

```
<?Mapping XmlNamespace="ComponentModel"
ClrNamespace="System.Workflow.ComponentModel"
Assembly="System.Workflow.ComponentModel" ?>
<?Mapping XmlNamespace="Compiler"
ClrNamespace="System.Workflow.ComponentModel.Compiler"
Assembly="System.Workflow.ComponentModel" ?>
<?Mapping XmlNamespace="Activities"
ClrNamespace="System.Workflow.Activities"
Assembly="System.Workflow.Activities" ?>
<?Mapping XmlNamespace="RuleConditions"
ClrNamespace="System.Workflow.Activities.Rules"
Assembly="System.Workflow.Activities" ?>
<SequentialWorkflow x:Class="WorkflowSeq.Workflow1"
x:CompileWith="Workflow1.xaml.cs" ID="Workflow1" xmlns:x="Definition"
xmlns="Activities">
    <Code ExecuteCode="Mycode3" ID="code3" />
    <Code ExecuteCode="Mycode1" ID="code1" />
</SequentialWorkflow>
```

请参阅上面的 XOML 文件片段。您可以看到如何使用 CompileWith 属性链接后台代码。代码构成 SequentialWorkflow 标签的元素。使用标记的最佳之处之一是，我们可以通过更改 XOML 文件来更改序列，而无需重新编译整个应用程序。

![](img/2f7f6d57daf7bad0a388e880ce82d059_341_0.png)

```
private static void CreateXoml()
{
    Workflow1 objwk1 = new Workflow1();
    WorkflowMarkupSerializer objSerializer = new WorkflowMarkupSerializer();
    TextWriter objTextWriter = new StreamWriter(@"C:\MyWorkflow.xml");
    objSerializer.Serialize(objwk1, objTextWriter);
    objTextWriter.Close();
    TextReader objTextReader = new StreamReader(@"C:\MyWorkflow.xml");
    Workflow objwk2 = (Workflow)objSerializer.Deserialize(objTextReader);
    objTextReader.Close();
}
```

图 17.7：XOML 在操作中

在上面的快照中，需要注意的是 λ、A 和 5 个带编号的部分。这些部分与示例无关。但只是为了让您知道，您可以使用 TextWriter 对象序列化任何工作流，并再次将其反序列化。

## (A) 如何向工作流传递参数？

当您调用 startworkflow 函数时，可以使用字典对象以名称/值对的形式传递参数，如下图所示：

```
WorkflowRuntime workflowRuntime = new WorkflowRuntime();
workflowRuntime.StartRuntime();

workflowRuntime.WorkflowCompleted += OnWorkflowCompleted;

Type type = typeof(SequentialWorkflowConditions.MyWorkflow);
workflowRuntime.StartWorkflow(type,);
```

图 17.8：向工作流传递值

注意：作为 IT 专业人员，了解炒作与实用性之间的区别很有用。例如，当有新技术出现时，许多程序员只想实现它，因为他们想学习它。但任何新技术只有对用户有用时才会变得有用。Ajax 是一种将非常有用的技术，因为它确实能极大地改善用户体验。您可以在光盘上获取 Atlas Ajax 安装程序。

## (B) Ajax 解决了什么问题？

为了回答这个问题，首先让我们了解在请求任何网站时浏览器和服务器是如何工作的。下图形象地描绘了 Web 环境。当客户端向服务器发送数据时，它会将表单元素数据、隐藏字段、图片、Cookie 信息发布到服务器，服务器生成页面并将相同信息发送回浏览器。糟糕的部分是，每个请求和响应都会发生这种情况。

上述模型存在以下问题：

- 不必要的数据传输：在上述模型中，客户端和服务器之间传输了不必要的数据。例如，即使我们只想刷新页面的一小部分数据，整个页面也会被发布和刷新。

![](img/2f7f6d57daf7bad0a388e880ce82d059_343_0.png)

图 18.1：问题

- 同步处理：当用户请求页面时，他必须等待完整的往返过程完成。简而言之，请求/响应使用同步模型而非异步模型，这使得用户体验非常困难。有多少次发生过这样的情况：您正在请求页面，却看到下面的屏幕……令人沮丧，对吧。

![](img/2f7f6d57daf7bad0a388e880ce82d059_344_0.png)

- 服务器不必要的处理：因为我们向服务器发布了不必要的信息，服务器因不必要的处理而过载。

## (B) 什么是 Ajax？

Ajax 是一组客户端技术，可在用户界面和 Web 服务器之间提供异步通信。因此，使用 Ajax 的优势是异步通信、最小数据传输，并且服务器不会因不必要的负载而过载。

## (B) Ajax 背后的基本原理是什么？

XMLHttpRequest 是 Ajax 背后的基本原理。它允许浏览器与后端服务器异步通信。XMLHttpRequest 对象允许浏览器与服务器通信，而无需进行回发。

## (B) 什么是 JSON？

JSON 是一种非常轻量的数据格式，基于 JavaScript 语法的子集，即数组和对象字面量。JSON 允许以标准方式与服务器通信。JSON 用作通信表示法，而不是 XML。

```
var oBike = {
    "color" : "Green",
    "Speed" : 200,
};
alert(oBike.color); //outputs "Green"
alert(oBike.Speed); //outputs 200
```

上面的代码创建了一个具有 Color 和 Speed 两个属性的 bike 对象。

## (B) 如何在 JavaScript 中使用 XMLHttpRequest 对象？

下面是一个代码片段，展示了如何使用 XMLHttpRequest 对象。在此代码片段中，我们正在向本地 IIS 发送 GET 请求。以下是根据代码片段中指定的编号对代码片段的说明。

- 1,2,3,4 - 这就像是检查这是什么浏览器，并相应地创建对象。XMLHttpRequest 对象根据不同的浏览器具有不同的技术实现方式。在 Internet Explorer 中，它是 ActiveX 对象，但在其他浏览器中，它是 XMLHttpRequest。因此，如果 window.XMLHttpRequest 不返回 null，则我们可以创建 XMLHttpRequest 对象。如果它返回 null，则我们可以尝试创建 ActiveX 对象 Microsoft.XMLHTTP。如果失败，可能我们有一个较旧版本的 XML，即 MSXML2。因此，在错误处理中，我们将尝试创建 MSXML2 对象。

- 5 - 在此片段中，我们打开与本地主机服务器的连接，并指定我们正在使用的请求类型。在此示例中，我们使用 GET 方法。

- 6 - 最后，我们向服务器发出请求。

- 7 - 在这里，我们获取服务器发回客户端浏览器的请求。这是一个阻塞调用，因为我们需要等待从服务器获取请求。此调用是同步的，这意味着我们需要等待服务器的响应。

```
<SCRIPT Language="javascript">
sendXMLHttpRequest();
function sendXMLHttpRequest()
{
var xmlHttpObj;
if (window.XMLHttpRequest)
{
xmlHttpObj = new XMLHttpRequest();
}
else
{
try(xmlHttpObj = new ActiveXObject("Microsoft.XMLHTTP"));
catch(e)
(xmlHttpObj = new ActiveXObject("Msxml2.XMLHTTP"));
}
xmlHttpObj.open("GET","http://localhost/",false);
xmlHttpObj.send();
alert(xmlHttpObj.responseText);
}
</script>
```

图 18.3：基本 XMLHTTP 代码

## (B) 如何使用 Ajax 进行异步处理？

```
xmlHttpObj.onreadystatechange = function1();
```

上面是有助于我们进行异步处理的代码片段。因此，当 XMLHTTP 请求对象进入 on ready state change 时，将调用 function1()。

