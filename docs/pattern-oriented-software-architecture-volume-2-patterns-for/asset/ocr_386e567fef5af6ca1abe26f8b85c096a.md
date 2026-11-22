endpoint of its underlying concrete IPC mechanism. This handle allows the dispatcher to notify the acceptor when connection requests arrive from peer connectors.

The Acceptor from our example implements its constructor initialization method as follows:

```
template <class SERVICE_HANDLER, class IPC_ACCEPTOR>
void Acceptor<SERVICE_HANDLER, IPC_ACCEPTOR>::Acceptor
    (const Addr &local_addr, Reactor *reactor)
{
  // Initialize the IPC_ACCEPTOR.
  peer_acceptor_.open (local_addr);

  // Register with <reactor>, which uses <get_handle>
  // to get handle via <double-dispatching>.
  reactor->register_handler (this, ACCEPT_MASK);
}
```

When a connection request arrives from a remote peer, the dispatcher automatically calls back to the acceptor's accept() template method [GoF95]. This template method implements the acceptor's strategies for creating a new concrete service handler, accepting a connection into it, and activating the handler. The details of the acceptor's implementation are delegated to hook methods. These hook methods represent the set of operations available to perform customized service handler connection and initialization strategies.

If polymorphism is used to specify concrete acceptors, the hook methods are dispatched to their corresponding implementations within the concrete acceptor subclass. When using parameterized types, the hook methods invoke corresponding methods on the template parameters used to instantiate the generic acceptor. In both cases, concrete acceptors can modify the generic acceptor's strategies transparently without changing its accept() method's interface. This flexibility makes it possible to design concrete service handlers whose behavior can be decoupled from their passive connection and initialization.