

```
// Hook method that returns the I/O <HANDLE>.
virtual HANDLE get_handle () const = 0;
protected:
// Virtual destructor is protected to ensure
// dynamic allocation.
virtual ~Event_Handler ();
};
```

单方法分发接口策略使得在不更改类接口的情况下支持新类型的指示事件成为可能。然而，该策略鼓励在具体事件处理程序的 handle_event () 方法实现中使用 C++ switch 和 if 语句来处理特定事件，这会降低其可扩展性。

- 多方法分发接口策略。定义 Event_Handler 分发接口的另一种策略是为每种类型的事件创建单独的钩子方法，例如输入事件、输出事件或超时事件。与单方法分发接口相比，该策略可能更具可扩展性，因为分多路复用是由 reactor 实现执行的，而不是由具体事件处理程序的 handle_event () 方法实现执行的。

- 以下 C++ 抽象基类说明了多方法接口：

```
class Event_Handler {
public:
// Hook methods dispatched by a <Reactor> to handle
// particular types of events.
virtual void handle_input (HANDLE handle) = 0;
virtual void handle_output (HANDLE handle) = 0;
virtual void handle_timeout (const Time_Value &) = 0;
virtual void handle_close (Event_Type et = ...);
// Hook method that returns the I/O <HANDLE>.
virtual HANDLE get_handle () const = 0;
};
```

多方法分发接口策略使得可以有选择地重写基类中的方法，从而避免在钩子方法实现中通过 switch 或 if 语句进行额外的分多路复用。然而，该策略要求模式实现者预先预料事件处理程序方法。上面 Event_Handler 分发接口中的各种 handle_* () 方法是专为 `select()` 函数支持的 I/O 和超时指示事件量身定制的。该函数不包含所有类型的指示事件，例如可以通过 Win32 `WaitForMultipleObjects()` 函数 [SchS95] 处理的同步事件。

单方法和多方法分发接口策略都是钩子方法 [Free95] 和模板方法 [GoF95] 模式的实现。其意图是提供定义明确的钩子，这些钩子可以由应用程序特化，并由较低级别的分发代码回调。这允许应用程序员使用继承和多态性定义具体事件处理程序。

- 2 定义 reactor 接口。reactor 接口由应用程序用于注册或移除事件处理程序及其关联的句柄，以及调用应用程序的事件循环。reactor 接口通常通过单例 [GoF95] 访问，因为每个应用程序进程通常一个 reactor 就足够了。

为了保护应用程序免受复杂且不可移植的操作系统平台分多路复用和分发机制的影响，Reactor 模式可以使用桥接模式 [GoF95]。reactor 接口对应于桥接模式中的抽象参与者，而特定于平台的 reactor 实例在内部通过指针访问，符合桥接模式中的实现层次结构。

我们日志服务器中的 reactor 接口定义了用于注册和移除事件处理程序以及响应式运行应用程序事件循环的抽象：

```
class Reactor {
public:
  // Methods that register and remove <Event_Handler>s
  // of particular <Event_Type>s on a <HANDLE>.
  virtual void register_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void register_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void remove_handler
    (Event_Handler *eh, Event_Type et) = 0;

  virtual void remove_handler
    (HANDLE h, Event_Type et) = 0;

  // Entry point into the reactive event loop. The
  // <timeout> can bound time waiting for events.
  void handle_events (Time_Value *timeout = 0);

  // Define a singleton access point.
  static Reactor *instance ();
private:
  // Use the Bridge pattern to hold a pointer to
  // the <the_Reactor_Implementation>.
  Reactor_Implementation *reactor_impl_;
};
```

典型的 reactor 接口还定义了一对重载方法，我们称之为 register_handler ()，允许应用程序在运行时将处理程序和事件处理程序注册到实现活动 3.3 (193) 中描述的 reactor 内部分多路复用表。通常，注册事件处理程序的方法可以使用以下一种或两种签名来定义：

- 两个参数。在此设计中，一个参数标识事件处理程序，另一个参数指示事件处理程序已注册以处理的指示事件类型。该方法的实现使用“双重分发” [GoF95]，通过回调到事件处理程序方法 get_handle () 来获取句柄。此设计的优点是“不正确”的句柄不会意外地与事件处理程序关联。

以下代码片段说明了如何在 reactor_handler () 实现中使用双重分发：

```
void Select_Reactor_Implementation::register_handler
    (Event_Handler *event_handler,
     Event_Type event_type)
{
    // Double-dispatch to obtain the <HANDLE>.
    HANDLE handle = event_handler->get_handle ();
    // ...
}
```

- 三个参数。在此设计中，第三个参数用于显式传递句柄。虽然此设计可能比两个参数的签名更容易出错，但它允许应用程序将同一事件处理程序注册到多个句柄，这可能有助于节省内存。

两种类型的注册方法都将其参数存储到句柄指示的相应分多路复用表中。

reactor 接口还定义了另外两个重载方法，我们称之为 remove_handler ()，可用于从 reactor 中移除事件处理程序。例如，应用程序可能不再希望处理特定句柄上的一个或多个类型的指示事件。这些方法从 reactor 的内部分多路复用表中移除事件处理程序，使其不再注册任何类型的指示事件。移除事件处理程序的方法的签名可以以与事件处理程序注册方法相同的方式传递句柄或事件处理程序。

reactor 接口还定义了其主入口方法，我们称之为 handle_events()，应用程序可以使用该方法运行其响应式事件循环。该方法调用同步事件分多路复用器，以等待其句柄集上发生指示事件。应用程序可以使用 timeout 参数来限制等待指示事件所花费的时间，以便如果事件永远不会到达，应用程序不会无限期阻塞。

当句柄集上发生一个或多个指示事件时，同步事件分多路复用器函数返回。此时，handle_events() 方法通过分多路复用到当前就绪的每个句柄关联的事件处理程序来“响应”。然后它分发处理程序的钩子方法来处理事件。

- 3 实现 reactor 接口。四个子活动有助于实现实现活动 2 (189) 中定义的 reactor 接口：

- 3.1 开发 reactor 实现层次结构。实现活动 2 (189) 中说明的 reactor 接口抽象将其所有分多路复用和分发处理委托给 reactor 实现，后者在桥接模式 [GoF95] 中扮演实现层次结构的角色。此设计使得可以透明地实现和配置多种类型的 reactor。例如，可以使用不同类型的同步事件分多路复用器（如 select() [Ste98]、poll() [Rago93] 或 WaitForMultipleObjects() [Sol98]）创建具体的 reactor 实现，每个都提供实现活动 3.2 (192) 中描述的功能和限制。

在我们的示例中，reactor 实现层次结构的基类由类 Reactor_Implementation 定义。我们在此处省略其声明，因为该类的接口基本上与实现活动 2 (189) 中的 Reactor 接口相同。主要区别在于其方法是纯虚函数，因为它构成了具体 reactor 实现层次结构的基础。

