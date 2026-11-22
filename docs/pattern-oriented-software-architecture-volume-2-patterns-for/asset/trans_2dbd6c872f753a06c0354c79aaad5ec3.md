

## 3.2 选择同步事件分离机制。

反应器实现会调用同步事件分离器，以等待反应器句柄集上出现一个或多个指示事件。当集合中的任何句柄处于“就绪”状态时，此调用将返回，这意味着可以在句柄上调用操作而不会阻塞应用程序进程。同步事件分离器以及句柄和句柄集通常是现有的操作系统机制，因此无需由反应器实现者开发。

- 对于我们的日志服务器，我们选择 select() 函数，它是一种同步事件分离器，允许事件驱动的反应式应用程序等待应用程序指定的时间量，以便在多个 I/O 句柄上发生各种类型的 I/O 事件：

```
int select (uint max_handle_plus_1,
    fd_set *read_fds, fd_set *write_fds,
    fd_set *except_fds, timeval *timeout);
```

select() 函数会检查分别在 read_fds、write_fds 和 except_fds 中传递地址的三个“文件描述符集”（fd_set）参数，以查看其中的句柄是否分别处于“可读”、“可写”或具有“异常条件”状态。总的来说，这三个文件描述符集参数中的句柄值共同构成了 Reactor 模式中参与的句柄集。

select() 函数可以在单次调用中向其调用者返回多个“就绪”句柄。但是，它不能由多个控制线程在同一句柄集上并发调用，因为当同一句柄子集上有 I/O 事件挂起时，操作系统会错误地通知多个调用 select() 的线程 [Ste98]。此外，当与大量句柄集合一起使用时，select() 的扩展性不佳 [BaMo98]。

某些操作系统上可用的另外两个同步事件分离器是 poll() 和 WaitForMultipleObjects() 函数。这两个函数与 select() 存在类似的扩展性问题。它们的可移植性也较差，因为它们分别仅可用于与 Win32 和 System V Release 4 UNIX 兼容的平台。Variants 部分描述了 WaitForMultipleObjects() 的一个独特功能，该功能允许由多个控制线程在同一句柄集上并发调用它。

### 3.3 实现分离表。

除了调用同步事件分离器以等待其句柄集上出现指示事件之外，反应器实现还维护一个分离表。此表是一个管理器 (Som97)，包含一组 <句柄, 事件处理器, 指示事件类型> 元组。每个句柄都作为一个“键”，反应器实现使用它将句柄与其分离表中的事件处理器关联起来。此表还存储每个事件处理器在其句柄上注册的指示事件类型，例如 CONNECT 和 READ。

分离表可以使用各种搜索策略实现，例如直接索引、线性搜索或动态哈希。如果句柄表示为连续整数范围（如 UNIX 平台上的情况），则直接索引最高效，因为分离表元组条目可以在常数 O(1) 时间内定位。

在 Win32 等句柄为非连续指针的平台上，直接索引不可行。因此，必须使用某种线性搜索或哈希来实现分离表。

- UNIX 中的 I/O 句柄是连续整数值，这使得我们的分离表可以实现为结构体的固定大小数组。在这种设计中，句柄值本身直接对分离表数组进行索引，以在常数时间内定位事件处理器或事件注册类型。以下类说明了这种将 HANDLES 映射到 Event_Handlers 和 Event_Types 的实现：

```cpp
class Demux_Table {
public:
  // Convert <Tuple> array to <fd_set>s.
  void convert_to_fd_sets (fd_set &read_fds,
                           fd_set &write_fds,
                           fd_set &except_fds);

struct Tuple {
  // Pointer to <Event_Handler> that processes
  // the indication events arriving on the handle.
  Event_Handler *event_handler_;

  // Bit-mask that tracks which types of indication
  // events <Event_Handler> is registered for.
  Event_Type event_type_;
};
```

```
// Table of <Tuple>s indexed by Handle values. The
// macro FD_SETSIZE is typically defined in the
// <sys/socket.h> system header file.
Tuple table_[FD_SETSIZE];
```

在此简单实现中，Demux_Table 的 table_ 由 UNIX I/O 句柄值索引，这些值是从 0 到 FD_SETSIZE-1 的无符号整数。当然，更可移植的解决方案应使用包装门面 (47) 封装 UNIX 特定的实现细节。

## 3.4 定义具体反应器实现。如实现活动 2 (189) 所示，反应器接口持有指向具体反应器实现的指针，并将所有方法调用转发给它。

我们的具体反应器实现使用 select() 作为其同步事件分离器，并使用 Demux_Table 类作为其分离表。它继承自 Reactor_Implementation 类并覆盖其纯虚方法：

```
class Select_Reactor_Implementation :
    public Reactor_Implementation {
public:
```

handle_events() 方法定义了进入我们 Select_Reactor_Implementation 的反应式事件循环的入口点：

```
void Select_Reactor_Implementation::handle_events
    (Time_Value *timeout = 0) {
```

此方法首先将 Demux_Table 元组转换为可传递给 select() 的 fd_set 句柄集：

```
fd_set read_fds, write_fds, except_fds;

demux_table.convert_to_fd_sets
    (read_fds, write_fds, except_fds);
```

接下来，调用 select() 以等待最多 timeout 时间量，直到句柄集上出现指示事件：

```
HANDLE max_handle = // Max value in <fd_set>s.
    int result = select
        (max_handle + 1,
        &read_fds, &write_fds, &except_fds,
        timeout);

    if (result == 0)
        throw /* handle error or timeout cases */;
```

最后，我们遍历句柄集，并向因指示事件发生而变为“就绪”的句柄对应的事件处理器分发钩子方法：

```
for (HANDLE h = 0; h <= max_handle; ++h) {
    // This check covers READ + ACCEPT_EVENTs
    // because they have the same enum value.
    if (FD_ISSET (read_fds, h))
        demux_table.table_[h].event_handler()->
            handle_event (h, READ_EVENT);
    // ... perform the same dispatching logic for
    // WRITE_EVENTs and EXCEPT_EVENTs ...
}
```

为求简洁，我们省略了反应器中其他方法的实现，例如用于注册和注销事件处理器的方法。

我们反应器类的私有部分维护事件处理器分离表：

```
private:
    // Demultiplexing table that maps <HANDLE>s to
    // <Event_Handler>s and <Event_Type>s.
    Demux_Table demux_table_;
};
```

请注意，此实现仅适用于将 I/O 句柄实现为连续无符号整数的操作系统平台，例如 UNIX。因此，在句柄为非连续指针的平台（例如 Win32）上实现此模式，需要一个额外的数据结构来跟踪哪些句柄正在使用中。

- 4 确定应用程序所需的反应器数量。许多模式可以使用 Reactor 模式的单个实例来构建。在这种情况下，反应器可以使用 Singleton 模式 [GoF95] 实现，如实现活动 2 (189) 所示。此模式对于在应用程序内的单个反应器实例中集中事件分离和分发很有用。

但是，某些操作系统限制了在单个控制线程中可以等待的句柄数量。例如，Win32 允许 WaitForMultipleObjects() 在单个线程中最多等待 64 个句柄。在这种情况下，为了开发可扩展的应用程序，可能需要创建多个线程，每个线程运行其自己的 Reactor 模式实例。

