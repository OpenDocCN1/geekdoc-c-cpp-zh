

在我们的网关示例中，我们定义了一个 Service_Handler 抽象基类，它继承自 Reactor 模式实现活动 1 中定义的 Event_Handler 类 [179]：

```
template <class IPC_STREAM>
//  @param IPC_STREAM is the type of concrete IPC data
//  transfer mechanism.
class Service_Handler : public Event_Handler {
public:
    typedef typename IPC_STREAM::PEER_ADDR Addr;

    // Pure virtual method (defined by a subclass).
    virtual void open () = 0;

    // Access method used by <Acceptor> and <Connector>.
    IPC_STREAM &peer () { return ipc_stream_; }

    // Return the address we are connected to.
    Addr &remote_addr () {
        return ipc_stream_.remote_addr ();
    }

    // Set the <handle> used by this <Service_Handler>.
    void set_handle (HANDLE handle) {
        return ipc_stream_.set_handle (handle);
    }

private:
    // Template 'placeholder' for a concrete IPC
    // mechanism wrapper facade, which encapsulates a
    // data-mode transport endpoint and transport handle.
    IPC_STREAM ipc_stream_;
};
```

这种设计允许 Reactor 调度服务处理器从类 Event_Handler 继承的事件处理方法。此外，Service_Handler 类定义了访问其 IPC 机制的方法，该机制通过参数化类型配置到类中。最后，此类包含一个激活钩子，接受器和连接器可以在建立连接后使用它来初始化 Service_Handler 对象。这个我们称作 open() 的纯虚方法，必须由具体服务处理器重写，以执行服务特定的初始化。

## 2.2 定义通用接受器接口。

接受器组件实现了被动建立连接以及创建和初始化具体服务处理器的通用策略，这些具体服务处理器通过这些连接与对等服务处理器交换数据。接受器还定义了一个初始化方法，应用程序可以调用该方法将其被动模式传输端点地址通告给网络上的其他应用程序。

通用接受器由应用层中的组件进行定制，如实现活动 3（311）所述，以使用指定的 IPC 机制代表特定服务处理器被动建立连接。为了支持这种定制，接受器实现可以使用两种通用策略：多态或参数化类型：

- 多态。在此策略中（如 Structure 部分所示），具体接受器通过从通用接受器派生子类来指定。接受器方法（我们称其为 accept()），负责接受来自远程客户端的连接请求，是一个模板方法 [GoF95]。它执行构成接受器被动连接建立和服务初始化逻辑的通用处理。

此过程各个步骤的行为委托给接受器接口中也声明的钩子方法 [Pree95]。这些钩子方法可以被具体接受器重写，以执行应用程序特定的策略，例如使用特定的具体 IPC 机制被动建立连接。由具体接受器创建的具体服务处理器可以通过工厂方法 [GoF95] 制造，该方法作为接受器 accept() 模板方法的步骤之一被调用。

- 参数化类型。此策略将用于被动连接建立的 IPC 机制封装在包装器外观（47）中，并通过参数化类型将其配置到接受器组件中。与上面概述的多态策略一样，接受器的 accept() 方法是一个模板方法 [GoF95]，其钩子方法委托给配置到接受器中的特定 IPC 机制。用于实例化具体接受器的具体服务处理器类型也可以作为模板参数提供给通用接受器。

使用参数化类型的一个优点是，它们允许与接受器关联的 IPC 连接机制和服务处理器被轻松高效地更改。这种灵活性简化了对具有不同 IPC 机制的平台支持接受器的连接建立代码。它还允许将相同的连接建立和服务初始化代码重用于不同类型的具体服务处理器。

### 继承和参数化类型有以下权衡：

- 参数化类型可能会带来额外的编译和链接时间开销，但通常会编译成更快的代码 [CarEI95]

- 继承可能会由于动态绑定的间接性而带来额外的运行时开销 [HLS97]，但通常编译和链接速度更快

不同的应用程序和应用服务有不同的需求，最好由其中一种策略来满足。

在我们的网关示例中，我们使用参数化类型将接受器与其指定的服务处理器以及用于被动建立连接的具体 IPC 机制进行配置。接受器从 Event_Handler 继承，以接收来自 reactor 单例的事件，该单例在本示例中扮演分发器的角色：

```
template <class SERVICE_HANDLER, class IPC_ACCEPTOR>
// The <SERVICE_HANDLER> is the type of concrete
// service handler created/activated when a
// connection request arrives.
// The <IPC_ACCEPTOR> provides the concrete IPC
// passive connection mechanism.
class Acceptor : public Event_Handler {
public:
typedef typename IPC_ACCEPTOR::PEER_ADDR Addr;
// Constructor initializes <local_addr> transport
// endpoint and register with the <Reactor>.
Acceptor (const Addr &local_addr, Reactor *r);
// Template method that creates, connects,
// and activates <SERVICE_HANDLER>'s.
virtual void accept ();
protected:
// Factory method hook for creation strategy.
virtual SERVICE_HANDLER *make_service_handler ();
// Hook method for connection strategy.
virtual void accept_service_handler
(SERVICE_HANDLER *);
// Hook method for activation strategy.
virtual void activate_service_handler
(SERVICE_HANDLER *);
// Hook method that returns the I/O <HANDLE>.
virtual HANDLE get_handle () const;

// Hook method invoked by <Reactor> when a
// connection request arrives.
virtual void handle_event (HANDLE, Event_Type);

private:
  // Template 'placeholder' for a concrete IPC
  // mechanism that establishes connections passively.
  IPC_ACCEPTOR peer_acceptor;
};
```

Acceptor 模板由 IPC_ACCEPTOR 和 SERVICE_HANDLER 的具体类型参数化。IPC_ACCEPTOR 是接受器用于被动建立由对等连接器发起的连接的具体 IPC 机制的占位符。SERVICE_HANDLER 是处理与其对等连接的服务处理器交换的数据的具体服务处理器的占位符。这两个具体类型均由应用层中的组件提供。

## 2.3 实现通用接受器方法。

应用程序通过调用接受器的初始化方法并传入指定传输地址（例如本地主机的 IP 名称和 TCP 端口号）的参数来初始化接受器。接受器使用此地址监听由对等连接器发起的连接。它将此地址转发到配置到通用接受器中的具体 IPC 连接机制，可以通过接受器的具体接受器子类或参数化类型来实现。然后，此 IPC 连接机制初始化接受器的被动模式传输端点，该端点将其地址通告给有兴趣连接到接受器的远程应用程序。

接受器的被动模式传输端点的行为由用于定制通用外观的具体 IPC 机制类型决定。此 IPC 机制通常通过包装器外观 [47] 访问，例如用于 Sockets [Ste98]、TLI [Rago93]、STREAM 管道 [PR90] 或 Win32 命名管道 [Ric97] 的 ACE 包装器外观 [Sch92]。

接受器的初始化方法还将自身注册到分发器。然后，此分发器执行回调到接受器的“双重分发” [GoF95]，以获取被动模式传输的句柄。

