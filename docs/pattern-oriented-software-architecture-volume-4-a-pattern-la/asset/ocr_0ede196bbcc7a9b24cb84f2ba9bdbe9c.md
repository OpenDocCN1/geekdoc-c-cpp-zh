**Responsibility** The functionality of an object or a component in a specific context. A responsibility typically is specified by a set of semantically related operations. The responsibility section is an element of a CRC card.

**Role** The responsibility of a design element within a context of related elements. For example, an object-oriented class defines a single role that all its instances support. Another example is an interface that defines a role that all implementations support. If an element supports a given role, it must provide an implementation of the interface that defines the role. Elements expose different roles by implementing different interfaces. Different elements may expose the same role by implementing the same interface, which allows clients to treat them polymorphically with respect to that particular role. An implemented element may take different roles, even within a single pattern.

**Scheduler** A mechanism that determines the order in which threads or request events are executed.

**Self-Describing Message** A message that contains both metadata that describes the message schema, and the values corresponding to the schema.

**Semaphore** A locking mechanism that maintains a count. As long as the count is greater than zero, a thread can acquire the semaphore without blocking. After the count becomes zero, however, threads block on the semaphore until its count become greater than zero as a result of another thread releasing the semaphore, which increments the count.

**SEP** Somebody Else's Problem, Software Engineering Process, or Software Engineering with Patterns, whichever you prefer.

**Serialization** A mechanism for ensuring that only one thread at a time executes within a critical section in order to prevent race conditions. The term is also used to refer to the persistent storage of an object in a linear format, such as a byte sequence or XML.

**Servant** A component triggered by client requests. When a client request arrives the servant attempts to fulfill it, either by itself or by delegating subtasks to other components.

**Server** Servers denote applications that provide services such as middleware functionality, database access, or Web page access, to clients. In distributed object computing middleware such services are typically implemented by servants that represent distributed objects.