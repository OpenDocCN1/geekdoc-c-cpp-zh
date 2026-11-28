
## Serialization

Serialization enables object state in a Java program to be captured and written out to a byte stream [Sun 2004b]. This allows for the object state to be preserved so that it can be reinstated in the future (by deserialization). Serialization also enables Java method calls to be transmitted over a network using remote method invocation (RMI), wherein objects are marshalled (serialized), exchanged between distributed virtual machines, and unmarshalled (deserialized). Serialization is also extensively used in JavaBeans.

An object can be serialized as follows:

```
ObjectOutputStream oos = new ObjectOutputStream(
new FileOutputStream("SerialObjectOutput"));
oos.writeObject(someObject);
oos.flush();
```

The object can then be deserialized as follows:

```
ObjectInputStream ois = new ObjectInputStream(
new FileInputStream("SerialObject"));
someObject = (SomeClass) ois.readObject();
```

Serialization captures all the nontransient fields of an object, including the nonpublic fields that are normally inaccessible, provided that the object’s class implements the Serializable interface. If the byte stream to which the serialized values are written is readable, the values of the normally inaccessible fields may be deduced. Moreover, it may be possible to modify or forge the preserved values so that when the class is deserialized, the values become corrupted.

Introducing a security manager fails to prevent normally inaccessible fields from being serialized and deserialized (although permission must be granted to write to and read from the file or network if the byte stream is being stored or transmitted). Network traffic (including RMI) can be protected, however, by using SSL/TLS (Secure Sockets Layer/Transport Layer Security).

Classes that require special handling during object serialization or deserialization can implement the following methods with precisely the following signatures [API 2006]:

```
private void writeObject(java.io.ObjectOutputStream out)
throws IOException;
private void readObject(java.io.ObjectInputStream in)
throws IOException, ClassNotFoundException;
```

When a Serializable class lacks an overriding implementation of writeObject(), the object is serialized using a default method, which serializes all its public, protected, package-private, and private fields, except for transient fields. Similarly, when a Serializable class lacks an overriding implementation of readObject(), the object is deserialized by deserializing all its public, protected, and private fields, with the exception of transient fields. This issue is described further in rule SER01-J.

## Concurrency, Visibility, and Memory

Memory that can be shared between threads is called shared memory or heap memory. The term variable as used in this section refers to both fields and array elements [JLS 2005]. Variables that are shared between threads are referred to as shared variables. All instance fields, static fields, and array elements are shared variables and are stored in heap memory. Local variables, formal method parameters, and exception handler parameters are never shared between threads and are unaffected by the memory model.

In modern shared-memory multiprocessor architectures, each processor has one or more levels of cache that are periodically reconciled with main memory, as shown in Figure 1–3.

The visibility of writes to shared variables can be problematic because the value of a shared variable may be cached, and writing its value to main memory may be delayed. Consequently, another thread may read a stale value of the variable.

A further concern is not only that concurrent executions of code are typically interleaved, but also that the compiler or runtime system may reorder statements to optimize performance. This results in execution orders that are difficult to discern by examination

![](img/b6259be037f5d5ecef45363bf3556257_45_0.png)

Figure 1-3. Shared-memory multiprocessor architectures

of the source code. Failure to account for possible reorderings is a common source of data races.

Consider the following example in which a and b are (shared) global variables or instance fields, but r1 and r2 are local variables that are inaccessible to other threads.

Initially, let a = 0 and b = 0.

| Thread 1 | Thread 2 |
|---|---|
| a = 10; | b = 20; |
| r1 = b; | r2 = a; |

In Thread 1, the two assignments a = 10; and r1 = b; are unrelated, so the compiler or runtime system is free to reorder them. The two assignments in Thread 2 may also be freely reordered. Although it may seem counterintuitive, the Java memory model allows a read to see the value of a write that occurs later in the apparent execution order.

This is a possible execution order showing actual assignments:

| Execution Order (Time) | Thread# | Assignment | Assigned Value | Notes |
|---|---|---|---|---|
| 1. | t1 | a = 10; | 10 | |
| 2. | t2 | b = 20; | 20 | |
| 3. | t1 | r1 = b; | 0 | Reads initial value of b, that is, 0 |
| 4. | t2 | r2 = a; | 0 | Reads initial value of a, that is, 0 |

In this ordering, r1 and r2 read the original values of the variables b and a respectively, even though they are expected to see the updated values, 20 and 10. This is another possible execution order showing actual assignments:

| Execution Order (Time) | Thread# | Statement | Assigned Value | Notes |
|---|---|---|---|---|
| 1. | t1 | r1 = b; | 20 | Reads later value (in step 4) of write, that is, 20 |
| 2. | t2 | r2 = a; | 10 | Reads later value (in step 3) of write, that is, 10 |
| 3. | t1 | a = 10; | 10 | |
| 4. | t2 | b = 20; | 20 | |

In this ordering, r1 and r2 read the values of b and a written from steps 4 and 3 respectively, even before the statements corresponding to these steps have executed.

Restricting the set of possible reorderings makes it easier to reason about the correctness of the code.

Even when statements execute in the order of their appearance in a thread, caching can prevent the latest values from being reflected in the main memory.

The Java Language Specification (JLS) defines the Java Memory Model (JMM), which provides certain guarantees to the Java programmer. The JMM is specified in terms of actions, including variable reads and writes, monitor locks and unlocks, and thread starts and joins. The JMM defines a partial ordering called happens-before on all actions within the program. To guarantee that a thread executing action B can see the results of action A, for example, there must be a happens-before relationship defined such that A happens-before B.

According to the JLS, §17.4.5, “Happens-before Order” [JLS 2005]:

- 1. An unlock on a monitor happens-before every subsequent lock on that monitor.
- 2. A write to a volatile field happens-before every subsequent read of that field.
- 3. A call to Thread.start() on a thread happens-before any actions in the started thread.
- 4. All actions in a thread happen-before any other thread successfully returns from a Thread.join() on that thread.
- 5. The default initialization of any object happens-before any other actions (other than default writes) of a program.
- 6. A thread calling interrupt on another thread happens-before the interrupted thread detects the interrupt.
- 7. The end of a constructor for an object happens-before the start of the finalizer for that object.

When two operations lack a happens-before relationship, the JVM is free to reorder them. A data race occurs when a variable is written to by at least one thread and read by at least one other thread and the reads and writes lack a happens-before relationship. A correctly synchronized program is one that lacks data races. The JMM guarantees sequential consistency for correctly synchronized programs. Sequential consistency means that the result of any execution is the same as if the reads and writes on shared data by all threads were executed in some sequential order, and the operations of each individual thread appear in this sequence in the order specified by its program [Tanenbaum 2003]. In other words:

- 1. Take the read and write operations performed by each thread and put them in the order the thread executes them (thread order).
- 2. Interleave the operations in some way allowed by the happens-before relationships to form an execution order.
