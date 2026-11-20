
chrous Fibonacci calculations. Finally, lines 49–52 calculate and display the percentage difference in execution time for the synchronous and asynchronous calculations.

## Program Outputs

On our quad-core computer, the synchronous calculations took a total of 7.122 seconds. Though the individual asynchronous calculations took approximately the same amount of time as the corresponding synchronous calculations, the total time for the asynchronous calculations was only 4.403 seconds, because the two calculations were actually performed in parallel. As you can see in the output, the synchronous calculations took 62% more time to complete, so asynchronous execution provided a significant performance improvement.

## 23.15 (Advanced) Fork/Join Framework

Java's concurrency APIs include the Fork/Join framework, which helps programmers parallelize algorithms. The framework is beyond the scope of this book. Experts tell us that most Java programmers will nevertheless benefit from the Fork/Join framework's use "behind the scenes" in the Java API and other third-party libraries. For example, the parallel capabilities of Java SE 8 streams are implemented using this framework.

The Fork/Join framework is particularly well suited to divide-and-conquer-style algorithms, such as the recursive merge sort that we implemented in Section 19.8. Recall that the recursive merge-sort algorithm sorts an array by splitting it into two equal-sized subarrays, sorting each subarray, then merging them into one larger array. Each subarray is sorted by performing the same algorithm on the subarray. For algorithms like merge sort, the Fork/Join framework can be used to create concurrent tasks so that they can be distributed across multiple processors and be truly performed in parallel—the details of assigning the tasks to different processors are handled for you by the framework. Exercises 23.20–23.21 ask you to further investigate the Fork/Join Framework and use it to reimplement the recursive merge sort and quicksort algorithms. Exercise 23.22 asks why you might not want to take the time and effort to reimplement the binary search algorithm with Fork/Join. To learn more about Fork/Join, see the following Oracle tutorial and other online tutorials:

```
https://docs.oracle.com/javase/tutorial/essential/concurrency/forkjoin.html
```

## 23.16 Wrap-Up

In this chapter, we presented Java's concurrency capabilities for enhancing application performance on multi-core systems. You learned the differences between concurrent and parallel execution. We discussed that Java makes concurrency available to you through multithreading. You also learned that the JVM itself creates threads to run a program, and that it also can create threads to perform housekeeping tasks such as garbage collection.

We discussed the life cycle of a thread and the states that a thread may occupy during its lifetime. Next, we presented the interface Runnable, which is used to specify a task that can execute concurrently with other tasks. This interface's run method is invoked by the thread executing the task. Then we showed how to use the Executor interface to manage the execution of Runnable objects via thread pools, which can reuse existing threads to eliminate the overhead of creating a new thread for each task and can improve performance by optimizing the number of threads to ensure that the processor stays busy.

You learned that when multiple threads share an object and one or more of them modify that object, indeterminate results may occur unless access to the shared object is managed properly. We showed you how to solve this problem via thread synchronization, which coordinates access to shared mutable data by multiple concurrent threads. You learned several techniques for performing synchronization—first with the built-in class ArrayBlockingQueue (which handles all the synchronization details for you), then with Java's built-in monitors and the synchronized keyword, and finally with interfaces Lock and Condition.

We discussed the fact that JavaFX GUIs are not thread safe, so all interactions with and modifications to the GUI must be performed in the JavaFX application thread. We also discussed the problems associated with performing long-running calculations in that thread. Then we showed how you can use class Task to perform long-running calculations in worker threads. You learned how to use a Task's properties to display the results of a Task in a GUI when the calculation completed and how to display intermediate results while the calculation was still in process.

We revisited the Arrays class's sort and parallelSort methods to demonstrate the benefit of using a parallel sorting algorithm on a multi-core processor. We used the Java SE 8 Date/Time API's Instant and Duration classes to time the sort operations.

You learned that Java SE 8 streams are easy to parallelize, enabling programs to benefit from enhanced performance on multi-core systems, and that to obtain a parallel stream, you simply invoke method parallel() on an existing stream.

We discussed the Callable and Future interfaces, which enable you to execute tasks that return results and to obtain those results, respectively. Then we presented an example of performing long-running tasks synchronously and asynchronously using Java SE 8's CompletableFuture class. In the next chapter, we introduce database-application development with Java's JDBC API.

## Summary

## Section 23.1 Introduction

- Two tasks that are operating concurrently are both making progress at once.
- Two tasks that are operating in parallel are executing simultaneously. In this sense, parallelism is a subset of concurrency. Today's multi-core computers have multiple processors that can perform tasks in parallel.
- Java makes concurrency available to you through the language and APIs.
- Java programs can have multiple threads of execution, where each thread has its own method-call stack and program counter, allowing it to execute concurrently with other threads. This capability is called multithreading.
- In a multithreaded application, threads can be distributed across multiple processors (if available) so that multiple tasks execute in parallel and the application can operate more efficiently.
- The JVM creates threads to run a program and for housekeeping tasks such as garbage collection.
- Multithreading can also increase performance on single-processor systems—when one thread cannot proceed (because, for example, it's waiting for the result of an I/O operation), another can use the processor.
- The vast majority of programmers should use existing collection classes and interfaces from the concurrency APIs that manage synchronization for you.

## Section 23.2 Thread States and Life Cycle

- A new thread begins its life cycle in the new state (p. 1019). When the program starts the thread, it's placed in the runnable state. A thread in the runnable state is considered to be executing its task.
- A runnable thread transitions to the waiting state (p. 1019) to wait for another thread to perform a task. A waiting thread transitions to runnable when another thread notifies it to continue executing.
- A runnable thread can enter the timed waiting state (p. 1019) for a specified interval of time, transitioning back to runnable when that time interval expires or when the event it's waiting for occurs.
- A runnable thread can transition to the timed waiting state if it provides an optional wait interval when it's waiting for another thread to perform a task. Such a thread will return to the runnable state when it's notified by another thread or when the timed interval expires.
- A sleeping thread (p. 1019) remains in the timed waiting state for a designated period of time, after which it returns to the runnable state.
- A runnable thread transitions to the blocked state (p. 1019) when it attempts to perform a task that cannot be completed immediately and the thread must temporarily wait until that task completes. At that point, the blocked thread transitions to the runnable state, so it can resume execution.
- A runnable thread enters the terminated state (p. 1019) when it successfully completes its task or otherwise terminates (perhaps due to an error).
- At the operating-system level, the runnable state (p. 1020) encompasses two separate states. When a thread first transitions to the runnable state from the new state, it's in the ready state (p. 1020). A ready thread enters the running state (p. 1020) when the operating system dispatches it.
- Most operating systems allot a quantum (p. 1020) in which a thread performs its task. When this expires, the thread returns to the ready state and another thread is assigned to the processor.
- Thread scheduling determines which thread to dispatch based on thread priorities.
- The job of an operating system's thread scheduler (p. 1020) is to determine which thread runs next.
- When a higher-priority thread enters the ready state, the operating system generally preempts the currently running thread (an operation known as preemptive scheduling (p. 1021)).
- Depending on the operating system, higher-priority threads could postpone—possibly indefinitely (p. 1021)—the execution of lower-priority threads.

## Section 23.3 Creating and Executing Threads with the Executor Framework

- A Runnable (p. 1021) object represents a task that can execute concurrently with other tasks.
- Interface Runnable declares method run (p. 1021) in which you place the code that defines the task to perform. The thread executing a Runnable calls method run to perform the task.
- A program will not terminate until its last thread completes execution.
- You cannot predict the order in which threads will be scheduled, even if you know the order in which they were created and started.
- Use the Executor interface (p. 1021) to manage the execution of Runnable objects. An Executor object typically creates and manages a group of threads—called a thread pool (p. 1021). Executors (p. 1022) can reuse existing threads and can improve performance by optimizing the number of threads to ensure that the processor stays busy.
- Executor method execute (p. 1021) receives a Runnable and assigns it to an available thread in a thread pool. If there are none, the Executor creates a new thread or waits for one to become available.
- Interface ExecutorService (of package java.util.concurrent; p. 1022) extends interface Executor and declares other methods for managing the life cycle of an Executor. An object that implements the ExecutorService interface can be created using static methods declared in class Executors (of package java.util.concurrent).
