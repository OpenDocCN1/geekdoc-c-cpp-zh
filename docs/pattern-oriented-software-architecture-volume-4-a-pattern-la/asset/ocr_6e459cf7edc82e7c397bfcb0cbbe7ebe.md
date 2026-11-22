# Invoker **

When constructing a server-side Broker (237) infrastructure ... ... we must provide a means for receiving method invocations from the network and dispatching them to remote components.

The server side must perform many administrative and infrastructure tasks to transform data received from clients into an invocation on a specific method of a remote component. Implementing these tasks repeatedly within each component implementation is tedious, error-prone, and pollutes application code with infrastructure code that is often non-portable.

Invoking a specific method of a component implementation in response to a client request requires a server to manage network connections, receive data on the connections, demarshal that data to receive the associated invocation information, identify the intended component implementation, invoke the appropriate method on that component, and return its results or errors. If remote components handled these concerns directly, they would be tightly coupled to specific networking protocols and IPC mechanisms, thereby decreasing their portability and reusability in other deployment scenarios and applications. Moreover, server developers would be distracted from their primary tasks: implementing application functionality correctly and efficiently.

Therefore:

**Create an invoker that encapsulates the reception and dispatch of request messages from remote clients in a specific method of a component implementation.**

![](bbox=[0.07, 0.75, 0.9, 0.9])