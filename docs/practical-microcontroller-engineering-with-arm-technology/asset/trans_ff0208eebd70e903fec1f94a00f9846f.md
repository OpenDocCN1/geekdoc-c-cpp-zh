

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void CANInit( uint32_t ui32Base) | ui32Base 是 CAN 控制器的基地址。 | 复位后初始化 CAN 控制器。复位后，CAN 控制器处于禁用状态。但是，用于消息对象的内存可能包含未定义的值，必须在首次启用 CAN 控制器之前清除。 |
| void CANBitTimingSet( uint32_t ui32Base, CANBitClkParms *psClkParms) | ui32Base 是 CAN 控制器的基地址。psClkParms 指向包含时钟时序参数的结构体。 | 配置 CAN 总线位时序的各种时序参数。有关更多详细信息，请参阅第 10.2.5.6.1 节和表 10.11 中的 tCANBitClkParms 结构体。 |
| uint32_t CANBitRateSet( uint32_t ui32Base, uint32_t ui32SourceClock, uint32_t ui32BitRate) | ui32Base 是 CAN 控制器的基地址。ui32SourceClock 是设备的系统时钟（Hz）。ui32BitRate 是所需的位速率。 | 基于 ui32SourceClock 参数，为 ui32BitRate 参数中传递的位速率设置 CAN 位时序。由于 CAN 时钟基于系统时钟，系统时钟应作为源时钟速率，可以通过调用 SysCtlClockGet() 或使用特定的 Hz 值来实现。 |
| void CANEnable( uint32_t ui32Base) | ui32Base 是要启用的 CAN 控制器的基地址。 | 启用 CAN 控制器以进行消息处理。启用后，控制器会自动传输任何挂起的帧，并处理任何接收到的帧。可以通过调用 CANDisable() 停止控制器。在调用 CANEnable() 之前，应已调用 CANInit() 初始化控制器，并且 CAN 总线位时序应通过调用 CANBitTimingEnable() 启用。 |
| void CANDisable( uint32_t ui32Base) | ui32Base 是要禁用的 CAN 控制器的基地址。 | 禁用 CAN 控制器以进行消息处理。禁用后，控制器不再自动处理 CAN 总线上的数据。 |

表 10.13 显示了带有参数的这些函数。
需要注意的是，如果涉及任何 CAN 模块中断，例如错误和状态中断、发送或接收中断，则必须在 CAN 模块启用之前执行这些中断的配置和设置过程。

## 10.2.8.3 CAN 模块消息设置和处理函数

在任何消息对象可通过 CAN 总线发送或接收之前，必须对其进行设置和配置，使其成为具有合适帧和结构的适当消息对象。要配置消息对象以执行任何操作，应用程序必须首先使用 API 函数 CANMessageSet() 设置 32 个消息对象中的一个。此函数用于配置消息对象以发送数据，或配置消息对象以接收数据。每个消息对象都可以配置为在 CAN 消息的发送或接收时生成中断。

当从 CAN 总线接收数据时，应用程序可以使用 CANMessageGet() API 函数读取接收到的消息。此函数也可用于读取已配置的消息对象，以便在更改消息对象配置之前填充消息结构。使用此函数读取消息对象还会清除消息对象上的任何挂起中断。

一旦使用 CANMessageSet() 配置了消息对象，该消息对象即已分配，并将继续执行其编程功能，除非通过调用函数 CANMessageClear() 将其释放。应用程序无需在用新配置设置消息对象之前将其清除，因为每次调用 CANMessageSet() 函数时，它都会覆盖任何先前编程的配置。

表 10.14 显示了带有参数的这些函数。

### 表 10.14. CAN 模块消息设置和处理函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| `void CANMessageSet( uint32_t ui32Base, uint32_t ui32ObjID, tCANMsgObject *pMsgObject, tMsgObjType eMsgType )` | `ui32Base` 是 CAN 控制器的基地址。`ui32ObjID` 是要配置的对象编号（1-32）。`pMsgObject` 是指向包含消息对象设置的结构体的指针。`eMsgType` 指示此对象的消息类型 | 在 CAN 控制器中配置一个消息对象。`eMsgType` 必须设置为以下值之一：MSG_OBJ_TYPE_TX - CAN 发送消息对象 MSG_OBJ_TYPE_TX_REMOTE - CAN 发送远程请求消息对象 MSG_OBJ_TYPE_RX - CAN 接收消息对象 MSG_OBJ_TYPE_RX_REMOTE - CAN 接收远程请求消息对象 MSG_OBJ_TYPE_TXREMOTE - CAN 远程帧接收远程，然后发送消息对象。由 `pMsgObject` 指向的消息对象必须由调用者初始化。`ui32MsgID` - 包含消息 ID。ID 为 29 位。`ui32MsgIDMask` - 来自 `ui32MsgID` 的位掩码，必须匹配才能启用过滤。`ui32Flags` - 设置 MSG_OBJ_TX_INT_ENABLE 标志以启用发送中断。设置 MSG_OBJ_RX_INT_ENABLE 标志以启用接收中断。设置 MSG_OBJ_USE_ID_FILTER 标志以基于 `ui32MsgIDMask` 指定的标识符掩码启用过滤。`ui32MsgLen` - 消息数据中的字节数。除非正在传输发送帧，否则忽略此参数。`pMsgData` - 指向包含最多 8 字节数据的缓冲区，用于数据帧。 |
| `void CANMessageClear( uint32_t ui32Base, uint32_t ui32ObjID )` | `ui32Base` 是 CAN 控制器的基地址。`ui32ObjID` 是要禁用的消息对象编号（1-32）。 | 释放指定的消息对象。一旦消息对象被释放，它将不再自动发送或接收消息，也不会生成中断。 |
| `void CANMessageGet( uint32_t ui32Base, uint32_t ui32ObjID, tCANMsgObject *pMsgObject, boolean bClearPendingInt )` | `ui32Base` 是 CAN 控制器的基地址。`ui32ObjID` 是要读取的对象编号（1-32）。`pMsgObject` 是指向包含消息对象字段的结构体的指针。`bClearPendingInt` 指示是否应清除关联的中断。 | 读取 CAN 控制器中 32 个消息对象之一的内容，并将其返回给调用者。返回的数据存储在由 `pMsgObject` 指向的调用者提供的结构体的字段中。除了消息对象字段外，还包含一些控制和状态信息。使用 CANMessageGet() 时，CAN 消息的所有相同标志都以与使用 CANMessageSet() 函数时相同的方式填充，但有以下例外：`MSG_OBJ_RX_INT_ENABLE` 标志被忽略。`MSG_OBJ_TX_INT_ENABLE` 标志表明自上次读取以来此数据是新的。`MSG_OBJ_DATA_LOST` 表示在此消息对象上至少接收了一条消息，且在被覆盖之前未由主机读取。 |

## 10.2.8.4 CAN 模块中断配置和处理函数

CAN 控制器可在多种条件下生成中断：

- 当任何消息对象发送消息时。
- 当任何消息对象接收消息时。
- 在警告条件下，例如错误计数器达到限制或发生各种总线错误时。
- 在控制器状态错误条件下，例如进入 Bus-Off 状态时。

必须安装中断处理程序才能处理 CAN 中断。如果需要动态中断配置，则必须先使用 CANIntRegister() 注册中断处理程序，然后才能使用。此函数将向量放置在基于 RAM 的向量表中。还必须使用 IntEnable() 函数在主机处理器主中断控制器上启用中断。CAN 模块中断使用 CANIntEnable() 函数启用。

一旦启用 CAN 中断，每当触发 CAN 中断时，就会调用处理程序。处理程序可以通过使用 CANIntStatus() 函数确定哪个条件导致了中断。

发生中断时，可能有多个条件处于挂起状态，因此处理程序必须设计为在退出前处理所有挂起的中断条件。在退出处理程序之前，必须清除每个中断条件。有两种方法可以做到这一点。CANIntClear() 函数清除特定的中断条件，而无需处理程序执行进一步操作。但是，处理程序也可以通过执行某些操作来清除条件。如果中断是状态中断，可以通过使用 CANStatusGet() 读取状态寄存器来清除中断。如果中断是由消息对象之一引起的，则可以通过使用 CANMessageGet() 读取消息对象或调用 CANIntClear() 函数来清除。

有几个状态寄存器可用于帮助应用程序管理控制器。可以使用 CANStatusGet() 函数读取不同的状态寄存器。有一个控制器状态寄存器提供常规状态信息，例如错误或警告条件。还有几个状态寄存器使用状态的 32 位映射提供关于所有消息对象的信息，每个位代表一个消息对象。

## 10.2.9 CAN 模块实现示例项目

构建真实的 CAN 模块应用程序项目需要一些硬件配置和准备，例如 CAN 总线配置和接口转换。这些包括所有消息位之间 TTL/CMOS 电平与传输电平之间的转换，以及通过指定连接器进行的硬件连接。MCP2551 CAN 高速收发器是这些转换的不错选择，9 针 D-sub 型公连接器是连接器的不错选择。

一般实现是使用两个 TM4C123GXL 评估板（EVB）作为两个 CAN 控制器，通过安装在两个评估板上的两个 CAN 模块传输和接收消息对象。一个 EVB 作为 CAN 主控工作，并使用 PF3 和 PF0 作为 CAN0TX 和 CAN0RX 信号线来传输消息对象，和

