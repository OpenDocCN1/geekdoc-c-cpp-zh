
## Variants

### Multiple Roles

If an active object implements multiple roles, each used by particular types of client, a separate proxy can be introduced for each role. By using the Extension Interface pattern [141], clients can obtain the proxies they need. This design helps separate concerns because a client only sees the particular methods of an active object it needs for its own operation, which further simplifies an active object’s evolution. For example, new services can be added to the active object by providing new extension interface proxies without changing existing ones. Clients that do not need access to the new services are unaffected by the extension and need not even be recompiled.

### Integrated Scheduler

To reduce the number of components needed to implement the Active Object pattern, the roles of the proxy and servant can be integrated into its scheduler component. Likewise, the transformation of a method call on a proxy into a method request can also be integrated into the scheduler. However, servants still execute in a different thread than proxies.

- Here is an implementation of the message queue using an integrated scheduler:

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

### Message Passing

A further refinement of the integrated scheduler variant is to remove the proxy and servant altogether and use direct message passing between the client thread and the active object's scheduler thread.

For example, consider the following scheduler implementation:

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

In general, it is easier to develop a message-passing mechanism than it is to develop an active object because there are fewer components. Message passing can be more tedious and error-prone, however, because application developers, not active object developers, must program the proxy and servant logic. As a result, message passing implementations are less type-safe than active object implementations because their interfaces are implicit rather than explicit. In addition, it is harder for application developers to distribute clients and servers via message passing because there is no proxy to encapsulate the marshalling and demarshalling of data.

### Polymorphic Futures [LK95]

A polymorphic future allows parameterization of the eventual result type represented by the future and enforces the necessary synchronization. In particular, a polymorphic future describes a typed future that client threads can use to retrieve a method request's result. Whether a client blocks on a future depends on whether or not a result has been computed.

- The following class is a polymorphic future template for C++:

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

### Timed method invocations

The activation list illustrated in implementation activity 3 (379) defines a mechanism that can bound the amount of time a scheduler waits to insert or remove a method request. Although the examples we showed earlier in the pattern do not use this feature, many applications can benefit from timed method invocations. To implement this feature we can simply export the timeout mechanism via schedulers and proxies.

- In our gateway example, the MQ_Proxy can be modified so that its methods allow clients to bound the amount of time they are willing to wait to execute:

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

To complete our support for timed method invocations, we also must add timeout support to the MQ_Scheduler:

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

### Distributed Active Object

In this variant a distribution boundary exists between a proxy and a scheduler, rather than just a threading boundary. This pattern variant introduces two new partners:

- A client-side proxy plays the role of a stub, which marshals method parameters into a method request that is sent across a network and executed by a servant in a separate server address space.

- A server-side skeleton, which demarshals method request parameters before they are passed to a server's servant method.

The Distributed Active Object pattern variant is therefore similar to the Broker pattern [POSA1]. The primary difference is that a Broker usually coordinates the processing of many objects, whereas a distributed active object just handles a single object.

### Thread Pool Active Object

This generalization of the Active Object pattern supports multiple servant threads per active object to increase throughput and responsiveness. When not processing requests, each servant thread in a thread pool active object blocks on a single activation thread. The active object scheduler assigns a new method request to an available servant thread in the pool as soon as one is ready to be executed.

A single servant implementation is shared by all the servant threads in the pool. This design cannot therefore be used if the servant methods do not protect their internal state via some type of synchronization mechanism, such as a mutex.
