
### Pattern
A pattern describes a particular recurring design problem that arises in specific design contexts and presents a well-proven solution for the problem. The solution is specified by describing the roles of its constituent participants, their responsibilities and relationships, and the ways in which they collaborate.

### Pattern Compound
A pattern that is made up of a community of patterns. A commonly recurring subcommunity of patterns that can be identified as a distinct pattern in its own right. Pattern compounds are also known as ‘compound patterns’ and ‘composite patterns.’

### Pattern Language
A network of interrelated patterns that define a process for resolving software development problems systematically.

### Pattern Sequence
A sequence of patterns applied to create a particular architecture or design in response to a specific situation. From the point of view of a pattern language, a pattern sequence represents a particular path through the language.

### Pattern Story
A narrative that captures a pattern sequence and specific design issues involved in constructing a concrete system or creating a particular design example.

### Peer-to-Peer
In a distributed system peers are processes that communicate with each other. In contrast to components in client-server architectures, peers may act as clients, as servers, or as both, and may change these roles dynamically.

### Platform
The combination of hardware and/or software that a system uses for its implementation. Software platforms include operating systems, libraries, and frameworks. A platform implements a virtual machine with applications running on top of it.

### Polymorphism
A concept in which a single name may denote different things. For example, a function name may be bound over time to several different operations, or a variable may be bound to objects of different types. This concept makes it possible to implement flexible systems based on abstractions. In object-oriented languages polymorphism is implemented by the dynamic binding mechanism of operations. This implies that a fixed portion of code may behave differently depending on its collaborating objects.

### Port
An endpoint of communication.

### Port Number
A 16-bit number used to identify an endpoint of communication in the TCP protocol.

### Priority Inversion
A scheduling hazard that occurs when a lower-priority thread or request blocks the execution of a higher-priority thread or request.

### Process
A process provides specific resources, such as virtual memory, and protection capabilities, such as user/group identifiers and a hardware-protected address space, that can be used by one or more threads in the process. Compared with a thread, however, a process maintains more state information, requires more overhead to spawn, synchronize, and schedule, and often communicates with other processes via message passing or shared memory.

### Product Family
See Product Line.

### Product Line
A group of products that share a common, managed set of services that satisfy specific needs of a selected market or mission area, and that are developed from a common set of core assets in a prescribed way. Products in a product line share much of their software architecture and implementation, often because every system is derived from the same framework. When a single product evolves over time, its delivered releases also build a product line.

### Product-Line Architecture
An architecture that describes the structural properties for building a group of related systems (a product line), typically the components and their interrelationships. The inherent guidelines about the use of components must capture the means for handling required variability among the systems.

### Protocol
A set of rules that describe how messages are exchanged between communicating peers, as well as the syntax and semantics of the messages.

### Protocol Stack
A group of hierarchically layered protocols.

### Proxy
A software component, service, or object that stands in for another component, service, or object offering the same usage interface, while adding some intelligence of access. For example, a remote proxy stands in for a remote object, offering the same method interface but implementing a remote method invocation instead of implementing the requested behavior itself. An HTTP proxy can add security and caching to improve performance.

### Quality of Service
The probability that a system will deliver particular levels of measurable computational and communication properties, such as availability, bandwidth, latency, and jitter. Policies and mechanisms are typically designed to control and improve the quality of service of a system.

### Race Condition
A race condition is a concurrency hazard that can occur when multiple threads execute simultaneously within a critical section that is not properly serialized.

### Read-side Critical Section
A set of sequences of instructions that obeys the following invariant: while one or more threads or processes are executing in the read-side critical section, no thread or process can execute in a corresponding write-side critical section. (Compare with Write-side Critical Section.)

### Readers/Writer Lock
A lock that allows multiple threads to access a resource concurrently, but allows only one thread at a time to modify the resource, and further prevents concurrent access and modifications.

### Reification
The act of creating a concrete instance of an abstraction. For example, a concrete reactor implementation is a reification of the Reactor pattern (275). Similarly, an object reifies a class.

### Request Event
An event sent by a client to a service provider asking it to perform some processing on the client's behalf.

### Response Event
An event sent by a service provider containing the reply to a client's request event.

### Recursive Mutex
A lock that can be re-acquired by the thread that owns the mutex without incurring self-deadlock on the thread.

### Refactoring
An incremental activity that improves the internal structure of components and frameworks.

### Relationship
An association between components. A relationship may be static or dynamic. Static relationships show directly in source code, and deal with the placement of components within an architecture. Dynamic relationships deal with the interaction between components, and may not be easily visible from source code or diagrams.

### Remote Method Invocation (RMI)
The object equivalent of remote procedure calls, in which a client on one computer invokes a method on a proxy, to cause a method on a remote object running a server computer to be executed. The term is also used to refer specifically to Java's RMI mechanism.

### Remote Procedure Call (RPC)
A protocol that allows a computer program running on a client computer to cause a procedure on a server computer to be executed without the programmer explicitly coding the details for the interaction.

### Responsibility
The functionality of an object or a component in a specific context. A responsibility typically is specified by a set of semantically related operations. The responsibility section is an element of a CRC card.

### Role
The responsibility of a design element within a context of related elements. For example, an object-oriented class defines a single role that all its instances support. Another example is an interface that defines a role that all implementations support. If an element supports a given role, it must provide an implementation of the interface that defines the role. Elements expose different roles by implementing different interfaces. Different elements may expose the same role by implementing the same interface, which allows clients to treat them polymorphically with respect to that particular role. An implemented element may take different roles, even within a single pattern.

### Scheduler
A mechanism that determines the order in which threads or request events are executed.

### Self-Describing Message
A message that contains both metadata that describes the message schema, and the values corresponding to the schema.

### Semaphore
A locking mechanism that maintains a count. As long as the count is greater than zero, a thread can acquire the semaphore without blocking. After the count becomes zero, however, threads block on the semaphore until its count become greater than zero as a result of another thread releasing the semaphore, which increments the count.

### SEP
Somebody Else's Problem, Software Engineering Process, or Software Engineering with Patterns, whichever you prefer.

### Serialization
A mechanism for ensuring that only one thread at a time executes within a critical section in order to prevent race conditions. The term is also used to refer to the persistent storage of an object in a linear format, such as a byte sequence or XML.

### Servant
A component triggered by client requests. When a client request arrives the servant attempts to fulfill it, either by itself or by delegating subtasks to other components.

### Server
Servers denote applications that provide services such as middleware functionality, database access, or Web page access, to clients. In distributed object computing middleware such services are typically implemented by servants that represent distributed objects.
