
restarted simply because a particular service role in a component is reconfigured or its load is redistributed.

It is even more challenging to determine how to access services that are configured into a system 'on-demand' and whose implementations are unknown when the system was designed originally.

Many modern operating systems and run-time environments provide explicit dynamic linking APIs [WHOS1] that enable the configuration of applications on-demand:

- UNIX defines the `dlopen()`, `dlsym()`, and `dlclose()` API that can be used to load a designated dynamically linked library (DLL) into an application process explicitly, extract a designated factory function from the DLL, and unlink/unload the DLL, respectively [Ste98].
- Win32 provides the `LoadLibrary()`, `GetProcAddr()`, and `CloseHandle()` API that perform the same functionality as the UNIX DLL API [Sol98].
- Java's `java.applet.Applet` class defines `init()`, `start()`, `stop()`, and `destroy()` hook methods that support the initializing, starting, stopping, and terminating of applets loaded dynamically.

However, configuring services into applications on-demand requires more than dynamic linking mechanisms—it requires patterns for coordinating (re)configuration policies. Here the design challenges are two-fold. First, an application must export new services, even though it may not know their detailed interfaces. Second, an application must integrate these services into its own control flow and processing sequence transparently and robustly, even at run-time.

Chapter 2, *Service Access and Configuration Patterns*, presents four patterns for designing effective programming APIs to access and configure services and components in stand-alone and networked software systems and applications. These patterns are *Wrapper Facade* [47], *Component Configurator* [75], *Interceptor* [109], and *Extension Interface* [141].

## Challenge 2: Event Handling

As systems become increasingly networked, software development techniques that support event-driven applications have become increasingly pervasive. Three characteristics differentiate event-driven applications from those with the traditional 'self-directed' flow of control [PloPD1]:

- Application behavior is triggered by external or internal events that occur asynchronously. Common sources of events include device drivers, I/O ports, sensors, keyboards or mice, signals, timers, or other asynchronous software components.
- Most events must be handled promptly to prevent CPU starvation, improve perceived response time, and keep hardware devices with real-time constraints from failing or corrupting data.
- Finite state machines [SGWS94] may be needed to control event processing and detect illegal transitions, because event-driven applications generally have little or no control over the order in which events arrive.

Therefore, event-driven applications are often structured as layered architectures [POSA1] with so-called 'inversion of control' [John97]:

![](img/684ff3675353cc8b1d0fe86cb788627a_46_0.png)

- At the bottom layer are event sources, which detect and retrieve events from various hardware devices or low-level software device drivers that reside within an operating system.
- At the next layer is an event demultiplexer, such as select() [Ste98], which waits for events to arrive on the various event sources and then dispatches events to their corresponding event handler callbacks.
- The event handlers, together with the application code, form yet another layer that performs application-specific processing in response to callbacks—hence the term 'inversion of control'.

The separation of concerns in this event-driven architecture allows developers to concentrate on application layer functionality, rather than rewriting the event source and demultiplexer layers repeatedly for each new system or application.

In many networked systems, applications communicate via peer-to-peer protocols, such as TCP/IP [Ste93], and are implemented using the layered event-driven architecture outlined above. The events that are exchanged between peers in this architecture play four different roles [BI91]:

![](img/684ff3675353cc8b1d0fe86cb788627a_47_0.png)

- PEER1, the client initiator application, invokes a send operation to pass a request event to PEER2, the service provider application. The event can contain data necessary for PEER1 and PEER2 to collaborate. For example, a PEER1 request may contain a CONNECT event to initiate a bidirectional connection, or a DATA event to pass an operation and its parameters to be executed remotely at PEER2.
- The PEER2 service provider application is notified of the request event arrival via an indication event. PEER2 can then invoke a receive operation to obtain and use the indication event data to perform its processing. The demultiplexing layer of PEER2 often waits for a set of indication events to arrive from multiple peers.
- After the PEER2 service provider application finishes processing the indication event, it invokes a send operation to pass a response event to PEER1, acknowledging the original event and returning any results. For example, PEER2 could acknowledge the CONNECT event as part of an initialization 'handshake', or it could acknowledge the DATA event in a reliable two-way remote method invocation.
- The PEER1 client initiator application is notified of a response event arrival via a completion event. At this point it can use a receive operation to obtain the results of the request event it sent to the PEER2 service provider earlier.

If after sending a request event the PEER1 application blocks to receive the completion event containing PEER2’s response, it is termed a synchronous client. In contrast, if PEER1 does not block after sending a request it is termed an asynchronous client. Asynchronous clients can receive completion events via asynchronous mechanisms, such as UNIX signal handlers [Ste99] or Win32 I/O completion ports [Sol98].

2. While reading the patterns in this book it is important to recognize that the terms 'client' and 'service' are not immutable properties of particular software or hardware components. Instead, they are roles [RG98] played during a particular request/ response interaction. For example, in a symmetric peer-to-peer system PEER1 and PEER2 could play both the roles of client initiator and service provider at various times during their interactions.

Traditional networked applications detect, demultiplex, and dispatch various types of control and data events using low-level operating system APIs, such as Sockets [Ste98], select() [Ste98], poll() [Rago93], WaitForMultipleObjects(), and I/O completion ports [Sol98]. However, using these low-level APIs increases the accidental complexity of event-driven programming. Programming with these low-level APIs also increases code duplication and maintenance effort by coupling the I/O and demultiplexing aspects of an application with its connection and concurrency mechanisms.

Chapter 3, Event Handling Patterns, presents four patterns that describe how to initiate, receive, demultiplex, dispatch, and process various types of events effectively in networked software frameworks. The patterns are Reactor (179), Proactor (215), Asynchronous Completion Token (261), and Acceptor-Connector (285).

## Challenge 3: Concurrency

Concurrency is a term that refers to a family of policies and mechanisms that enable one or more threads or processes to execute their service processing tasks simultaneously [Ben90]. Many networked applications, particularly servers, must handle requests from multiple clients concurrently. Therefore, developers of concurrent networked software often need to become proficient with various process and thread management mechanisms.

A process is a collection of resources, such as virtual memory, I/O handles, and signal handlers, that provide the context for executing program instructions. In earlier-generation operating systems, for example BSD UNIX [MBK96], processes had a single thread of control.

A thread is a single sequence of instruction steps executed in the context of a process [Lew95]. In addition to an instruction pointer, a thread consists of resources, such as a run-time stack of function activation records, a set of registers, and thread-specific data.

The use of single-threaded processes simplified certain types of concurrent applications, such as remote logins, because separate processes could not interfere with each other without explicit programmer intervention. It is hard, however, to use single-threaded processes to develop networked applications. For example, single-threaded BSD UNIX servers cannot block for extended periods while handling one client request without degrading their responsiveness to other clients. Although it is possible to use techniques like signal-driven Socket I/O or forking multiple processes to work around these limitations, the resulting programs are complex and inefficient.

Modern operating systems overcome the limitations of single-threaded processes by providing multi-threaded concurrency mechanisms that support the creation of multiple processes, each of which may contain multiple concurrent threads. In these operating systems the processes serve as units of protection and resource allocation within hardware-protected address spaces. Similarly, the threads serve as units of execution that run within a process address space shared by other threads:

![](img/684ff3675353cc8b1d0fe86cb788627a_49_0.png)

![](img/684ff3675353cc8b1d0fe86cb788627a_49_1.png)
