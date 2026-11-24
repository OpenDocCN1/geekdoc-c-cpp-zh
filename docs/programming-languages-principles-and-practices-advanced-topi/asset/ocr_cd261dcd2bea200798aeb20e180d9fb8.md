```
class Queue{
    ...
    synchronized public Object dequeue(){
        if (empty()) throw EmptyQueueException ;
    }
    ...

    synchronized public void enqueue(Object obj){ ... }
    ...
}
```

In Java, every object has a single lock (see Section 13.4) that is available to threads. When a thread attempts to execute a synchronized method of an object, it must first acquire the lock on the object. If the lock is in possession of another thread, it waits until the lock is available, acquires it, and then proceeds to execute the synchronized method. After exiting the method, it releases the lock before continuing its own execution.10 Thus, no two threads can be simultaneously executing any synchronized methods of the same object. (Unsynchronized methods are not affected.) This solves the preceding mutual exclusion problem.

There is one more thread mechanism in Java that we discuss here before considering an extended example: how to cause threads to wait for certain explicit conditions and then resume execution. For example, suppose that, in the previous queue example, we know that if dequeue is ever called, then an object will eventually exist for the calling thread to remove from the queue. Then, it is undesirable to generate an exception on an empty queue—the thread should simply wait for the object to appear in the queue.

If a condition is testable in the code for a synchronized method, a thread executing that method can be manually stalled by calling the wait() method of the object (wait is a method of class Object, so every object has this method). Once a thread is waiting for a certain condition, it also needs to be manually reawakened by another thread (typically, the thread that establishes the desired condition). This is done using either the notify() or the notifyAll() methods of the object. Note that each object in Java has a wait-list containing all threads that have called wait on this object, in some unspecified order. The notify() method will wake up only one (arbitrary) thread in this list, while notifyAll() will wake up all threads in the list. Typically, notifyAll() is used in preference to notify() since it is impossible to predict which thread will be awakened by notify(), and a thread in the wait-list may be waiting for a different condition than the one that has just been established.

Now let us reconsider the above queue example. Instead of generating an exception on an empty queue, the dequeue method should call wait, and the enqueue operation should call notifyAll, since it makes the queue nonempty:

10This is the simplest case; in fact, a thread can acquire multiple locks, or even the same lock multiple times; each synchronized exit releases only one "hold" on one lock.