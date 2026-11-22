# Future **

When implementing a Master-Slave (321) arrangement, an Active OBJECT (365), Partial Acquisition (511), or software in which client and server run concurrently and communicate via method calls ... ... at times we must access data that is computed concurrently with the control flow of a client.

****

Services that are invoked concurrently on a component may need to return a result to the calling client. However, if the client does not block after calling the service, continuing instead with its own computation, the service's result may not be available when the client needs to use it.

A common use of concurrency is to optimize performance by overlapping computation and communication. This optimization can be simple for one-way calls that return no results: invocation can be as simple as 'fire and forget'. A client, however, may want to invoke one or more two-way methods on one or more servers without having to wait synchronously for the server response(s). A call-return procedural model is simple to use but cannot, in this case, be used to return a result. Nevertheless, when the client needs a result to continue its processing, there must be a straightforward way to obtain it.

Therefore:

Immediately return a 'virtual' data object—called a future—to the client when it invokes a service. This future keeps track of the state of the service's concurrent computation and only provides a value to clients when the computation is complete.

```
Result get_result ()
begin
# Suspend calling thread until result is available.
if (result == NULL) then
thread.wait ();
return result;
end
```

![](bbox=[0.122, 0.702, 0.848, 0.872])