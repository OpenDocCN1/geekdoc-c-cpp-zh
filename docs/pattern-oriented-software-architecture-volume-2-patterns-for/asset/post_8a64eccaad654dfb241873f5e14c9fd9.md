
protocol, developers just have to write a new Protocol Handler component and configure it into the JAWS framework.

- Cached Virtual Filesystem. This improves Web server performance by reducing the overhead of file system accesses when processing HTTP GET requests. Various caching strategies, such as least-recently used (LRU) or least-frequently used (LFU), can be selected according to the actual or anticipated workload and configured statically or dynamically.

## Applying Patterns to Resolve Common Design Challenges in JAWS

The overview of the JAWS framework architecture above describes how JAWS is structured, but does not explain why it is structured in this way. Understanding why the JAWS framework contains these particular components—and why the components are designed the way they are—requires a deeper knowledge of the patterns underlying the domain of concurrent and networked software in general, and concurrent Web servers in particular.

Eight patterns are used to implement the main components in JAWS:

![](img/684ff3675353cc8b1d0fe86cb788627a_59_0.png)

These patterns help resolve the following seven common challenges that arise when developing concurrent servers:

- Encapsulating low-level operating system APIs
- Decoupling event demultiplexing and connection management from protocol processing
- Scaling up server performance via multi-threading
- Implementing a synchronized request queue
- Minimizing server threading overhead
- Using asynchronous I/O effectively
- Enhancing server configurability

In addition to describing the patterns using a minimal ‘context/problem/solution’ form, we note the trade-offs between certain patterns and show how these patterns are applied to develop the concurrent JAWS Web server. Chapters 2 through 5 describe these patterns both more generally and in more detail.

## Encapsulating Low-level Operating System APIs

### Context
A Web server must manage a variety of operating system services, including processes, threads, Socket connections, virtual memory, and files. Most operating systems, such as Win32 or POSIX, provide low-level APIs written in C to access these services.

### Problem
The diversity of hardware and operating systems makes it hard to build portable and robust Web server software by programming to low-level operating system APIs directly. These APIs are tedious, error-prone, and non-portable, which makes them an ineffective way to develop Web servers or other networked applications.

### Solution
Apply the Wrapper Facade pattern (47) to avoid accessing low-level operating system APIs directly. This design pattern encapsulates the functions and data provided by existing non-object-oriented APIs, for example low-level operating system APIs, within more concise, robust, portable, maintainable, and cohesive object-oriented class interfaces.

### Use in JAWS
JAWS uses the wrapper facades defined by ACE to ensure its framework components can run on many operating systems, including Windows, UNIX, and many real-time operating systems.

For example, JAWS uses the ACE Thread_Mutex wrapper facade to provide a portable interface to operating system mutual exclusion mechanisms.

![](img/684ff3675353cc8b1d0fe86cb788627a_61_0.png)

The Thread_Mutex wrapper shown in the diagram is implemented using the Solaris threading API [EKBF+92]. However, the ACE Thread_Mutex wrapper facade is also available for other threading APIs, for example Win32 threads or POSIX Pthreads. Other ACE wrapper facades used in JAWS encapsulate Sockets, process and thread management, memory-mapped files, explicit dynamic linking, and time operations [Sch97].

## Decoupling Event Demultiplexing and Connection Management from Protocol Processing

### Context
A Web server can be accessed simultaneously by multiple clients, each of which has its own connection to the server. A Web server must therefore be able to demultiplex and process multiple types of indication events that can arrive from different clients concurrently:

- A connection request, which the server receives via a CONNECT indication event that instructs it to accept the client connection
- An HTTP GET request to download a file, which the server receives via a READ indication event that instructs it to receive a request from one of its client connections

A common way to demultiplex events in a Web server is to use select() [Ste98]. This function reports which socket handlers have indication events pending so that Socket operations, such as accept() for accepting a client connection request or recv() for receiving a client request, can be invoked without blocking the server.

### Problem
Developers often tightly couple a Web server's event-demultiplexing and connection-management code with its protocol-handling code that performs HTTP 1.0 processing. In such a design, however, the demultiplexing and connection-management code cannot be reused as black-box components by other HTTP protocols, or by other middleware and applications, such as ORBs [SC99] and imaging servers [PHS96]. Moreover, changes to the event-demultiplexing and connection-management code, such as porting it to use TLI [Rago93] or WaitForMultipleObjects() [Sol98], will affect the Web server protocol code directly and may introduce subtle bugs.

### Solution
Apply the Reactor pattern (179) and the Acceptor-Connector pattern (285) to separate the generic event-demultiplexing and connection-management code from the HTTP protocol code. The Reactor architectural pattern decouples the synchronous event demultiplexing and dispatching logic of server applications from the service(s), such as HTTP protocol processing, performed in response to events. The Acceptor-Connector design pattern can build on the Reactor pattern to decouple the connection and initialization of co-operating peer services, for example an HTTP client and server, from the processing activities performed by these peer services once they are connected and initialized.

### Use in JAWS
JAWS uses the Reactor pattern to process multiple synchronous events from multiple sources of events without polling all its event sources or blocking indefinitely on any single source of events. Similarly, it uses the Acceptor-Connector pattern to vary its protocol-processing code independently from its connection-management code.

![](img/684ff3675353cc8b1d0fe86cb788627a_62_0.png)

In this design, the select() synchronous event demultiplexer waits for events to occur on a set of handles. When an event arrives, select() notifies a reactor, which then demultiplexes and dispatches this event to a designated event handler for further processing.

There are two types of event handlers in JAWS:

- The HTTP_Acceptor registers itself with the Reactor for CONNECT events. When these events occur the Reactor invokes the handle_event() hook method of the HTTP_Acceptor, which then creates, connects, and activates an HTTP_Handler.
- Each HTTP_Handler is a Protocol Handler whose handle_event() hook method is responsible for receiving and processing the HTTP GET request sent by its connected client.

By using the Reactor and Acceptor-Connector patterns, the protocol-specific processing code in the HTTP_Handler is decoupled from the protocol-independent event demultiplexing and connection-management code in the Event Dispatcher. This design makes it easier to maintain and reuse the various components in JAWS.

## Scaling Up Server Performance via Multi-threading

### Context
HTTP runs over TCP, which uses flow control to ensure that senders do not produce data more rapidly than slow receivers or congested networks can buffer and process [Ste93]. Achieving efficient end-to-end quality of service (QoS) is important to handle heavy Web traffic loads [PQ00]. A Web server must therefore scale up efficiently as its number of clients increases.

### Problem
Processing all HTTP GET requests reactively within a single-threaded process does not scale up efficiently, because each Web server CPU time-slice spends much of its time blocked waiting for I/O operations to complete. Similarly, to improve QoS for all its connected clients, an entire Web server process must not block while waiting for connection flow control to abate so it can finish sending a file to a client.

### Solution
Apply the Half-Sync/Half-Async pattern (423) to scale up server performance by processing different HTTP requests concurrently in multiple threads. This architectural pattern defines two service processing layers—one asynchronous and one synchronous—along with a queuing layer that allows services to exchange messages between the two layers. The pattern allows synchronous services, such as HTTP protocol processing, to run concurrently, relative both to each other and to asynchronous services, such as event demultiplexing.
