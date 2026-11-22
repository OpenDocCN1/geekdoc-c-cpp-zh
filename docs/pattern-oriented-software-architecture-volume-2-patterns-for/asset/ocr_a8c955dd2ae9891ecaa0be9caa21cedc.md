handler is associated with a handle that identifies this service within the application. In particular, concrete event handlers implement the hook method(s) responsible for processing indication events received through their associated handler. Any results of the service can be returned to its caller by writing output to the handle.

The logging server contains two types of concrete event handlers: logging acceptor and logging handler. The logging acceptor uses the Acceptor-Connector pattern (285) to create and connect logging handlers. Each logging handler is responsible for receiving and processing logging records sent from its connected client.

| Class | Collaborator |
| :--- | :--- |
| Event Handler | Handle |
| Responsibility | Defines an interface for processing indication events that occur on a handle |

| Class | Collaborator |
| :--- | :--- |
| Concrete Event Handler | Handle |
| Responsibility | Processes indication events occurring on a handle in an application-specific manner Defines an application service |

A reactor defines an interface that allows applications to register or remove event handlers and their associated handles, and run the application's event loop. A reactor uses its synchronous event demultiplexer to wait for indication events to occur on its handle set. When this occurs, the reactor first demultiplexes each indication event from the handle on which it occurs to its associated event handler, then it dispatches the appropriate hook method on the handler to process the event.

| Class | Collaborator |
| :--- | :--- |
| Reactor | Handle Set Event Handlers Synchronous Event Demultiplexer |
| Responsibility | Registers and removes event handlers and their associated handles Manages a handle set Runs the application's event loop |