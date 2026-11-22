demultiplexing and connection-management code cannot be reused as black-box components by other HTTP protocols, or by other middleware and applications, such as ORBs [SC99] and imaging servers [PHS96]. Moreover, changes to the event-demultiplexing and connection-management code, such as porting it to use TLI [Rago93] or WaitForMultipleObjects() [Sol98], will affect the Web server protocol code directly and may introduce subtle bugs.

# Solution

Apply the Reactor pattern (179) and the Acceptor-Connector pattern (285) to separate the generic event-demultiplexing and connection-management code from the HTTP protocol code. The Reactor architectural pattern decouples the synchronous event demultiplexing and dispatching logic of server applications from the service(s), such as HTTP protocol processing, performed in response to events. The Acceptor-Connector design pattern can build on the Reactor pattern to decouple the connection and initialization of co-operating peer services, for example an HTTP client and server, from the processing activities performed by these peer services once they are connected and initialized.

# Use in JAWS

JAWS uses the Reactor pattern to process multiple synchronous events from multiple sources of events without polling all its event sources or blocking indefinitely on any single source of events. Similarly, it uses the Acceptor-Connector pattern to vary its protocol-processing code independently from its connection-management code.

![](bbox=[0.22, 0.65, 0.88, 0.85])

In this design, the select() synchronous event demultiplexer waits for events to occur on a set of handles. When an event arrives, select() notifies a reactor, which then demultiplexes and dispatches this event to a designated event handler for further processing.