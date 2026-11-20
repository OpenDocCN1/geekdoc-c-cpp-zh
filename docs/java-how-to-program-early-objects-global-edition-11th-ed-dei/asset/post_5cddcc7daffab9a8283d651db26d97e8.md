
```text
Producer writes 4 (buffer cells occupied: 1)
buffer cells:   4   2   3
---------------
R       W

Producer writes 5 (buffer cells occupied: 2)
buffer cells:   4   5   3
---------------
R       W

Consumer reads 4 (buffer cells occupied: 1)
buffer cells:   4   5   3
---------------
R       W

Producer writes 6 (buffer cells occupied: 2)
buffer cells:   4   5   6
---------------
W       R

Producer writes 7 (buffer cells occupied: 3)
buffer cells:   7   5   6
---------------
WR

Consumer reads 5 (buffer cells occupied: 2)
buffer cells:   7   5   6
---------------
W       R

Producer writes 8 (buffer cells occupied: 3)
buffer cells:   7   8   6
---------------
WR

Consumer reads 6 (buffer cells occupied: 2)
buffer cells:   7   8   6
---------------
R       W

Consumer reads 7 (buffer cells occupied: 1)
buffer cells:   7   8   6
---------------
R       W

Producer writes 9 (buffer cells occupied: 2)
buffer cells:   7   8   9
---------------
W       R

Consumer reads 8 (buffer cells occupied: 1)
buffer cells:   7   8   9
---------------
W       R

Consumer reads 9 (buffer cells occupied: 0)
buffer cells:
7 8 9
--
WR
Producer writes 10 (buffer cells occupied: 1)
buffer cells:
10 8 9
--
R W
Producer done producing
Terminating Producer
Consumer reads 10 (buffer cells occupied: 0)
buffer cells:
10 8 9
--
WR
Consumer read values totaling: 55
Terminating Consumer
```

Fig. 23.19 | Producer and Consumer threads correctly manipulating a circular buffer. (Part 4 of 4.)

Each time the Producer writes a value or the Consumer reads a value, the program outputs a message indicating the action performed (a read or a write), the contents of buffer, and the location of writeIndex and readIndex. In the output of Fig. 23.19, the Producer first writes the value 1. The buffer then contains the value 1 in the first cell and the value -1 (the default value that we use for output purposes) in the other two cells. The write index is updated to the second cell, while the read index stays at the first cell. Next, the Consumer reads 1. The buffer contains the same values, but the read index has been updated to the second cell. The Consumer then tries to read again, but the buffer is empty and the Consumer is forced to wait. Only once in this execution of the program was it necessary for either thread to wait.

## 23.9 (Advanced) Producer/Consumer Relationship: The Lock and Condition Interfaces

Though the synchronized keyword provides for most basic thread-synchronization needs, Java provides other tools to assist in developing concurrent programs. In this section, we discuss the Lock and Condition interfaces. These interfaces give you more precise control over thread synchronization, but are more complicated to use. Only the most advanced programmers should use these interfaces.

### Interface Lock and Class ReentrantLock

Any object can contain a reference to an object that implements the Lock interface (of package java.util.concurrent.locks). A thread calls the Lock's lock method (analogous to entering a synchronized block) to acquire the lock. Once a Lock has been obtained by one thread, the Lock object will not allow another thread to obtain the Lock until the first thread releases the Lock (by calling the Lock's unlock method—analogous to exiting a synchronized block). If several threads are trying to call method lock on the same Lock object at the same time, only one of these threads can obtain the lock—all the others are placed in the waiting state for that lock. When a thread calls method unlock, the lock on the object is released and a waiting thread attempting to acquire the object proceeds.

> **Error-Prevention Tip 23.4** Place calls to Lock method unlock in a finally block. If an exception is thrown, unlock must still be called or deadlock could occur.

Class ReentrantLock (of package java.util.concurrent.locks) is a basic implementation of the Lock interface. The constructor for a ReentrantLock takes a boolean argument that specifies whether the lock has a fairness policy. If the argument is true, the ReentrantLock’s fairness policy is the “longest-waiting thread will acquire the lock when it’s available.” Such a fairness policy guarantees that indefinite postponement (also called starvation) cannot occur. If the fairness policy argument is set to false, there’s no guarantee as to which waiting thread will acquire the lock when it’s available.

> **Software Engineering Observation 23.6** Using a ReentrantLock with a fairness policy avoids indefinite postponement.

> **Performance Tip 23.5** In most cases, a non-fair lock is preferable, because using a fair lock can decrease program performance.

### Condition Objects and Interface Condition

If a thread that owns a Lock determines that it cannot continue with its task until some condition is satisfied, the thread can wait on a condition object. Using Lock objects allows you to explicitly declare the condition objects on which a thread may need to wait. For example, in the producer/consumer relationship, producers can wait on one object and consumers can wait on another. This is not possible when using the synchronized keywords and an object’s built-in monitor lock.

Condition objects are associated with a specific Lock and are created by calling a Lock’s newCondition method, which returns an object that implements the Condition interface (package java.util.concurrent.locks). To wait on a Condition, the thread can call its await method (analogous to Object method wait). This immediately releases the associated Lock and places the thread in the waiting state for this Condition. Other threads can then try to obtain the Lock.

When a runnable thread completes a task and determines that the waiting thread can now continue, the runnable thread can call Condition method signal (analogous to Object method notify) to allow a thread in that Condition’s waiting state to return to the runnable state. At this point, the thread that transitioned from the waiting state to the runnable state can attempt to reacquire the Lock. Even if it’s able to reacquire the Lock, the thread still might not be able to perform its task at this time—in which case the thread can call the Condition’s await method to release the Lock and reenter the waiting state. If a thread calls Condition method signalAll() (analogous to Object method notifyAll()), then all the threads waiting for that condition transition to the runnable state and become eligible to reacquire the Lock. Only one of those threads can obtain the Lock on the object—the others will wait until the Lock becomes available again. If the Lock has a fairness policy, the longest-waiting thread acquires the Lock. When a thread is finished with a shared object, it must call method unlock to release the lock.

> **Error-Prevention Tip 23.5**
> When multiple threads manipulate a shared object using locks, ensure that if one thread calls method await to enter the waiting state for a condition object, a separate thread eventually will call Condition method signal to transition the thread waiting on the condition object back to the runnable state. If multiple threads may be waiting on the condition object, a separate thread can call Condition method signalAll() as a safeguard to ensure that all the waiting threads have another opportunity to perform their tasks. If this is not done, starvation might occur.

> **Common Programming Error 23.2**
> An IllegalMonitorStateException occurs if a thread issues an await, a signal, or a signalAll() on a Condition object that was created from a ReentrantLock without having acquired the lock for that Condition object.

### Lock and Condition vs. the synchronized Keyword

In some applications, using Lock and Condition objects may be preferable to using the synchronized keyword. Locks allow you to interrupt waiting threads or to specify a timeout for waiting to acquire a lock, which is not possible using the synchronized keyword. Also, a lock is not constrained to be acquired and released in the same block of code, which is the case with the synchronized keyword. Condition objects allow you to specify multiple conditions on which threads may wait. Thus, it's possible to indicate to waiting threads that a specific condition object is now true by calling signal or signalAll() on that Condition object. With synchronized, there's no way to explicitly state the condition on which threads are waiting, and thus there's no way to notify threads waiting on one condition that they may proceed without also signaling threads waiting on any other conditions. There are other possible advantages to using Lock and Condition objects, but generally it's best to use the synchronized keyword unless your application requires advanced synchronization capabilities.

> **Software Engineering Observation 23.7**
> Think of Lock and Condition as an advanced version of synchronized. Lock and Condition support timed waits, interruptible waits and multiple Condition queues per Lock—if you do not need one of these features, you do not need Lock and Condition.

> **Error-Prevention Tip 23.6**
> Using interfaces Lock and Condition is error prone—unlock is not guaranteed to be called, whereas the monitor in a synchronized statement will always be released when the statement completes execution. Of course, you can guarantee that unlock will be called if it's placed in a finally block, as we do in Fig. 23.20.
