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

# Example Resolved

Applications can use the Interceptor pattern to integrate a customized load-balancing mechanism into MiddleORB. By using interceptors, this mechanism is transparent to the client application, the server application, and the ORB infrastructure itself. In this example a pair of concrete interceptors are interposed by the client application:

+   Bind interceptor. When a client binds to a remote object, the bind interceptor determines whether subsequent invocations on the CORBA object should be load balanced. All such 'load balancing' objects can be replicated (GS97) automatically on predefined server machines. Information on load balancing, servers, and available replicated objects can be maintained in the ORB's Implementation