

## Variants

### 多角色

If an active object implements multiple roles, each used by particular types of client, a separate proxy can be introduced for each role. By using the Extension Interface pattern [141], clients can obtain the proxies they need. This design helps separate concerns because a client only sees the particular methods of an active object it needs for its own operation, which further simplifies an active object’s evolution. For example, new services can be added to the active object by providing new extension interface proxies without changing existing ones. Clients that do not need access to the new services are unaffected by the extension and need not even be recompiled.

如果活动对象实现多个角色，每个角色由特定类型的客户端使用，可以为每个角色引入一个单独的代理。通过使用扩展接口模式 [141]，客户端可以获取所需的代理。这种设计有助于关注点分离，因为客户端只能看到活动对象中其自身操作所需的特定方法，这进一步简化了活动对象的演进。例如，可以通过提供新的扩展接口代理来向活动对象添加新服务，而无需更改现有代理。不需要访问新服务的客户端不受扩展的影响，甚至不需要重新编译。

### 集成调度器

To reduce the number of components needed to implement the Active Object pattern, the roles of the proxy and servant can be integrated into its scheduler component. Likewise, the transformation of a method call on a proxy into a method request can also be integrated into the scheduler. However, servants still execute in a different thread than proxies.

为了减少实现活动对象模式所需的组件数量，代理和仆从的角色可以集成到其调度器组件中。同样，将代理上的方法调用转换为方法请求也可以集成到调度器中。但是，仆从仍然在与代理不同的线程中执行。

- Here is an implementation of the message queue using an integrated scheduler:

- 以下是使用集成调度器的消息队列实现：

```
class MQ_Scheduler {
public:
    MQ_Scheduler (size_t size)
    : servant_ (size), act_list_ (size) { }
    // ... other constructors/destructors, etc.
    void put (const Message m) {
        Method_Request *mr = new Put (&servant_, m);
        act_list_.insert (mr);
    }
    Message_Future get () {
        Message_Future result;
        Method_Request *mr = new Get (&servant_, result);
        act_list_.insert (mr);
        return result;
    }
    // Other methods ...
private:
    MQ_Servant servant_;
    Activation_List act_list_;
}; // ...
```

By centralizing the point at which method requests are generated, the Active Object pattern implementation can be simplified because it has fewer components. The drawback, of course, is that a scheduler must know the type of the servant and proxy, which makes it hard to reuse the same scheduler for different types of active objects.

通过集中生成方法请求的点，活动对象模式的实现可以简化，因为它的组件更少。当然，缺点是调度器必须知道仆从和代理的类型，这使得很难为不同类型的活动对象重用同一个调度器。

### 消息传递

A further refinement of the integrated scheduler variant is to remove the proxy and servant altogether and use direct message passing between the client thread and the active object's scheduler thread.

集成调度器变体的进一步改进是完全删除代理和仆从，并使用客户端线程与活动对象调度器线程之间的直接消息传递。

For example, consider the following scheduler implementation:

例如，考虑以下调度器实现：

```
class Scheduler {
public:
  Scheduler (size_t size): act_list_ (size) { }
  // ... other constructors/destructors, etc.
  void insert (Message_Request *message_request) {
    act_list_.insert (message_request);
  }
  virtual void dispatch () {
    for (;;) {
      Message_Request *mr;
      // Block waiting for next request to arrive.
      act_list_.remove (mr);
      // Process the message request <mr>...
    }
  }
  // ...
private:
  Activation_List act_list_;
  // ...
};
```

In this variant, there is no proxy, so clients create an appropriate type of message request directly and call insert() themselves, which enqueues the request into the activation list. Likewise, there is no servant, so the dispatch() method running in a scheduler's thread simply dequeues the next message request and processes the request according to its type.

在此变体中，没有代理，因此客户端直接创建适当类型的消息请求并自行调用 insert()，这将请求入队到激活列表中。同样，没有仆从，因此在调度器线程中运行的 dispatch() 方法只是出队下一个消息请求并根据其类型处理请求。

In general, it is easier to develop a message-passing mechanism than it is to develop an active object because there are fewer components. Message passing can be more tedious and error-prone, however, because application developers, not active object developers, must program the proxy and servant logic. As a result, message passing implementations are less type-safe than active object implementations because their interfaces are implicit rather than explicit. In addition, it is harder for application developers to distribute clients and servers via message passing because there is no proxy to encapsulate the marshalling and demarshalling of data.

一般来说，开发消息传递机制比开发活动对象更容易，因为组件更少。然而，消息传递可能更加繁琐且容易出错，因为应用程序开发人员，而非活动对象开发人员，必须编程代理和仆从逻辑。因此，消息传递实现不如活动对象实现类型安全，因为它们的接口是隐式的而非显式的。此外，应用程序开发人员通过消息传递分发客户端和服务器也更加困难，因为没有代理来封装数据的封送和反封送。

### 多态未来 [LK95]

A polymorphic future allows parameterization of the eventual result type represented by the future and enforces the necessary synchronization. In particular, a polymorphic future describes a typed future that client threads can use to retrieve a method request's result. Whether a client blocks on a future depends on whether or not a result has been computed.

多态未来允许参数化未来所代表的最终结果类型，并强制执行必要的同步。特别是，多态未来描述了客户端线程可用于检索方法请求结果的类型化未来。客户端是否在未来上阻塞取决于是否已计算出结果。

- The following class is a polymorphic future template for C++:

- 以下类是 C++ 的多态未来模板：

```
template <class TYPE>
class Future {
  // This class can be used to return results from
  // two-way asynchronous method invocations.

public:
  // Constructor and copy constructor that binds <this>
  // and <r> to the same <Future> representation.
  Future ();
  Future (const Future<TYPE> &r);

  // Destructor.
  ~Future ();

  // Assignment operator that binds <this> and <r> to
  // the same <Future> representation.
  void operator = (const Future<TYPE> &r);

  // Cancel a <Future> and reinitialize it.
  void cancel ();

  // Block up to <timeout> time waiting to obtain result
  // of an asynchronous method invocation. Throws
  // <System_Ex> exception if <timeout> expires.
  TYPE result (Time_Value *timeout = 0) const;

private:
  // ...
};
```

A client can use a polymorphic future as follows:

客户端可以按以下方式使用多态未来：

```
try {
    // Obtain a future (does not block the client).
    Future<Message> future = message_queue.get ();
    // Do something else here...
    // Evaluate future and block for up to 1 second
    // waiting for the result to become available.
    Time_Value timeout (1);
    Message msg = future.result (&timeout);
    // Do something with the result ...
} catch (System_Ex &ex) {
    if (ex.status () == ETIMEDOUT) /* handle timeout */
}
```

### 定时方法调用

The activation list illustrated in implementation activity 3 (379) defines a mechanism that can bound the amount of time a scheduler waits to insert or remove a method request. Although the examples we showed earlier in the pattern do not use this feature, many applications can benefit from timed method invocations. To implement this feature we can simply export the timeout mechanism via schedulers and proxies.

实现活动 3 (379) 中所示的激活列表定义了一种机制，可以限制调度器等待插入或删除方法请求的时间量。尽管我们在模式中之前展示的示例未使用此功能，但许多应用程序可以从定时方法调用中受益。要实现此功能，我们可以简单地通过调度器和代理导出超时机制。

- In our gateway example, the MQ_Proxy can be modified so that its methods allow clients to bound the amount of time they are willing to wait to execute:

- 在我们的网关示例中，可以修改 MQ_Proxy，使其方法允许客户端限制其愿意等待执行的时间量：

```
class MQ_Proxy {
public:
    // Schedule <put> to execute, but do not block longer
    // than <timeout> time. Throws <System_Ex>
    // exception if <timeout> expires.
    void put (const Message &msg,
              Time_Value *timeout = 0);
    // Return a <Message>_Future as the "future" result of
    // an asynchronous <get>_method on the active object,
    // but do not block longer than <timeout> amount of
    // time. Throws the <System_Ex> exception if
    // <timeout> expires.
    Message_Future get (Time_Value *timeout = 0);
};
```

If timeout is 0 both get() and put() will block indefinitely until Message is either removed from or inserted into the scheduler's activation list, respectively. If timeout expires, the System_Ex exception defined in the Wrapper Facade pattern (47) is thrown with a status() value of TIMEDOUT and the client must catch it.

如果超时为 0，get() 和 put() 将无限期阻塞，直到消息分别从调度器的激活列表中移除或插入为止。如果超时过期，将抛出 Wrapper Facade 模式 (47) 中定义的 System_Ex 异常，其 status() 值为 TIMEDOUT，客户端必须捕获它。

To complete our support for timed method invocations, we also must add timeout support to the MQ_Scheduler:

为了完善对定时方法调用的支持，我们还必须为 MQ_Scheduler 添加超时支持：

```
class MQ_Scheduler {
public:
  // Insert a method request into the <Activation_List>
  // This method runs in the thread of its client, i.e.
  // in the proxy's thread, but does not block longer
  // than <timeout> amount of time. Throws the
  // <System_Time_Exception> if the <timeout> expires.
  void insert (Method_Request &request,
               Time_Value *timeout);
};
```

### 分布式活动对象

In this variant a distribution boundary exists between a proxy and a scheduler, rather than just a threading boundary. This pattern variant introduces two new partners:

在此变体中，代理和调度器之间存在分布边界，而不仅仅是线程边界。此模式变体引入了两个新伙伴：

- A client-side proxy plays the role of a stub, which marshals method parameters into a method request that is sent across a network and executed by a servant in a separate server address space.

- 客户端代理扮演存根的角色，它将方法参数封送为方法请求，该请求通过网络发送并在独立服务器地址空间中的仆从上执行。

- A server-side skeleton, which demarshals method request parameters before they are passed to a server's servant method.

- 服务器端骨架，在将方法请求参数传递给服务器的仆从方法之前对其进行反封送。

The Distributed Active Object pattern variant is therefore similar to the Broker pattern [POSA1]. The primary difference is that a Broker usually coordinates the processing of many objects, whereas a distributed active object just handles a single object.

因此，分布式活动对象模式变体类似于 Broker 模式 [POSA1]。主要区别在于，Broker 通常协调许多对象的处理，而分布式活动对象仅处理单个对象。

### 线程池活动对象

This generalization of the Active Object pattern supports multiple servant threads per active object to increase throughput and responsiveness. When not processing requests, each servant thread in a thread pool active object blocks on a single activation thread. The active object scheduler assigns a new method request to an available servant thread in the pool as soon as one is ready to be executed.

活动对象模式的这种泛化支持每个活动对象有多个仆从线程，以提高吞吐量和响应能力。在不处理请求时，线程池活动对象中的每个仆从线程都会在单个激活线程上阻塞。活动对象调度器会在方法请求准备好执行时，立即将其分配给池中可用的仆从线程。

A single servant implementation is shared by all the servant threads in the pool. This design cannot therefore be used if the servant methods do not protect their internal state via some type of synchronization mechanism, such as a mutex.

池中所有仆从线程共享单个仆从实现。因此，如果仆从方法不通过某种同步机制（例如互斥量）保护其内部状态，则无法使用此设计。

