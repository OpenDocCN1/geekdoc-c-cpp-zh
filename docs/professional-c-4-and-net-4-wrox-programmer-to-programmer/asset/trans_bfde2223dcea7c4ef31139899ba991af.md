

可以与活动相关联以生成图 57-20 中的图像。
还可以在工作流执行过程中从中提取数据，这些数据可用于形成工作流执行流的审计跟踪。

## 自定义服务

除了内置服务（如持久性服务和跟踪服务）之外，您还可以将自己的对象添加到 WorkflowRuntime 维护的服务集合中。这些服务通常使用接口和实现来定义，因此您可以在不重新编写工作流的情况下替换服务。

本章前面介绍的状态机使用以下接口：

```csharp
[ExternalDataExchange]
public interface IDoorService
{
    void LockDoor();
    void UnlockDoor();

    event EventHandler<ExternalDataEventArgs> RequestEntry;
    event EventHandler<ExternalDataEventArgs> OpenDoor;
    event EventHandler<ExternalDataEventArgs> CloseDoor;
    event EventHandler<ExternalDataEventArgs> FireAlarm;

    void OnRequestEntry(Guid id);
    void OnOpenDoor(Guid id);
    void OnCloseDoor(Guid id);
    void OnFireAlarm(Guid id);
}
```

该接口由工作流用于调用服务的方法以及服务引发并由工作流使用的事件组成。使用 ExternalDataExchange 特性指示工作流运行时，该接口用于运行中的工作流与服务实现之间的通信。

在状态机中，有多个 CallExternalMethodActivity 实例用于调用此外部接口上的方法。一个示例是门锁定或解锁时——工作流需要执行对 UnlockDoor 或 LockDoor 方法的方法调用，服务通过向门锁发送命令来锁定或解锁门，以此响应。

当服务需要与工作流通信时，这是通过使用事件来完成的，因为工作流运行时还包含一个名为 ExternalDataExchangeService 的服务，它充当这些事件的代理。引发事件时使用此代理，因为在事件传递时工作流可能未加载到内存中。因此，事件首先路由到外部数据交换服务，该服务检查工作流是否已加载，如果未加载，则从持久性存储区对其进行重新激活，然后将事件传递给工作流。

用于构建 ExternalDataExchangeService 以及为服务定义的事件构建代理的代码如下所示：

```csharp
WorkflowRuntime runtime = new WorkflowRuntime();
ExternalDataExchangeService edas = new ExternalDataExchangeService();

runtime.AddService(edas);
DoorService service = new DoorService();
edas.AddService(service);
```

这将构建外部数据交换服务的一个实例并将其添加到运行时。然后，它创建 DoorService（本身实现 IDoorService）的一个实例，并将其添加到外部数据交换服务中。

![](img/70ec1e507fa16a933b9a183760a019c9_1843_0.png)

ExternalDataExchangeService.Add 方法为自定义服务定义的每个事件构建一个代理，以便在传递事件之前可以加载持久化的工作流。如果您不在外部数据交换服务中托管服务，则引发事件时将没有任何内容侦听这些事件，因此它们不会被传递到正确的工作流。

事件使用 ExternalDataEventArgs 类，因为其中包含要将事件传递到的工作流实例 ID。如果有其他值需要从外部事件传递到工作流，则应从 ExternalDataEventArgs 派生一个类，并将这些值作为属性添加到该类中。

## 与 Windows Communication Foundation 集成

从 .NET 3.5 开始，有两个活动可用于支持工作流与 WCF 之间的集成。它们是 SendActivity 和 ReceiveActivity。SendActivity 更贴切地称为 CallActivity，因为它所做的是向 WCF 服务发出请求，并可以选择将结果作为参数公开，这些参数可以在调用工作流中绑定。

然而，更有趣的一点是 ReceiveActivity。这允许工作流成为 WCF 服务的实现，因此现在工作流就是服务。以下示例使用工作流公开服务，并且还使用新的服务测试主机工具来测试服务，而无需编写单独的测试程序。

在 Visual Studio 2010 的“新建项目”菜单中，选择 WCF 节点，然后选择“顺序工作流服务库”条目，如图 57-21 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1844_0.png)

这将创建一个包含工作流（如图 57-22 所示）、应用程序配置文件和服务接口的库。此示例的代码可在 06_ExposeWCFService 子目录中找到。

工作流公开合约的 Hello 操作，还为该操作的参数和操作的返回值定义属性。然后，您只需添加提供服务执行行为的代码，服务即完成。

![](img/70ec1e507fa16a933b9a183760a019c9_1844_1.png)

为此示例，将 CodeActivity 拖放到 ReceiveActivity 上，如图 57-23 所示，然后双击该活动以提供服务实现。

![](img/70ec1e507fa16a933b9a183760a019c9_1845_0.png)

以下代码片段所示即是此服务实现的全部内容：

```csharp
public sealed partial class Workflow1 : SequentialWorkflowActivity
{
    public Workflow1()
    {
        InitializeComponent();
    }

    public String returnValue = default(System.String);
    public String inputMessage = default(System.String);

    private void codeActivity1_ExecuteCode(object sender, EventArgs e)
    {
        this.returnValue = string.Format("You said {0}", inputMessage);
    }
}
```

由于 Hello 操作的服务合同包含参数 (inputMessage) 和返回值，这些已作为公共字段公开给工作流。在代码中，我们将 returnValue 设置为字符串值，这就是调用 WCF 服务时返回的内容。

如果编译此服务并按 F5，您会注意到 Visual Studio 2010 的一个功能——WCF 测试客户端应用程序，如图 57-24 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1845_1.png)

在此处，您可以浏览服务公开的操作，双击某个操作后，窗口右侧将显示，其中列出了该服务使用的参数以及公开的任何返回值。

要测试服务，请为 message 属性输入一个值，然后单击“调用”按钮。这将通过 WCF 向服务发出请求，服务将构建并执行工作流，调用代码活动，然后运行代码隐藏，并最终将工作流的结果返回到 WCF 测试客户端。

如果您希望手动将工作流托管为服务，可以使用 System.WorkflowServices 程序集中定义的新 WorkflowServiceHost 类。以下代码片段显示了最小主机实现：

```csharp
using (WorkflowServiceHost host = new WorkflowServiceHost(typeof(YourWorkflow)))
{
    host.Open();
    Console.WriteLine("Press [Enter] to exit");
    Console.ReadLine();
}
```

在此，我们构建了 WorkflowServiceHost 的一个实例并将其传递给将要执行的工作流。这与托管 WCF 服务时使用 ServiceHost 类的方式类似。它将读取配置文件以确定服务将监听哪些终结点，然后等待服务请求。

下一节将介绍托管工作流的其他一些选项。

## 托管工作流

在进程中托管 WorkflowRuntime 的代码将因应用程序本身而异。

对于 Windows Forms 应用程序或 Windows 服务，典型做法是在应用程序启动时构建运行时，并将其存储在主应用程序类的属性中。

响应应用程序中的某些输入（例如用户单击用户界面上的按钮）时，您可能会构建工作流实例并在本地执行该实例。工作流可能需要与用户通信——例如，您可以定义一个外部服务，在将订单发布到后端服务器之前提示用户确认。

在 ASP.NET 中托管工作流时，通常不会使用消息框提示用户，而是导航到站点上请求确认的不同页面，然后显示确认页面。在 ASP.NET 中托管运行时时，典型做法是重写 Application_Start 事件，并在其中构建工作流运行时的实例，以便站点的其他所有部分都可以访问它。您可以将运行时实例存储在静态属性中，但更常见的做法是将其存储在应用程序状态中，并提供一个访问器方法，该方法将从应用程序状态中检索工作流运行时，以便在应用程序的其他位置使用。

无论哪种情况——Windows Forms 或 ASP.NET——您都会构建工作流运行时的实例并向其添加服务，如下所示：

```csharp
WorkflowRuntime workflowRuntime = new WorkflowRuntime();
workflowRuntime.AddService(
    new SqlWorkflowPersistenceService(conn, true, new TimeSpan(1,0,0),
    new TimeSpan(0,10,0)));
// Execute a workflow here.
```

要执行工作流，您需要使用运行时的 CreateInstance 方法创建该工作流的实例。该方法有多个重载，可用于构建基于代码的工作流或在 XML 中定义的工作流的实例。

在本章到目前为止，您已将工作流视为 .NET 类——这确实是工作流的一种表示形式。但是，您可以使用 XML 定义工作流，运行时将构建工作流的内存表示形式，然后在您调用 WorkflowInstance 的 Start 方法时执行它。

在 Visual Studio 中，您可以通过从“添加新项”对话框中选择“顺序工作流（带代码分离）”或“状态机工作流（带代码分离）”项来创建基于 XML 的工作流。这将创建扩展名为 .xoml 的 XML 文件并将其加载到设计器中。

