![](bbox=[0.21, 0.1, 0.79, 0.19])

FIGURE 3.8 An example of a linearizable execution by two threads operating on two FIFO queues.

2. Although locking is not mandated (and actually it should be avoided for performance reasons), locking down an object while a method is performed is the equivalent of having its effect take place instantaneously as far as everyone else is concerned. The simplest thing is to use locking mechanisms, and for this reason these are explored in the following sections.

Every linearizable execution is sequentially consistent, but the reverse is not true. An example of a linearizable execution is shown in Fig. 3.8.

In the following sections we will explore two locking mechanisms that, although equivalent in functionality, promote dramatically different paradigms for synchronizing threads. Also in Section 3.8 we describe the memory consistency model that C++11 is introduced.

# 3.6 Semaphores

A semaphore is a software abstraction proposed by the late Dutch computer scientist Edsger Dijkstra that supports two atomic operations:

+   - P³ or lock.
+   - V or unlock.

Various semaphore implementations use different naming conventions for replacing the cryptic P and V (e.g., lock_unlock and acquire_release are popular choices), but the semantics remain the same according to the type of semaphore implemented: binary semaphore or counting.

A binary semaphore has a state indicating whether it is locked or unlocked. Here is what happens when a threads call P or V:

+   - P. If the semaphore is unlocked, it becomes locked and the call returns, allowing the thread to continue. If the semaphore is locked, then the thread is blocked and placed in a queue Q of waiting threads.
+   - V. If the semaphore's queue is empty, the semaphore becomes unlocked. Otherwise, a thread T is dequeued from Q and allowed to continue execution. Effec-