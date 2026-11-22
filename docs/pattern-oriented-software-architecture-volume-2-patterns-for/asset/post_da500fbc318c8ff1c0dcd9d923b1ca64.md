
choice of strategy depends on the design of the concrete framework, as described in implementation activity 3.3 (123).

The second application of the Observer pattern occurs after the dispatcher is notified. At this point it iterates over all interceptors that have registered at this interception point and invokes the appropriate callback method in their interface, passing the context object as a parameter. The dispatcher is thus also a subject that is observed by concrete interceptors.

The dispatcher's internal callback mechanism can be implemented with the Iterator pattern [GoF95]. Similarly, a dispatcher can apply the Strategy pattern [GoF95] to allow applications to select from among several interceptor callback orderings:

- Simple invocation strategies include 'first-in first-out' (FIFO) or 'last-in first-out' (LIFO) ordering strategies, where interceptors are invoked in the order they were registered or vice-versa. When using the Interceptor pattern to implement a particular 'interceptor stack', a combined FIFO/LIFO approach can be used to process messages traversing the stack. On the client a FIFO strategy can be used to pass messages down the stack. On the server a LIFO strategy can be used to pass messages up the stack.

- A more sophisticated ordering callback strategy dispatches concrete interceptors in priority order. In this strategy an application passes a priority parameter when registering a concrete interceptor with a dispatcher. When propagating an event, the dispatcher invokes interceptors with higher priorities first.

- Another sophisticated callback strategy is based on the Chain of Responsibility pattern [GoF95]. If a concrete interceptor can handle the event that its dispatcher delivers, it returns the corresponding result. Otherwise it can return a special value or raise an exception to indicate it is not interested in intercepting the event. In this case the callback dispatching mechanism asks the next interceptor in the chain to handle the event. This progression stops after one of the interceptors handles the event.

If an interceptor encounters error conditions that prevent it from completing its work successfully, it can invoke exceptions or return failure values to propagate these errors to handlers. In this case the concrete framework must be prepared to handle these errors.

When a client concrete ORB framework processes a request it instantiates a context object, and notifies the corresponding dispatcher to iterate through the registered interceptors to call their appropriate event handling hook methods, such as onPreMarshalRequest():

```
public class ClientRequestDispatcher {
// ...
public void dispatchClientRequestInterceptorPreMarshal
(UnmarshaledRequest context) {
Vector interceptors;
synchronized (this) { // Clone vector.
interceptors = (Vector)
interceptors.clone ();
}
for (int i = 0; i < interceptors.size (); ++i) {
ClientRequestInterceptor ic =
(ClientRequestInterceptor)
interceptors.elementAt (i);
// Dispatch callback hook method.
ic.onPreMarshalRequest (context);
}
}
// ...
}
```

- 7 Implement the concrete interceptors. Concrete interceptors can derive from and implement the corresponding interceptor interface in application-specific ways. A concrete interceptor can use the context object it receives as a parameter to either:
  - Obtain additional information about the event that occurred or
  - Control the subsequent behavior of the concrete framework, as described in implementation activity 3 (121)

The Extension Interface pattern (141) can be applied to minimize the number of different interceptor types in an application. Each interception interface becomes an extension interface of a single interceptor object. The same 'physical' object can thus be used to implement different 'logical' interceptors.

A client application can provide its own ClientRequest-Interceptor class:

```
public class Client {
    static final void main (String args[]) {
        ClientRequestInterceptor myInterceptor =
        // Use an anonymous inner class.
        new ClientRequestInterceptor () {
            public void onPreMarshalRequest
            (UnmarshalledRequestContext) {
            System.out.println
            // (context.getObj() ) + " called");
        }
        ...
        public void ... onPostMarshalRequest
        (MarshalledRequest context) { /* ... */ }
    };
    ClientRequestDispatcher.theInstance ().
    registerClientRequestInterceptor
    (myInterceptor);
    // Do normal work.
}
```

In this implementation the client's main() method creates an instance of an anonymous ClientRequestInterceptor inner class and registers it with the singleton instance of the ClientRequestDispatcher class. Whenever the client concrete ORB framework encounters a client request event it notifies the dispatcher, which then calls back the appropriate hook method of the registered interceptor. In this example the interceptor just prints a message on the screen after a method is invoked but before it is marshaled.

## Example Resolved

Applications can use the Interceptor pattern to integrate a customized load-balancing mechanism into MiddleORB. By using interceptors, this mechanism is transparent to the client application, the server application, and the ORB infrastructure itself. In this example a pair of concrete interceptors are interposed by the client application:

- Bind interceptor. When a client binds to a remote object, the bind interceptor determines whether subsequent invocations on the CORBA object should be load balanced. All such 'load balancing' objects can be replicated (GS97) automatically on predefined server machines. Information on load balancing, servers, and available replicated objects can be maintained in the ORB's Implementation Repository [Hen98] and cached within memory-resident tables. Information on the current system load can reside in separate tables.

- Client request interceptor. When a client invokes an operation on a remote object, the client request concrete interceptor is dispatched. This interceptor checks whether the object is replicated. If it is, the interceptor finds a server machine with a light load and forwards the request to the appropriate target object. The algorithm for measuring the current load can be configured using the Strategy pattern [GoF95]. Client developers can thus substitute their own algorithms transparently without affecting the ORB infrastructure or the client/server application logic.

The following diagram illustrates the scenario executed by the client request interceptor after the bind interceptor has replicated an object that is load balanced on multiple servers:

![](img/684ff3675353cc8b1d0fe86cb788627a_162_0.png)

This scenario involves three steps:

- A client invokes an operation on a replicated object (1).
- The client request interceptor intercepts this request (2). It then consults a table containing the object's replicas to identify a server with a lightest load (3). The bind interceptor created this table earlier when the object was replicated.

- The client ORB forwards the request to the server with a light load (4). The server’s ORB then delivers it to the object implementation residing on this server (5) and dispatches its operation (6).

## Variants

Interceptor Proxy variant (also known as Delegator). This variant is often used on the server-side of a distributed system to intercept remote operations. The server concrete framework automatically instantiates a proxy (POSA1) to a local object implementation residing on the server. This proxy implements the same interfaces as the object. When the proxy is instantiated it receives a reference to the actual server object.

When a client issues a request, the server’s proxy intercepts the incoming request and performs certain pre-processing functionality, such as starting a new transaction or validating a security tokens. The proxy then forwards the request to the local server object, which performs its process operations in the context established by the proxy:

![](img/684ff3675353cc8b1d0fe86cb788627a_163_0.png)

After the object processing is finished, the proxy performs any post-processing that is needed and returns the result, if any, to the client. Both the client and the server object are oblivious to the existence of the interceptor proxy.

Single Interceptor-per-Dispatcher. This variant allows only one interceptor to register with a specific dispatcher. This restriction can simplify the pattern’s implementation when it makes no sense to have more than one interceptor, in which case there is no need for the concrete framework to retain a whole collection of interceptors.
