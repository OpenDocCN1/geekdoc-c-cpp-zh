

![](img/9fdff676649c44eb6299d9627f96c2c3_1409_0.png)

图 43-5

与使用配置文件相比，您可以以编程方式配置所有内容，并使用多个默认值。主机应用程序的示例代码不需要任何配置文件。ServiceHost 构造函数的第二个参数为服务定义基地址。使用此基地址的协议，会定义一个默认绑定。HTTP 的默认值为 BasicHttpBinding。

使用自定义服务主机时，您可以在 WCF 库的项目设置中取消选择启动 WCF 服务主机的 WCF 选项。

## WCF 客户端

对于客户端，WCF 在可使用的应用程序类型方面同样灵活。客户端也可以是简单的控制台应用程序。但是，对于房间预订，请创建带有控件的简单 WPF 应用程序，如图 43-6 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1409_1.png)

图 43-6

由于服务主机已配置 ServiceMetadataBehavior，因此它提供 MEX 终结点。启动服务主机后，您可以从 Visual Studio 添加服务引用。添加服务引用时，会弹出图 43-7 所示的对话框。输入服务元数据的链接，URL 为 http://localhost:9000/RoomReservation?wsdl，并将命名空间名称设置为 RoomReservationService。这定义了生成的代理类的命名空间。

添加服务引用会添加对程序集 System.Runtime.Serialization 和 System.ServiceModel 的引用，以及包含绑定信息和服务终结点地址的配置文件。

![](img/9fdff676649c44eb6299d9627f96c2c3_1409_2.png)

图 43-7

从数据契约生成 RoomReservation 类作为分部类。该类包含契约的所有 [DataMember] 元素。RoomServiceClient 类是客户端的代理，包含由操作契约定义的方法。使用此客户端，您可以向运行中的服务发送房间预订。

在代码文件 RoomReservation/RoomReservationClient/MainWindow.xaml.cs 中，OnReserveRoom 方法由按钮的 Click 事件调用。ReserveRoomAsync 使用服务代理调用。reservation 变量通过数据绑定从 UI 接收数据。

```
public partial class MainWindow : Window
{
    private RoomReservation reservation;
    public MainWindow()
    {
        InitializeComponent();
        reservation = new RoomReservation
        {
            StartTime = DateTime.Now,
            EndTime = DateTime.Now.AddHours(1)
        };
        this.DataContext = reservation;
    }
    private async void OnReserveRoom(object sender, RoutedEventArgs e)
    {
        var client = new RoomServiceClient();
        bool reserved = await client.ReserveRoomAsync(reservation);
        client.Close();
        if (reserved)
        {
            MessageBox.Show("reservation ok");
        }
    }
}
```

通过同时运行服务和客户端，将创建数据库，您可以向数据库添加房间预订。使用 RoomReservation 解决方案的设置，您可以配置多个启动项目，在本例中应为 RoomReservationClient 和 RoomReservationHost。

## 诊断

运行客户端和服务应用程序时，了解幕后发生的情况很有帮助。为此，WCF 使用只需配置的跟踪源。您可以使用服务配置编辑器配置跟踪，选择“诊断”，并启用“跟踪”和“消息日志记录”。将跟踪源的跟踪级别设置为“详细”可生成详细信息。此配置更改将向应用程序配置文件添加跟踪源和侦听器，如下所示：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <connectionStrings>
        <add
            name="RoomReservation" providerName="System.Data.SqlClient"
            connectionString="Server=(localdb)\v11.0;Database=RoomReservation;
            Trusted_Connection=true;Integrated Security=True;
            MultipleActiveResultSets=True" />
    </connectionStrings>
    <system.diagnostics>
        <sources>
            <source name="System.ServiceModel.MessageLogging*"
                switchValue="Verbose,ActivityTracing">
                <listeners>
                    <add type="System.Diagnostics.DefaultTraceListener" name="Default">
                      <filter type="" />
                    </add>
                    <add name="ServiceModelMessageLoggingListener">
                      <filter type="" />
                    </add>
                </listeners>
            <source propagateActivity="true" name="System.ServiceModel"
              switchValue="Warning,ActivityTracing">
              <listeners>
                <add type="System.Diagnostics.DefaultTraceListener" name="Default">
                  <filter type="" />
                </add>
                <add name="ServiceModelTraceListener">
                  <filter type="" />
                </add>
              </listeners>
            </source>
        </sources>
        <sharedListeners>
          <add initializeData="
            c:\code\wcf\roomreservationhost\app_messages.svclog"
            type="System.Diagnostics.XmlWriterTraceListener, System, Version=4.0.0.0,
            Culture=neutral, PublicKeyToken=b77a5c561934e089"
            name="ServiceModelMessageLoggingListener"
            filterType="" traceOutputOptions="DateTime, Timestamp, ProcessId, ThreadId">
            <filter type="" />
          </add>
          <add initializeData="
            c:\code\wcf\roomreservationhost\app_tracelog.svclog"
            type="System.Diagnostics.XmlWriterTraceListener, System, Version=4.0.0.0,
            Culture=neutral, PublicKeyToken=b77a5c561934e089"
            name="ServiceModelTraceListener"
            filterType="" traceOutputOptions="DateTime, Timestamp, ProcessId, ThreadId">
            <filter type="" />
          </add>
        </sharedListeners>
    </system.diagnostics>
    <startup>
      <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
    </startup>
    <system.serviceModel>
      <diagnostics
        messageLogging logEntireMessage="true" logMalformedMessages="true"
        logMessagesAtTransportLevel="true" />
        <endToEndTracing propagateActivity="true" activityTracing="true"
          messageFlowTracing="true" />
      </diagnostics>
    </system.serviceModel>
</configuration>
```

> **注意** WCF 类的实现使用名为 System.ServiceModel 和 System.ServiceModel.MessageLogging 的跟踪源来写入跟踪消息。有关跟踪以及配置跟踪源和侦听器的更多信息，可参阅第 20 章“诊断”。

启动应用程序后，使用详细跟踪设置时，跟踪文件会很快变大。要分析 XML 日志文件中的信息，.NET SDK 包含服务跟踪查看器工具 svctraceviewer.exe。示例 4-3 显示了输入了一些数据的客户端应用程序，图 4-3 显示了在选择跟踪和消息日志文件后 svctraceviewer.exe 的视图。基本照明是随消息一起发送的。如果将配置更改为使用 wsHttpBinding，您会看到许多与安全相关的消息。根据您的安全需求，可以选择其他配置选项。

![](img/9fdff676649c44eb6299d9627f96c2c3_1412_0.png)

图 4-8

![](img/9fdff676649c44eb6299d9627f96c2c3_1412_1.png)

图 4-9

以下部分将讨论 WCF 的详细信息和不同选项。

## 与客户端共享契约程序集

使用之前的 WPF 客户端应用程序时，是通过元数据创建代理类，使用 Visual Studio 添加服务引用。客户端也可以通过使用共享契约程序集来创建，如下所示。使用契约接口，ChannelFactory<TChannel> 类用于实例化连接到服务的通道。

ChannelFactory<TChannel> 类的构造函数接受绑定配置和终结点地址。绑定必须与服务主机定义的绑定兼容，EndpointAddress 类定义的地址引用运行中服务的 URI。CreateChannel 方法创建连接到服务的通道。然后，您可以调用服务的方法。

