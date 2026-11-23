

| 操作协议属性 | 描述 |
| :--- | :--- |
| IsOneWay | 设置 `IsOneWay` 属性后，客户端不会等待回复消息。单向操作的调用者在发送请求消息后无法直接检测失败。 |
| Name | 操作的默认名称是分配给操作协议的方法的名称。可以通过应用 `Name` 属性来更改操作的名称。 |
| ProtectionLevel | 使用 `ProtectionLevel` 属性，定义消息是应当签名还是加密并签名。 |

使用服务协议，还可以通过属性 `[DeliveryRequirements]` 定义服务对传输的要求。属性 `RequireOrderedDelivery` 定义发送的消息必须按相同顺序到达。使用属性 `QueuedDeliveryRequirements`，可以定义消息应以断开连接的模式发送，例如使用消息队列（第 47 章“消息队列”）。

## 消息协议

如果需要对 SOAP 消息进行完全控制，则使用消息协议。使用消息协议，可以指定消息的哪部分应进入 SOAP 标头，哪部分属于 SOAP 正文。以下示例显示了类 `ProcessPersonRequestMessage` 的消息协议。消息协议通过属性 `MessageContract` 指定。SOAP 消息的标头和正文分别通过属性 `MessageHeader` 和 `MessageBodyMember` 指定。通过指定 `Position` 属性，可以定义正文中元素的顺序。还可以为标头和正文字段指定保护级别。

```
[MessageContract]
public class ProcessPersonRequestMessage
{
    [MessageHeader]
    public int employeeId;

    [MessageBodyMember(Position=0)]
    public Person person;
}
```

类 `ProcessPersonRequestMessage` 与使用接口 `IProcessPerson` 定义的服务协议一起使用：

```
[ServiceContract]
public interface IProcessPerson
{
    [OperationContract]
    public PersonResponseMessage ProcessPerson(ProcessPersonRequestMessage message);
}
```

对 WCF 服务而言另一个重要的协议是故障协议。该协议将在下一节中与错误处理一起讨论。

## 故障协议

默认情况下，服务中发生的详细异常信息不会返回到客户端应用程序。出现此行为的原因是安全性。你不希望通过服务向第三方提供详细的异常信息。相反，应在服务上记录异常（可以使用跟踪和事件日志完成），并向调用方返回包含有用信息的错误。

可以通过引发 FaultException 来返回 SOAP 故障。引发 FaultException 会创建一个非类型化的 SOAP 故障。返回错误的首选方式是生成强类型化的 SOAP 故障。

强类型化 SOAP 故障应传递的信息通过数据协议定义，如 RoomReservationFault 类所示（代码文件 RoomReservation/RoomReservationContracts/RoomReservationFault.cs）：

```
[DataContract]
public class RoomReservationFault
{
    [DataMember]
    public string Message { get; set; }
}
```

SOAP 故障的类型必须通过将 FaultContractAttribute 与操作协议一起使用来定义：

```
[FaultContract(typeof(RoomReservationFault))]
[OperationContract]
bool ReserveRoom(RoomReservation roomReservation);
```

在实现中，会引发 FaultException<TDetail>。通过构造函数，可以分配一个新的 TDetail 对象（在示例中为 State）。此外，可以将 FaultReason 中的错误信息分配给构造函数。FaultReason 支持多种语言的错误信息。

```
FaultReason[] text = new FaultReasonText[2];
text[0] = new FaultReasonText("Sample Error", new CultureInfo("en"));
text[1] = new FaultReasonText("Beispiel Fehler", new CultureInfo("de"));
FaultReason reason = new FaultReason(text);
throw new FaultException<RoomReservationFault>(
    new RoomReservationFault() { Message = m }, reason);
```

在客户端应用程序中，可以捕获类型为 FaultException<RoomReservationFault> 的异常。异常原因由 Message 属性定义；通过 Detail 属性访问 RoomReservationFault：

```
try
{
    //...
}
catch (FaultException<RoomReservationFault> ex)
{
    Console.WriteLine(ex.Message);
    RoomReservationFault detail = ex.Detail;
    Console.WriteLine(detail.Message);
}
```

除了捕获强类型化的 SOAP 故障外，客户端应用程序还可以捕获 FaultException<TDetail> 的基类 FaultException 和 CommunicationException 的异常。通过捕获 CommunicationException，还可以捕获与 WCF 通信相关的其他异常。

> 注意 在开发期间，可以将异常返回到客户端。要启用异常传播，需要使用 serviceDebug 元素配置服务行为配置。serviceDebug 元素具有 IncludeExceptionDetailInFaults 属性，可将其设置为 true 以返回异常信息。

## 服务行为

服务实现可以使用属性 ServiceBehavior 进行标记，如类 RoomReservationService 所示：

```
[ServiceBehavior]
public class RoomReservationService : IRoomService
{
    public bool ReserveRoom(RoomReservation roomReservation)
    {
        // Implementation
    }
}
```

属性 ServiceBehavior 用于描述 WCF 服务提供的行为，以拦截代码以实现所需功能，如下表所示。

| 服务行为属性 | 描述 |
| :--- | :--- |
| TransactionAutoCompleteOnSessionClose | 当当前会话在无错误的情况下结束时，事务会自动提交。这与用于企业服务的 AutoComplete 属性类似。 |
| TransactionIsolationLevel | 要定义服务中事务的隔离级别，可以将属性 TransactionIsolationLevel 设置为 IsolationLevel 枚举的某个值。有关事务信息级别的信息，可阅读第 25 章“事务”。 |
| ReleaseServiceInstanceOnTransactionComplete | 事务完成时，服务实例会回收。 |
| AutomaticSessionShutdown | 如果客户端关闭连接时不应关闭会话，可以将属性 AutomaticSessionShutdown 设置为 false。默认情况下，会话会关闭。 |
| InstanceContextMode | 使用属性 InstanceContextMode，可以定义是使用有状态对象还是无状态对象。默认设置是 InstanceContextMode.PerCall，以在每次方法调用时创建新对象。其他可能的设置是 PerSession 和 Single。这两种设置都使用有状态对象。但是，使用 PerSession 时，每个客户端都会创建一个新对象。Single 使同一对象可供多个客户端共享。 |
| ConcurrencyMode | 因为有状态对象可被多个客户端（或单个客户端的多个线程）使用，因此必须注意此类对象类型的并发问题。如果属性 ConcurrencyMode 设置为 Multiple，则多个线程可以访问该对象，并且必须处理同步问题。如果将选项设置为 Single，则每次只有一个线程访问该对象。在这种情况下，无需执行同步；但是，客户端数量较多时可能会出现可扩展性问题。值 Reentrant 表示仅从调用返回的线程可能访问该对象。对于无状态对象，此设置没有意义，对象会在每次方法调用时实例化，因此不共享状态。 |
| UseSynchronizationContext | 使用 Windows Forms 和 WPF 时，控件的成员只能从创建线程调用。如果服务托管在 Windows 应用程序中，并且服务方法调用控件成员，请将 UseSynchronizationContext 设置为 true。这样，服务将在由 SynchronizationContext 定义的线程中运行。 |

