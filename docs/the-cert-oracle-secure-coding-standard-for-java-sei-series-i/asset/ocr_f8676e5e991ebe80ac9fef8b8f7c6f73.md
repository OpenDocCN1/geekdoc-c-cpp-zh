The atomic classes expose commonly needed functionality to the programmer while providing efficient classes execution by taking advantage of the *compare-and-swap* instruction(s) provided by modern processors. For example, the `AtomicInteger.incrementAndGet()` method supports atomic increment of a variable. Other high-level methods such as `java.util.concurrent.atomic.Atomic*.compareAndSet()` (where the asterisk can be, for example, an `Integer`, `Long`, or `Boolean`) also provide a clean abstract interface for programmers while making efficient use of processor facilities.

The `java.util.concurrent` utilities are preferred over traditional synchronization primitives such as the `synchronized` keyword and volatile variables because the utilities abstract away the underlying details, provide a cleaner and less error-prone API, are easier to scale, and can be enforced using policies.

# The Executor Framework

The `java.util.concurrent` package provides a mechanism for concurrent execution of tasks through use of the executor framework. A task is a logical unit of work encapsulated by a class that implements `Runnable` or `Callable`. The executor framework decouples task submission from low-level scheduling and thread management details. It also provides a thread pool mechanism that allows a system to degrade gracefully when presented with more requests than the system can handle simultaneously.

The core interface of the framework is the `Executor` interface. It is extended by the `ExecutorService` interface, which provides facilities for thread pool termination and for obtaining return values of tasks. The `ExecutorService` interface is further extended by the `ScheduledExecutorService` interface, which provides a mechanism for running tasks either periodically or after some delay. The `Executors` class provides several factory and utility methods that provide commonly used configurations of `Executor`, `ExecutorService`, and other related interfaces. For example, the `Executors.newFixedThreadPool()` method returns a fixed-size thread pool with an upper limit on the number of concurrently executing tasks and maintains an unbounded queue for holding tasks while the thread pool is full. The base (actual) implementation of the thread pool is provided by the `ThreadPoolExecutor` class. This class can be instantiated to customize the task execution policy.

# Explicit Locking

The `ReentrantLock` class from the `java.util.concurrent` package provides additional features that are missing from intrinsic locks. For example, the `ReentrantLock.tryLock()` method returns immediately when another thread is already holding the lock. The JMM semantics for acquiring and releasing a `ReentrantLock` are identical to those for acquiring and releasing an intrinsic lock.

# Principle of Least Privilege

According to the principle of least privilege, every program and every user of the system should operate using the least set of privileges necessary to complete their particular task [Saltzer 1974, Saltzer 1975]. The *Build Security In* website [DHS 2006] provides additional