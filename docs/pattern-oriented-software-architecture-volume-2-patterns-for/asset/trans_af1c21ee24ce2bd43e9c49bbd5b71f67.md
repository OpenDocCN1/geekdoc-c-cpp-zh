

事件多路分解器可按其支持的语义类型进行区分，其中包括以下一种：

- **FIFO 多路分解。** 这种异步事件多路分解函数会等待与其完成事件队列关联的任何异步操作对应的完成事件。事件会按插入顺序从队列中移除。

The Win32 `GetQueuedCompletionStatus()` 函数允许事件驱动的主动式应用程序在完成端口上等待指定的应用程序时间量，以便发生任何完成事件。事件按 FIFO 顺序移除 [Soi98]。

- **选择性多路分解。** 这种异步事件多路分解函数会选择性地等待特定的完成事件子集，这些子集在调用函数时必须显式传递。

The POSIX `aio_suspend()` 函数 [POSIX95] 和 The Win32 `WaitForMultipleObjects()` 函数 [Soi98] 接收一个显式指定异步操作的数组参数。它们会挂起调用者，等待应用程序指定的时间量，直到至少一个异步操作完成。

完成事件队列和异步事件多路分解器通常是现有的操作系统机制，Proactor 模式实现者无需自行开发。

`GetQueuedCompletionStatus()`、`aio_suspend()` 和 `WaitForMultipleObjects()` 之间的主要区别在于，后两个函数可以通过数组参数选择性地等待指定的完成事件。反之，`GetQueuedCompletionStatus()` 仅等待其完成端口上排队的下一个完成事件。此外，POSIX `aio_*()` 函数只能多路分解异步 I/O 操作，例如 `aio_read()` 或 `aio_write()`，而 `GetQueuedCompletionStatus()` 和 `WaitForMultipleObjects()` 可以多路分解其他 Win32 异步操作，例如计时器和同步对象。

我们的 Web 服务器使用 Win32 完成端口作为完成事件队列，并使用 GetQueuedCompletionStatus() 函数作为其异步事件多路分解器：

```
BOOL GetQueuedCompletionStatus
(
    HANDLE CompletionPort,
    LPDWORD lpNumberOfBytesTransferred,
    LPDWORD lpCompletionKey,
    LPOVERLAPPED *lpOverlapped,
    DWORD dwMilliseconds
);
```

如实现活动 5.5（240）所示，我们的 proactor 实现的 handle_events() 方法使用此函数从指定的 CompletionPort 出队一个完成事件。传输的字节数作为“out”参数返回。lpOverlapped 参数指向原始异步操作传递的 ACT，例如实现活动 3.1（232）中所示的 Async_Stream::async_read() 方法中的 ReadFile() 调用。

如果端口上没有排队的完成事件结果，该函数会阻塞调用线程，等待与完成端口关联的异步操作完成。当 GetQueuedCompletionStatus() 函数能够出队一个完成事件结果，或 dwMilliseconds 超时过期时，该函数返回。

## 5.3 确定如何将完成事件多路分解到完成处理程序。

将完成事件多路分解到完成处理程序的一种高效且简洁的策略是使用异步完成令牌模式 [261]，如实现活动 3.1（232）中所述。在此策略中，当由发起者调用异步操作时，异步操作处理器会接收用于指导后续完成处理的信息。例如，可以传递一个句柄来标识特定的套接字端点和完成事件队列，并可以传递一个 ACT 来标识特定的完成处理程序。

当异步操作完成时，异步操作处理器会生成相应的完成事件，将其与 ACT 关联，并将更新后的完成事件插入到适当的完成事件队列中。在异步事件多路分解器从其完成事件队列中移除完成事件后，proactor 实现可以使用完成事件的 ACT 在常数 O(1) 时间内将其多路分解到指定的完成处理程序。

- 如实现活动 3.1（232）所示，当在 Async_Stream 上调用 async_read() 或 async_write() 方法时，它们分别创建一个新的 Async_Stream_Read_Result 或 Async_Stream_Write_Result ACT，并将其传递给相应的 Win32 异步操作。当此异步操作完成时，Windows NT 内核会将完成事件排队到原始异步操作调用期间传递的句柄所指定的完成端口上。proactor 使用 ACT 将完成事件多路分解到原始调用中指定的完成处理程序。

## 5.4 确定如何在指定的完成处理程序上分发钩子方法。

在 proactor 的 handle_events() 方法多路分解到完成处理程序后，它必须在完成处理程序上分发适当的钩子方法。执行此分发操作的一种高效策略是将适配器模式 [GoF95] 与异步完成令牌模式 [261] 相结合，如实现活动 3.1（232）末尾所示。

- Async_Stream_Read_Result 是一个适配器，其 complete() 方法可以在其 ACT 状态中缓存的完成处理程序上分发适当的钩子方法：

```
void Async_Stream_Read_Result::complete ()
{
    completion_handler ->handle_event
    (completion_handler ->get_handle (),
     READ_EVENT, *this);
}
```

请注意，handle_event() 分发钩子方法接收一个对调用它的 Async_Stream_Read_Result 对象的引用。这种双重分发交互 [GoF95] 允许完成处理程序访问异步操作结果，例如传输的字节数及其成功或失败状态。

## 5.5 定义具体的 proactor 实现。

proactor 接口持有指向具体 proactor 实现的指针，并将所有方法调用转发给它，如实现活动 4（235）所示。

我们的具体 proactor 实现重写了其从类 Proactor_Implementation 继承的纯虚方法：

```
class Win32_Proactor_Implementation :
    public Proactor_Implementation {
    public:
```

Win32_Proactor_Implementation 构造函数创建完成端口，并将其缓存在 completion_port_ 数据成员中：

```
Win32_Proactor_Implementation:: () {
    completion_port_ = CreateIoCompletionPort
        (INVALID_HANDLE, 0, 0, 0);
}
```

register_handle() 方法将 HANDLE 与完成端口关联：

```
void Win32_Proactor_Implementation::register_handle
    (HANDLE h) {
    CreateIoCompletionPort (h, completion_port_,0,0);
}
```

通过 HANDLE 调用的异步操作产生的所有后续完成事件都将由 Windows NT 操作系统插入到此 proactor 的完成端口中。

下一段代码片段展示了如何实现 handle_events() 方法：

```
void Win32_Proactor_Implementation::handle_events
    (Time_Value *wait_time = 0) {
    u_long num_bytes;
    OVERLAPPED *act;
}
```

此方法首先调用 GetQueuedCompletionStatus() 异步事件多路分解函数，从完成端口出队下一个完成事件：

```
BOOL status = GetQueuedCompletionStatus
    (completion_port_, &num_bytes,
    0, &act,
    wait_time == 0 ? 0 : wait_time->msec ());
```

当此函数返回时，从 Windows NT 操作系统接收到的 ACT 会被向下转换为 Async_Result *：

```
Async_Result *async_result =
    static_cast <Async_Result *> (act);
```

GetQueuedCompletionStatus() 返回的完成事件会更新 async_result 中的完成结果数据成员：

```
async_result->status (status);
if (!status)
    async_result->error (GetLastError ());
else
    async_result->bytes_transferred (num_bytes);
```

proactor 实现的 handle_events() 方法随后在 async_result 适配器上调用 complete() 方法：

```
async_result->complete ();
```

实现活动 5.4（240）说明了 Async_Stream_Read_Result 适配器中的 complete() 方法如何分发到具体完成处理程序的 handle_event() 钩子方法。

最后，proactor 删除 async_result 指针，该指针由异步操作接口方法动态分配，如实现活动 3.1（232）所示。

```
} delete async_result;
```

我们的 proactor 实现的私有部分缓存了其 Windows NT 完成端口的句柄：

```
private:
// Store a HANDLE to a Windows NT completion port.
HANDLE completion_port_;
```

- 6 确定应用程序中的 proactor 数量。许多应用程序可以仅使用一个 Proactor 模式实例来构建。在此情况下，proactor 可以使用单例模式 (GoF95) 实现，如实现活动 4（235）所示。这种设计有助于将事件多路分解和完成事件分发集中到应用程序的单个位置。

不过，在同一应用程序进程中同时运行多个 proactor 可能很有用。例如，不同的 proactor 可以与运行在不同优先级的线程相关联。这种设计为处理异步操作的完成处理程序提供了不同的服务质量级别。

请注意，在 proactor 实例中，完成处理程序仅按线程串行化。因此，多个线程中的多个完成处理程序可以并行运行。此配置可能

