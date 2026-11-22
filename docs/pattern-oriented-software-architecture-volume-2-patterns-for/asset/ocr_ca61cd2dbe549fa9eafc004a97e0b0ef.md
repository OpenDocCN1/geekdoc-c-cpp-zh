By inheriting from `Component`, `Time_Server` objects can be linked and unlinked by the `Component_Configurator` dynamically. This design decouples the implementation of the `Time_Server` from the time or context when it is configured, allowing developers to switch readily between different `Time_Server` algorithms.

Before storing the `Time_Server` component in its component repository, the application's component configurator singleton invokes the component's `init()` hook method. This allows the `Time_Server` component to initialize itself.

Internally, the `Time_Server` contains a `Time_Server_Acceptor` that listens for connection requests to arrive from `Clerks`. It also contains a C++ standard template library [Aus98] `list` of `Time_Server_Handlers` that process time update requests. The `Time_Server_Acceptor` is created and registered with a reactor when the `Time_Server`'s `init()` method is called.

When a new connection request arrives from a `Clerk`, the acceptor creates a new `Time_Server_Handler`, which processes subsequent time update requests from the `Clerk`. When its `init()` method is invoked by the `Time_Server_Acceptor`, each handler registers itself with the singleton reactor, which subsequently dispatches the handler's `handle_event()` method when time update requests arrive.

When a component configurator terminates a `Time_Server`, it calls the `Time_Server`'s `fini()` method. This method unregisters the `Time_Server_Acceptor` and all of its associated `Time_Server_Handlers` from the reactor and destroys them.

We provide two `Time_Server` component implementations:

+   • The first component implements Cristian's algorithm [Cris89]. In this algorithm each `Time_Server` is a passive entity that responds to queries made by `Clerks`. In particular, a `Time_Server` does not query other machines actively to determine its own notion of time.

+   • The second component implements the Berkeley algorithm [GZ89]. In this algorithm, the `Time_Server` is an active component that polls every machine in the network periodically to determine its local time. Based on the responses it receives, the `Time_Server` computes an aggregate notion of the correct time.