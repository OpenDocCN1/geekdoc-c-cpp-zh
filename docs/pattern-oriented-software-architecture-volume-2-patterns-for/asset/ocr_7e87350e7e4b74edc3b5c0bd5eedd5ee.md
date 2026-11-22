exception defined in the Wrapper Facade pattern (47) is thrown with a status() value of TIMEDOUT and the client must catch it.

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
               Time_Value *timeout,
               act_list_insert (method_request, timeout);
}
```

Distributed Active Object. In this variant a distribution boundary exists between a proxy and a scheduler, rather than just a threading boundary. This pattern variant introduces two new partners:

+   A client-side proxy plays the role of a stub, which marshals method parameters into a method request that is sent across a network and executed by a servant in a separate server address space.

+   A server-side skeleton, which demarshals method request parameters before they are passed to a server's servant method.

The Distributed Active Object pattern variant is therefore similar to the Broker pattern [POSA1]. The primary difference is that a Broker usually coordinates the processing of many objects, whereas a distributed active object just handles a single object.

Thread Pool Active Object. This generalization of the Active Object pattern supports multiple servant threads per active object to increase throughput and responsiveness. When not processing requests, each servant thread in a thread pool active object blocks on a single activation thread. The active object scheduler assigns a new method request to an available servant thread in the pool as soon as one is ready to be executed.

A single servant implementation is shared by all the servant threads in the pool. This design cannot therefore be used if the servant methods do not protect their internal state via some type of synchronization mechanism, such as a mutex.