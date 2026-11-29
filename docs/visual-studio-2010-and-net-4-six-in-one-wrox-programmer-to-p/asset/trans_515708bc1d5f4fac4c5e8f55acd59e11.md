

## 事务处理活动

现代工作流应用程序的关键成功因素之一是能够管理长时间运行的事务。长时间运行的事务是指无法使用数据库管理系统通常实现的 begin-commit-rollback 模式，也无法使用分布式系统使用的两阶段提交模式的事务。这些模式可能无法应用的原因有很多，最常见的是参与事务的一方（或多方）不支持之前描述的两种模式中的任何一种。

WF 4.0 使用名为补偿事务的事务模型。该模型不保证原子性（即，你的事务要么完全执行，要么回滚到起点，仿佛什么都没发生过）。相反，它规定事务要么完全完成（提交），要么在无法完全提交的情况下，对更改进行补偿。

常见的例子是，当你注册会议并分别预订机票和酒店时。如果一切正常，所有费用都会从你的信用卡账户中扣除。如果会议取消，你的注册费将被退还，在许多情况下，其他费用也会退回到你的账户。但是，如果你购买带有特殊条件的机票，或者在入住日期太近时取消酒店，一部分费用会作为取消费被扣留。在这种情况下，你的原始事务不会回滚——你拿不回所有的钱，只能拿回一部分。你得到了补偿，尽管只是部分补偿。

### 表 11-8: 事务处理活动

| 活动 | 说明 |
|---|---|
| CompensableActivity | 此活动是 WF 4.0 中的核心补偿活动。任何可能需要补偿的工作活动都放置在 CompensableActivity 的 Body 中。它还允许开发人员可选地指定补偿和确认活动，以便在发生错误或 Body 成功完成时安排适当的业务逻辑。CompensableActivity 的补偿和确认是通过使用 CompensableActivity 返回的 CompensationToken 来调用的。如果 Body 活动在完成之前被取消，则执行 CancellationHandler 活动。当后续工作流活动失败且工作流中止时，会执行 CompensationHandler 活动，并且如果 Body 活动已完成，则用于撤销 Body 活动的工作。当活动已确认时，会执行 ConfirmationHandler 活动。默认情况下，当工作流实例完成时，确认会自动发生。 |
| CancellationScope | 此活动将取消逻辑与主执行路径关联。可能需要取消的工作放置在 CancellationScope 的 Body 中。CancellationHandler 属性包含在取消事件中执行的活动。 |
| Compensate | 此活动可用于显式调用 CompensableActivity 的补偿处理程序。当指定 Target 属性时，Compensate 活动会显式调用目标 CompensateActivity 的补偿处理程序。当未指定 Target 时，Compensate 活动会按成功完成的逆序，为任何子 CompensableActivity 活动调用默认补偿。 |
| Confirm | 此活动可用于显式调用 CompensableActivity 的确认处理程序。当指定 Target 属性时，Confirm 活动会显式调用目标 CompensableActivity 的确认处理程序。当未指定 Target 时，Confirm 活动会按成功完成的逆序，为任何子 CompensableActivity 活动执行默认确认。 |

本章稍后，你将通过一个示例了解 WF 4.0 使用的补偿事务模型的更多信息。

## 集合处理活动

WF 4.0 提供了一些预定义活动，使你能够在工作流中操作集合。你可以声明集合参数和变量，如以下声明所示：

```
Variable<ICollection<Customer>> customerList =
    new Variable<ICollection<Customer>>();
// ...
InArgument<ICollection<Order>> Orders { get; set; }
```

有几个原语活动允许你处理集合。它们都有一个类型参数，用于定义集合中元素的类型，还有一个 Collection 属性，其中包含对作为操作对象的集合对象或变量的引用。Item 属性（如果操作有此参数）指定操作使用的集合项。

表 11-9 总结了这些集合处理活动。

| 活动 | 说明 |
|---|---|
| AddToCollection<T> | 将项添加到指定的集合中。 |
| ClearCollection<T> | 清除指定集合中的所有项。 |
| ExistsInCollection<T> | 指示给定项是否存在于给定集合中。如果项在集合中，则其 Result 属性为 true；否则为 false。 |
| RemoveFromCollection<T> | 从指定集合中移除项。如果项已从集合中移除（因为它存在于集合中），则其 Result 属性为 true；否则为 false。 |

### 消息传递活动

大多数工作流涉及在工作流中拥有明确定义角色的不同人员和系统。通常，整个业务工作流（业务流程）在技术上被划分为组成整个流程的较小工作流。例如，从你的角度来看，从网上商店订购书籍的整个过程是一个业务工作流，在你收到书时完成。从网上商店的角度来看，此过程必须划分为较小的工作流（下订单、安排发货、收款、交付等等，并且通常还涉及第三方服务提供商。

当你创建分布式工作流（无论是简单还是复杂的）时，这些工作流必须进行通信。在许多情况下，工作流构建在非同构的后端系统（ERP、CRM、库存、企业目录等）之上，这些系统为业务流程提供服务。WF 4.0 提供了比 WF 3.5 更复杂的工作流间通信和访问外部服务模型。它与 Windows Communication Foundation (WCF) 无缝集成，并提供了比 WF 3.5 更多的活动。

表 11-10 总结了 WF 4.0 的内置消息传递活动。

| 活动 | 说明 |
|---|---|
| Send | 此活动将消息发送到服务。它有大约十几个属性来设置要发送的消息，包括 Content、EndPointAddress、ServiceContractName、OperationName 和许多其他属性。 |
| Receive | 此活动接收消息。消息到达后，可以通过 Content 属性访问它。 |
| SendReply | 此活动作为服务端请求/响应消息交换模式的一部分发送回复消息。 |
| ReceiveReply | 此活动作为请求/响应消息交换模式的一部分接收消息。 |
| CorrelationScope | 此活动为子消息传递活动提供隐式消息相关性管理服务。通过 CorrelationHandle 实例，诸如请求及其相关响应之类的消息可以相关联。例如，当 CorrelationScope 包含 Send 和 ReceiveReply 活动时，工作流将响应消息与正确的工作流实例相关联。 |
| InitializeCorrelation | 此活动在不发送或接收消息的情况下初始化相关性。通常，通过发送或接收消息来初始化相关性。如果必须在发送或接收消息之前初始化相关性，可以使用此活动来初始化相关性。 |
| TransactedReceiveScope | 此活动使你能够将事务流入工作流或调度器创建的服务器端事务。在 WF 3.5 中这是不可能的。你可以在客户端上有事务，也可以在服务器上有事务，但它们无法协作。借助 TransactedReceiveScope 活动，WF 4.0 提供了一个出色的解决方案。 |

> 在工作流中使用消息传递需要深入了解消息传递模式和 WCF。本章深入探讨此主题绝对超出范围。在本章中，你将找到一个演示 WorkflowServiceHost 类的示例，其中将使用一些消息传递活动。
>
> Microsoft 已发布许多示例来演示 WF 4.0 中的消息传递。你可以从 http://www.microsoft.com/downloads/details.aspx?FamilyID=35ec8682-d5fd-4bc3-a5la-d8ad115a8792&displaylang=en 下载这些示例，也可以在 MSDN 上搜索 "WCF WF Samples .NET 4"。

到目前为止所讨论的大多数活动都包含在 System.Activities 和 System.Activities.Statements 命名空间中，而消息传递活动是在 System.ServiceModel.Activities 命名空间中声明的。

