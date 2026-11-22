

'initiator-ACT' 可以原样传递给共享完成处理程序的钩子方法。这个 initiator-ACT 允许具体完成处理程序在接收到异步操作的完成结果后控制其后续处理。

要共享具体完成处理程序，我们首先向 Async_Result 类添加一个 Initiator-ACT 数据成员和一对 set/get 方法：

```
class Async_Result : public OVERLAPPED {
private:
    const void *initiator_act_;
    // ...
public:
    // Set/get initiator's ACT.
    void initiator_act (const void *);
    const void *initiator_act ();
    // ...
};
```

接下来，我们修改 Async_Stream I/O 方法，将 initiator-ACT 与其现有的 ACT“搭便车”传递：

```
int Async_Stream::async_read (void *buf,
                                u_long n_bytes,
                                const void *initiator_act)
{
    u_long bytes_read;
    OVERLAPPED *act = new // Create the ACT.
        Async_Stream_Read_Result (completion_handler_);
    // Set <initiator_act> in existing ACT.
    act->initiator_act (initiator_act);
    ReadFile (handle_, buf, n_bytes, &bytes_read, act);
}
```

最后，我们可以通过 Async_Result 参数在具体事件处理程序的 handle_event() 方法中检索此 initiator-ACT：

```
virtual void handle_event
    (HANDLE, Event_Type event_type,
     const Async_Result &async_result) {
    const void *initiator_act =
        async_result.initiator_act ();
    // ...
}
```

handle_event() 方法可以使用此 initiator_act 来消除其后续处理的歧义。

## 异步操作处理器仿真

许多操作系统平台（包括传统的 UNIX 版本 [MBKQ96] 和 Java 虚拟机 (JVM)）都不向应用程序导出异步操作。然而，可以使用多种技术在这样的平台上仿真异步操作处理器。一种常见的解决方案是采用并发机制来执行操作而不阻塞发起者，例如 Active Object 模式 (369) 或某种线程模型。在实现多线程异步操作处理器时，必须处理三项活动：

- 操作调用。调用操作时，异步操作处理器必须首先将其关联的 ACT 存储在内部表中。这可以使用 Manager 模式 [Som97] 来实现。

- 异步操作执行。接下来，操作将在与调用发起者线程不同的控制线程中执行。一种策略是为每个操作生成一个线程。更具可扩展性的策略是让异步操作处理器使用 Active Object 模式 (369) 的线程池变体来维护一个线程池。该策略要求发起者线程在继续其他计算之前将操作请求入队。

随后，每个操作将被出队并在异步操作处理器内部的线程中执行。例如，要实现异步读取操作，内部线程可以在从套接字或文件句柄读取时阻塞。因此，操作对调用它们的发起者来说似乎是异步执行的，尽管这些操作在异步操作处理器内部的自己的控制线程中阻塞。

- 操作完成处理。当异步操作完成时，异步操作处理器生成一个完成事件，并将其与原始调用期间缓存的相应 ACT 关联。然后，它将更新后的完成事件入队到相应的完成事件队列中。

其他变体。Proactor 模式的几种变体与 Reactor 模式 (179) 的变体相似，例如集成定时器和 I/O 事件的多路分离，以及支持并发的具体完成处理程序。

## 已知用途

### Windows NT 中的完成端口

Windows NT 操作系统提供了高效实现 Proactor 模式的机制 [Sol98]。Windows NT 支持各种异步操作，例如超时、接受新的网络连接、读取和写入文件及套接字，以及通过套接字连接传输整个文件。因此，操作系统本身就是异步操作处理器。操作结果作为完成事件排队在 Windows NT 完成端口上，然后由应用程序提供的 proactor 出队并分发。

### POSIX AIO 异步 I/O 操作系列

在某些实时 POSIX 平台上，Proactor 模式由 aio_*() API 系列实现 [POSIX95]。这些操作系统功能与上面描述的 Windows NT 功能类似。一个区别是，UNIX 信号可用于实现抢先式异步 proactor，其中信号处理程序可以中断应用程序的控制线程。相比之下，Windows NT API 不是抢先式异步的，因为应用程序线程不会被中断。相反，异步完成例程会在明确定义的 Win32 函数点上被回调。

### ACE Proactor 框架

ADAPTIVE 通信环境 (ACE) [Sch97] 提供了一个可移植的面向对象 Proactor 框架，它封装了 Windows NT 上的重叠 I/O 和完成端口机制以及 POSIX 平台上的 aio_*() 异步 I/O API 系列。ACE 提供了一个抽象类 ACE_Proactor，它定义了各种 proactor 实现的通用接口，例如 ACE_Win32_Proactor 和 ACE_POSIX_Proactor。这些 proactor 实现可以使用不同的异步事件多路分离器创建，例如 GetQueuedCompletionStatus() 和 aio_suspend()，分别对应。

### 操作系统设备驱动程序中断处理机制

Proactor 模式常用于增强操作系统内核的结构，这些内核对由异步中断驱动的硬件设备调用 I/O 操作。例如，一个数据包可以从应用程序写入驻留在内核中的设备驱动程序，然后由驱动程序将其传递给异步传输数据的硬件设备。当设备完成传输时，它会生成一个硬件中断，通知设备驱动程序中的相应处理程序。然后设备驱动程序处理中断直到完成，如果应用程序中有更多数据可用，可能会启动另一个异步传输。

## 通过语音邮件发起电话呼叫

Proactor 模式的一个实际应用是：你有一位朋友目前不在电话旁，但她回家后会可靠地回电。因此，你在她的语音信箱上留言，请她回电给你。从 Proactor 模式的角度来看，你是一个发起者，在异步操作处理器——你朋友的语音信箱——上调用一个异步操作，以通知你朋友你打过电话。在等待朋友“回电”的同时，你可以做其他事情，例如重读 POSA2 中的章节。当你朋友听完语音信箱后（这对应于异步操作的完成），她扮演 proactor 角色并回电给你。在与她通话时，你是“处理”她“回调”的完成处理程序。

## 后果

Proactor 模式提供了多种好处：**关注点分离。** Proactor 模式将应用程序无关的异步机制与应用程序特定的功能解耦。应用程序无关的机制变成了可重用组件，它们知道如何多路分离与异步操作关联的完成事件，并分发由具体完成处理程序定义的适当回调方法。同样，具体完成处理程序中的应用程序特定功能知道如何执行特定类型的服务，例如 HTTP 处理。

**可移植性。** Proactor 模式通过允许其接口独立于执行事件多路分离的底层操作系统调用而被重用，从而提高了应用程序的可移植性。这些系统调用检测并报告可能在多个事件源上同时发生的事件。事件源可能包括 I/O 端口、定时器、同步对象、信号等。例如，在实时 POSIX 平台上，异步 I/O 函数由 aio_*() API 系列提供 [POSIX95]。

