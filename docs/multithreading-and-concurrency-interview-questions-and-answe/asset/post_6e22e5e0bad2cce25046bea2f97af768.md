
## MULTITHREADING AND CONCURRENCY INTERVIEW QUESTIONS AND ANSWERS
### BOOSTING YOUR JAVA CAREER

![](img/d1246458559a6a04be99a67bb619c297_0_0.png)

## Multithreading and Concurrency Questions

## Contents

- 1 MultiThreading Questions .................................................................... 1
- 1.1 What do we understand by the term concurrency? .................................... 1
- 1.2 What is the difference between processes and threads? .................................... 1
- 1.3 In Java, what is a process and a thread? .................................... 1
- 1.4 What is a scheduler? .................................... 1
- 1.5 How many threads does a Java program have at least? .................................... 1
- 1.6 How can a Java application access the current thread? .................................... 1
- 1.7 What properties does each Java thread have? .................................... 2
- 1.8 What is the purpose of thread groups? .................................... 2
- 1.9 What states can a thread have and what is the meaning of each state? .................................... 2
- 1.10 How do we set the priority of a thread? .................................... 2
- 1.11 How is a thread created in Java? .................................... 3
- 1.12 How do we stop a thread in Java? .................................... 3
- 1.13 Why should a thread not be stopped by calling its method stop()? .................................... 4
- 1.14 Is it possible to start a thread twice? .................................... 4
- 1.15 What is the output of the following code? .................................... 4
- 1.16 What is a daemon thread? .................................... 4
- 1.17 Is it possible to convert a normal user thread into a daemon thread after it has been started? .................................... 5
- 1.18 What do we understand by busy waiting? .................................... 5
- 1.19 How can we prevent busy waiting? .................................... 5
- 1.20 Can we use Thread.sleep() for real-time processing? .................................... 6
- 1.21 How can a thread be woken up that has been put to sleep before using Thread.sleep()? .................................... 6
- 1.22 How can a thread query if it has been interrupted? .................................... 6
- 1.23 How should an InterruptedException be handled? .................................... 6
- 1.24 After having started a child thread, how do we wait in the parent thread for the termination of the child thread? .................................... 7
- 1.25 What is the output of the following program? .................................... 7
- 1.26 What happens when an uncaught exception leaves the run() method? .................................... 7
- 1.27 What is a shutdown hook? .................................... 8
- 1.28 For what purposes is the keyword synchronized used? .................................... 8
- 1.29 What intrinsic lock does a synchronized method acquire? .................................... 8
- 1.30 Can a constructor be synchronized? ........................ 8
- 1.31 Can primitive values be used for intrinsic locks? ......... 8
- 1.32 Are intrinsic locks reentrant? .......................... 8
- 1.33 What do we understand by an atomic operation? ........... 9
- 1.34 Is the statement c++ atomic? ............................ 9
- 1.35 What operations are atomic in Java? ..................... 9
- 1.36 Is the following implementation thread-safe? .............. 9
- 1.37 What do we understand by a deadlock? .................... 9
- 1.38 What are the requirements for a deadlock situation? ..... 10
- 1.39 Is it possible to prevent deadlocks at all? .............. 10
- 1.40 Is it possible to implement a deadlock detection? ......... 10
- 1.41 What is a liveness? ..................................... 10
- 1.42 What do we understand by thread starvation? ............. 10
- 1.43 Can a synchronized block cause thread starvation? ......... 10
- 1.44 What do we understand by the term race condition? ........ 11
- 1.45 What do we understand by fair locks? .................... 11
- 1.46 Which two methods that each object inherits from java.lang.Object can be used to implement a simple producer/consumer scenario? ........................ 11
- 1.47 What is the difference between notify() and notifyAll()? .. 11
- 1.48 How it is determined which thread wakes up by calling notify()? ..... 11
- 1.49 Is the following code that retrieves an integer value from some queue implementation correct? ..... 11
- 1.50 Is it possible to check whether a thread holds a monitor lock on some given object? ..... 12
- 1.51 What does the method Thread.yield() do? ................. 12
- 1.52 What do you have to consider when passing object instances from one thread to another? ..... 12
- 1.53 Which rules do you have to follow in order to implement an immutable class? ..... 12
- 1.54 What is the purpose of the class java.lang.ThreadLocal? ... 13
- 1.55 What are possible use cases for java.lang.ThreadLocal? .... 13
- 1.56 Is it possible to improve the performance of an application by the usage of multi-threading? Name some examples. ..... 13
- 1.57 What do we understand by the term scalability? .......... 13
- 1.58 Is it possible to compute the theoretical maximum speed up for an application by using multiple processors? ..... 13
- 1.59 What do we understand by lock contention? ............... 13
- 1.60 Which techniques help to reduce lock contention? ......... 14
- 1.61 Which technique to reduce lock contention can be applied to the following code? ..... 14
- 1.62 Explain by an example the technique lock splitting..... 14
- 1.63 What kind of technique for reducing lock contention is used by the SDK class ReadWriteLock? ..... 14
- 1.64 What do we understand by lock striping? ............... 15
- 1.65 What do we understand by a CAS operation? ............. 15
- 1.66 Which Java classes use the CAS operation? .............. 15
- 1.67 Provide an example why performance improvements for single-threaded applications can cause performance degradation for multi-threaded applications. . . . . . . . . . . . . . . . . . . . . 15
- 1.68 Is object pooling always a performance improvement for multi-threaded applications? . . . . . . . . . . . . . . . . . . . . 15
- 1.69 What is the relation between the two interfaces Executor and ExecutorService? . . . . . . . . . . . . . . . . . . . . 16
- 1.70 What happens when you submit() a new task to an ExecutorService instance whose queue is already full? . . . . . . . . . . . . . . . . . . . . 16
- 1.71 What is a ScheduledExecutorService? . . . . . . . . . . . . . . . . . . . . 16
- 1.72 Do you know an easy way to construct a thread pool with 5 threads that executes some tasks that return a value? . . . . . . . . . . . . . . . . . . . . 16
- 1.73 What is the difference between the two interfaces Runnable and Callable? . . . . . . . . . . . . . . . . . . . . 16
- 1.74 Which are use cases for the class java.util.concurrent.Future? . . . . . . . . . . . . . . . . . . . . 17
- 1.75 What is the difference between HashMap and Hashtable particularly with regard to thread-safety? . . . . . . . . . . . . . . . . . . . . 17
- 1.76 Is there a simple way to create a synchronized instance of an arbitrary implementation of Collection, List or Map? . . . . . . . . . . . . . . . . . . . . 17
- 1.77 What is a semaphore? . . . . . . . . . . . . . . . . . . . . 17
- 1.78 What is a CountDownLatch? . . . . . . . . . . . . . . . . . . . . 17
- 1.79 What is the difference between a CountDownLatch and a CyclicBarrier? . . . . . . . . . . . . . . . . . . . . 17
- 1.80 What kind of tasks can be solved by using the Fork/Join framework? . . . . . . . . . . . . . . . . . . . . 18
- 1.81 Is it possible to find the smallest number within an array of numbers using the Fork/Join-Framework? . . . . . . . . . . . . . . . . . . . . 18
- 1.82 What is the difference between the two classes RecursiveTask and RecursiveAction? . . . . . . . . . . . . . . . . . . . . 18
- 1.83 Is it possible to perform stream operations in Java 8 with a thread pool? . . . . . . . . . . . . . . . . . . . . 18
- 1.84 How can we access the thread pool that is used by parallel stream operations? . . . . . . . . . . . . . . . . . . . . 18
