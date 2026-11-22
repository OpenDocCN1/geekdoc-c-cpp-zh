The Acceptor class in our gateway example implements the following accept() method:

```
template < class SERVICE_HANDLER, class IPC_ACCEPTOR >
void Acceptor<SERVICE_HANDLER, IPC_ACCEPTOR>::accept () {
    // The following methods comprise the core
    // strategies of the accept> template method.

    // Factory method creates a new <SERVICE_HANDLER>.
    SERVICE_HANDLER *service_handler =
    make_service_handler ();

    // Hook method that accepts a connection passively.
    accept_service_handler (service_handler);

    // Hook method that activates the <SERVICE_HANDLER>
    // by invoking its open> activation hook method.
    activate_service_handler (service_handler);
}
```

The make_service_handler() factory method [GoF95] is a concrete hook used by the generic acceptor template method to create new concrete service handlers. Its connection acceptance strategy is defined by the accept_service_handler() hook method. By default this method delegates connection establishment to the accept() method of the IPC_ACCEPTOR, which defines a concrete passive IPC connection mechanism. The acceptor's service handler activation strategy is defined by the activate_service_handler() method. This method can be used by a concrete service handler to initialize itself and to select its concurrency strategy.

In our gateway example the dispatcher is a reactor that notifies the acceptor's accept() method indirectly via the handle_event() method that the acceptor inherits from class Event_Handler. The handle_event() method is an adapter [GoF95] that transforms the general-purpose event handling interface of the reactor to notify the acceptor's accept() method.

When an acceptor terminates, due to errors or due to its application process shutting down, the dispatcher notifies the acceptor to release any resources it acquired dynamically.

In our gateway, the reactor calls the acceptor's handle_close() hook method, which closes its passive-mode socket.