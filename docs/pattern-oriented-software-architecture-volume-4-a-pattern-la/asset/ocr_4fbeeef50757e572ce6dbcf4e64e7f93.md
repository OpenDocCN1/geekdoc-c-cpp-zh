typically designed to control and improve the quality of service of a system.

**Race Condition** A race condition is a concurrency hazard that can occur when multiple threads execute simultaneously within a critical section that is not properly serialized.

**Read-side Critical Section** A set of sequences of instructions that obeys the following invariant: while one or more threads or processes are executing in the read-side critical section, no thread or process can execute in a corresponding write-side critical section. (Compare with Write-side Critical Section.)

**Readers/Writer Lock** A lock that allows multiple threads to access a resource concurrently, but allows only one thread at a time to modify the resource, and further prevents concurrent access and modifications.

**Reification** The act of creating a concrete instance of an abstraction. For example, a concrete reactor implementation is a reification of the Reactor pattern (275). Similarly, an object reifies a class.

**Request Event** An event sent by a client to a service provider asking it to perform some processing on the client's behalf.

**Response Event** An event sent by a service provider containing the reply to a client's request event.

**Recursive Mutex** A lock that can be re-acquired by the thread that owns the mutex without incurring self-deadlock on the thread.

**Refactoring** An incremental activity that improves the internal structure of components and frameworks.

**Relationship** An association between components. A relationship may be static or dynamic. Static relationships show directly in source code, and deal with the placement of components within an architecture. Dynamic relationships deal with the interaction between components, and may not be easily visible from source code or diagrams.

**Remote Method Invocation (RMI)** The object equivalent of remote procedure calls, in which a client on one computer invokes a method on a proxy, to cause a method on a remote object running a server computer to be executed. The term is also used to refer specifically to Java's RMI mechanism.

**Remote Procedure Call (RPC)** A protocol that allows a computer program running on a client computer to cause a procedure on a server computer to be executed without the programmer explicitly coding the details for the interaction.