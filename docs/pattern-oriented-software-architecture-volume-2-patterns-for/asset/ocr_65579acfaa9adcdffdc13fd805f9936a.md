# Structure

A concrete framework instantiates a generic and extensible architecture to define the services provided by a particular system, such as an ORB, a Web server, or an application server.

| Class | Collaborator |
| --- | --- |
| Concrete Framework | Dispatcher |
| Responsibility | |
| • Defines application-services | |
| • Integrates dispatchers that allow applications to intercept events | |
| • Delegates events to associated dispatchers | |

Two types of concrete frameworks are available in MiddleORB, one for the client and one for the server:5

+   • Client applications use the client concrete ORB framework’s programming interface to access remote objects. This concrete framework provides common services, such as binding to a remote object, sending requests to the object, waiting for replies, and returning them to the client.

+   • The server concrete ORB framework provides complementary services, including registering and managing object implementations, listening on transport endpoints, receiving requests, dispatching these requests to object implementations, and returning replies to clients.

Interceptors are associated with a particular event or set of events exposed by a concrete framework. An interceptor defines the signatures of hook methods [Pree95] [GHJV95] that the concrete framework will invoke automatically via a designated dispatching mechanism when the corresponding events occur. Concrete interceptors specialize interceptor interfaces and implement their hook methods to handle these events in an application-specific manner.