

| 活动 | 属性 | 值 | 说明 |
| :--- | :--- | :--- | :--- |
| InvokeMethod | TargetObject | manager | 这是 OrderSystem 类的一个实例。 |
| | MethodName | ValidateOrder | OrderSystem 类上的一个方法 |
| | Result | ValidationErrors | 即将添加到工作流的一个变量 |
| | Parameters | theOrder | 由上面的 GetOrderFromDropFile 方法创建的 Order 类的实例 |

![](img/855329d412afe94041d9d66af91073f1_936_0.png)

**图 26-15**

接下来，处理会根据订单中是否遇到错误进行分支。如果订单有效，则将其添加到集合中以供进一步处理。但是，如果存在任何验证错误，则会显示这些错误并且工作流结束（参见图 26-15）。为这些活动设置属性，如下所示：

| 活动 | 属性 | 值 | 说明 |
| :--- | :--- | :--- | :--- |
| If | Condition | ValidationErrors.Length > 0 | 如果之前的 ValidateOrder 调用向集合中添加了任何错误，则该条件将返回 true。 |
| AddToCollection<T> | TypeArgument | OrderManager.Order | 这定义了存储在集合中的对象类型。 |
| | Collection | Orders | 这是工作流的一个变量，用于存储订单。 |
| | Item | theOrder | 要添加到集合中的项。在此示例中，它是一个工作流变量。 |
| ForEach<T> | TypeArgument | String | 这将遍历 ValidationErrors 集合中的每个项以显示它们。 |
| | Values | ValidationErrors | 这是要遍历的集合。 |
| WriteLine | Text | ValidationError | 这是循环中当前迭代的值。 |
| TerminateWorkflow | Reason | *一个或多个订单有错误* | 这将可供调用应用程序用来确定工作流终止的原因。 |

![](img/855329d412afe94041d9d66af91073f1_937_0.png)

**图 26-16**

最后，订单会简单地在控制台上显示，以确认它们已被处理。这是通过另一个 ForEach<T> 活动完成的，该活动写入订单的信息，然后是订单中的每个明细行（参见图 26-16）。这些活动的属性定义如下：

| 活动 | 属性 | 值 | 说明 |
| :--- | :--- | :--- | :--- |
| ForEach<T> | TypeArgument | OrderManager.Order | 这将遍历集合中的每个订单以显示它们。 |
| | Values | Orders | 这是包含提交订单的工作流变量。 |
| WriteLine | Text | String.Format("Order on {0} by {1} for", item.OrderDate, item.CustomerName) | 显示订单标题信息的内容 |
| ForEach<T> | TypeArgument | OrderManager.OrderDetails | 这将遍历提交订单中包含的明细行。 |
| | Values | Item.Details | 这是当前订单中的订单明细集合。 |
| WriteLine | Text | String.Format("{0} {1} (s)", detail.Quantity, detail.ItemName) | 显示每个订单明细行中字段的内容 |

如上所述，您将使用许多工作流变量来在处理期间存储数据。这些变量在下表中描述：

| 变量 | 类型 | 说明 |
| :--- | :--- | :--- |
| theOrder | OrderManager.Order | 将保存当前提交的订单 |
| Orders | List<Order> | 表示当前待处理的订单队列。将默认值设置为 New List(Of Order) 以确保集合已初始化。 |
| ValidationErrors | String() | 将保存当前提交订单中的任何验证错误 |

除了这些变量之外，OrderManager.OrderSystem 类的一个实例将作为参数传递给工作流。打开“参数”窗格并添加以下项。

| 参数 | 类型 | 说明 |
| :--- | :--- | :--- |
| manager | OrderManager.OrderSystem | 将保存提供订单加载和验证处理的对象 |

剩下的就是更新宿主应用程序。如上所述，您将向工作流提供一个 OrderManager 类的实例。这是在控制台应用程序的 Main 方法中完成的：

```
Shared Sub Main()
    Dim inputs As New Dictionary(Of String, Object)
    'Workflow expects the OrderSystem as parameter
    Dim sys As New OrderManager.OrderSystem
    inputs.Add("manager", sys)
    WorkflowInvoker.Invoke(New FulfillmentWorkflow(), inputs)
    Console.WriteLine("Press ENTER to exit")
    Console.ReadLine()
End Sub
```

*来自 Fulfillment 的代码片段*

请记住，工作流的输入是一个 Dictionary(Of String, Object)，并且该字典中的键必须与系统中的参数名称匹配——在此示例中为 manager。

在运行应用程序之前，您还需要添加一个应用程序配置文件。这将包含一个名为 dropFilePath 的单个应用程序设置，该设置应设置为您将添加 XML 文件的位置。

运行应用程序并将 XML 文件复制到受监控的目录。稍作延迟后，您应该在控制台上看到订单内容（参见图 26-17）。

![](img/855329d412afe94041d9d66af91073f1_938_0.png)

**图 26-17**

## 构建自定义活动

除了标准活动库之外，WF 还通过创建自定义活动来支持可扩展性。创建自定义活动就是创建一个从 Activity（或其现有子类之一）继承的新类。创建自定义活动是扩展 WF 的主要方式。您可以使用自定义活动来简化复杂的工作流，将许多常见活动分组到一个新活动中。或者，自定义活动可以创建更易于理解的工作流，使用对业务用户熟悉的术语。自定义活动可用于与企业内使用的业务软件通信，例如与客户关系管理（CRM）或企业资源计划（ERP）系统通信的活动。

使用 WF 4 创建自定义活动比早期版本要容易得多。要创建自定义活动，您需要从 Activity 或其现有子类之一继承，并重写相应的方法。您最常继承的类如下：

- Activity — 基类。仅在以下其他三个类对您的需求来说过于特定时才使用。
- CodeActivity — 当您的活动执行某些操作时使用。您重写 Execute 方法来执行操作。此活动同步工作（与下面的 AsyncCodeActivity 相对），因此整个活动必须完成后工作流才能继续。
- AsyncCodeActivity — 类似于 CodeActivity，但工作是异步执行的。这是创建自定义活动时最常用的继承类。
- NativeActivity — 当您的活动需要与工作流引擎本身交互时使用此类。例如，流控制活动从此类继承。

在为自定义活动定义属性时，您不使用标准类型。相反，您使用泛型类来包装类型。这使您的属性能够与正在运行的工作流通信。您应该在活动中使用三个包装器：

- InArgument(Of type) — 用于包装将提供给工作流的属性
- OutArgument(Of type) — 用于包装工作流将向调用代码公开的属性
- InOutArgument(Of type) — 用于包装将提供给工作流并返回的属性

要了解如何轻松创建新活动并在工作流中使用它，请创建一个新的工作流控制台应用程序 (CustomActivity)。向项目添加一个新类 (EncryptActivity) 作为您的新活动。此新活动将用于在工作流中加密字符串（您还将创建一个用于解密文本的活动）：

```
Imports System.Activities
Imports System.Security.Cryptography
Imports System.Text

Public Class EncryptActivity
    Inherits CodeActivity

    Public Property Input As InArgument(Of String)
    Public Property Password As InArgument(Of String)
    Public Property Output As OutArgument(Of String)

    Protected Overrides Sub Execute(ByVal context As CodeActivityContext)
        Dim aes As New AesCryptoServiceProvider()
        Dim hash As New MD5CryptoServiceProvider()

        ' load the properties from the current workflow context
        Dim plaintext As String = Input.Get(context)
```

