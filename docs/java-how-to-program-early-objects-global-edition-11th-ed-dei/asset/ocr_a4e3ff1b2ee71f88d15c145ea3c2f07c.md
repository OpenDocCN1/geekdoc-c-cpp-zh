+   - Executors method newCachedThreadPool (p. 1023) returns an ExecutorService that creates new threads if no existing threads are available to reuse.
+   - ExecutorService method execute executes its Runnable sometime in the future. The method returns immediately from each invocation—the program does not wait for each task to finish.
+   - ExecutorService method shutdown (p. 1025) notifies the ExecutorService to stop accepting new tasks, but continues executing existing tasks and terminates when those tasks complete execution.

# Section 23.4 Thread Synchronization

+   - Thread synchronization (p. 1026) coordinates access to shared mutable data by multiple concurrent threads.
+   - By synchronizing threads, you can ensure that each thread accessing a shared object excludes all other threads from doing so simultaneously—this is called mutual exclusion (p. 1026).
+   - A common way to perform synchronization is to use Java's built-in monitors. Every object has a monitor and a monitor lock (p. 1026). The monitor ensures that its object's monitor lock is held by a maximum of only one thread at any time, and thus can be used to enforce mutual exclusion.
+   - If an operation requires the executing thread to hold a lock while the operation is performed, a thread must acquire the lock (p. 1026) before it can proceed with the operation. Any other threads attempting to perform an operation that requires the same lock will be blocked until the first thread releases the lock, at which point the blocked threads may attempt to acquire the lock.
+   - To specify that a thread must hold a monitor lock to execute a block of code, the code should be placed in a synchronized statement (p. 1026). Such code is said to be guarded by the monitor lock.
+   - The synchronized statements are declared using the synchronized keyword:

```
synchronized (object) {
   statements
}
```

where object is the object whose monitor lock will be acquired; object is normally this if it's the object in which the synchronized statement appears.

+   - Java also allows synchronized methods (p. 1027). Before executing a synchronized instance method must acquire the lock on the object that's used to call the method. Similarly, a static synchronized method must acquire the lock on a Class object that represents the class in which the method is declared. A Class object is the execution-time representation of a class that the JVM has loaded into memory.
+   - ExecutorService method awaitTermination (p. 1031) forces a program to wait for threads to terminate. It returns to its caller either when all tasks executing in the ExecutorService complete or when the specified timeout elapses. If all tasks complete before the timeout elapses, the method returns true; otherwise, it returns false.
+   - You can simulate atomicity (p. 1032) by ensuring that only one thread performs a set of operations at a time. Atomicity can be achieved by synchronized statements or synchronized methods.
+   - When you share immutable data across threads, you should declare the corresponding data fields final to indicate that the variables' values will not change after they're initialized.

# Section 23.5 Producer/Consumer Relationship without Synchronization

+   - In a multithreaded producer/consumer relationship (p. 1034), a producer thread generates data and places it in a shared object called a buffer. A consumer thread reads data from the buffer.
+   - Operations on a buffer data shared by a producer and a consumer should proceed only if the buffer is in the correct state. If the buffer is not full, the producer may produce; if the buffer is not empty, the consumer may consume. If the buffer is full when the producer attempts to write into