
```java
// create new thread pool
ExecutorService executorService = Executors.newCachedThreadPool();

// create BlockingBuffer to store ints
Buffer sharedLocation = new BlockingBuffer();

executorService.execute(new Producer(sharedLocation));
executorService.execute(new Consumer(sharedLocation));

executorService.shutdown();
executorService.awaitTermination(1, TimeUnit.MINUTES);
}
```

```
Producer writes 1    Buffer cells occupied: 1
Consumer reads 1     Buffer cells occupied: 0
Producer writes 2    Buffer cells occupied: 1
Consumer reads 2     Buffer cells occupied: 0
Producer writes 3    Buffer cells occupied: 1
Consumer reads 3     Buffer cells occupied: 0
Producer writes 4    Buffer cells occupied: 1
Consumer reads 4     Buffer cells occupied: 0
Producer writes 5    Buffer cells occupied: 1
Consumer reads 5     Buffer cells occupied: 0
Producer writes 6    Buffer cells occupied: 1
Consumer reads 6     Buffer cells occupied: 0
Producer writes 7    Buffer cells occupied: 1
Consumer reads 7     Buffer cells occupied: 0
Producer writes 8    Buffer cells occupied: 1
Consumer reads 8     Buffer cells occupied: 0
Producer writes 9    Buffer cells occupied: 1
Consumer reads 9     Buffer cells occupied: 0
Producer writes 10   Buffer cells occupied: 1

Producer done producing
Terminating Producer
Consumer reads 10    Buffer cells occupied: 0
Consumer read values totaling 55
Terminating Consumer
```

Fig. 23.15 Two threads manipulating a blocking buffer that properly implements the producer/consumer relationship. (Part 2 of 2.)

While methods put and take of ArrayBlockingQueue are properly synchronized, BlockingBuffer methods blockingPut and blockingGet (Fig. 23.14) are not declared to be synchronized. Thus, the statements performed in method blockingPut—the put operation (Fig. 23.14, line 15) and the output (lines 16–17)—are not atomic; nor are the statements in method blockingGet—the take operation (line 23) and the output (lines 24–25). So there’s no guarantee that each output will occur immediately after the corresponding put or take operation, and the outputs may appear out of order. Even if they do, the ArrayBlockingQueue object properly synchronizing access to the data, as evidenced by the fact that the sum of values read by the consumer is always correct.

## 23.7 (Advanced) Producer/Consumer Relationship with synchronized, wait, notify and notifyAll

[Note: This section is intended for *advanced* programmers who want to control synchronization.²] The previous example showed how multiple threads can share a single-element buffer in a thread-safe manner by using the `ArrayBlockingQueue` class that encapsulates the synchronization necessary to protect the shared mutable data. For educational purposes, we now explain how you can implement a shared buffer yourself using the synchronized keyword and methods of class `Object`. Using an `ArrayBlockingQueue` generally results in more-maintainable, better-performing code.

After identifying the shared mutable data and the synchronization policy (i.e., associating the data with a lock that guards it), the next step in synchronizing access to the buffer is to implement methods `blockingGet` and `blockingPut` as synchronized methods. This requires that a thread obtain the *monitor lock* on the `Buffer` object before attempting to access the buffer data, but it does not automatically ensure that threads proceed with an operation only if the buffer is in the proper state. We need a way to allow our threads to *wait*, depending on whether certain conditions are true. In the case of placing a new item in the buffer, the condition that allows the operation to proceed is that the *buffer is not full*. In the case of fetching an item from the buffer, the condition that allows the operation to proceed is that the *buffer is not empty*. If the condition is true, the operation proceeds; if it’s false, the thread must *wait* until it becomes true. When a thread is waiting on a condition, it’s removed from contention for the processor and placed into the *waiting state* and the lock it holds is released.

### Methods wait, notify and notifyAll

Object methods `wait`, `notify` and `notifyAll` can be used with conditions to make threads wait when they cannot perform their tasks. If a thread obtains the *monitor lock* on an object, then determines that it cannot continue with its task on that object until some condition is satisfied, the thread can call `Object` method `wait` on the synchronized object; this *releases the monitor lock* on the object, and the thread waits in the *waiting state* while the other threads try to enter the object’s synchronized statement(s) or method(s). When a thread executing a synchronized statement (or method) completes or satisfies the condition on which another thread may be waiting, it can call `Object` method `notify` on the synchronized object to allow a waiting thread to transition to the *runnable state* again. At this point, the thread that was transitioned from the *waiting state* to the *runnable state* can attempt to *reacquire the monitor lock* on the object. Even if the thread is able to reacquire the monitor lock, it still might not be able to perform its task at this time—in which case the thread will reenter the *waiting state* and implicitly *release the monitor lock*. If a thread calls `notifyAll` on the synchronized object, then *all* the threads waiting for the monitor lock become eligible to *reacquire the lock* (that is, they all transition to the *runnable state*).

Remember that *only one thread at a time* can obtain the monitor lock on the object—other threads that attempt to acquire the same monitor lock will be *blocked* until the monitor lock becomes available again (i.e., until no other thread is executing in a synchronized statement on that object).

- **Common Programming Error 23.1**
  It's an error if a thread issues a wait or a notifyAll on an object without having acquired a lock for it. This causes an IllegalMonitorStateException.

- **Error-Prevention Tip 23.2**
  It's a good practice to use notifyAll to notify waiting threads to become runnable. Doing so avoids the possibility that your program would forget about waiting threads, which would otherwise starve.

Figures 23.16 and 23.17 demonstrate a Producer and a Consumer accessing a shared buffer with synchronization. In this case, the Producer always produces a value first, the Consumer correctly consumes only after the Producer produces a value and the Producer correctly produces the next value only after the Consumer consumes the previous (or first) value. We reuse interface Buffer and classes Producer and Consumer from the example in Section 23.5, except that line 24 is removed from class Producer and class Consumer.

### Class SynchronizedBuffer

The synchronization is handled in class SynchronizedBuffer's blockingPut and blockingGet methods (Fig. 23.16). Thus, the Producer's and Consumer's run methods simply call the shared object's synchronized blockingPut and blockingGet methods. Again, we output messages from the synchronized methods for demonstration purposes only—I/O should not be performed in synchronized blocks, because it's important to minimize the amount of time that an object is "locked."

```
1 // Fig. 23.16: SynchronizedBuffer.java
2 // Synchronizing access to shared mutable data using Object
3 // methods wait and notifyAll.
4 public class SynchronizedBuffer implements Buffer {
5 private int buffer = -1; // shared by producer and consumer threads
6 private boolean occupied = false;
7
8 // place value into buffer
9 @Override
10 public synchronized void blockingPut( int value )
11 throws InterruptedException {
12 // while there are no empty locations, place thread in waiting state
13 while ( occupied ) {
14 // output information and buffer information, then wait
15 System.out.println( "Producer tries to write." ); // for demo only
16 displayState( "Buffer full. Producer waits." ); // for demo only
17 wait();
18 }
19
20 buffer = value; // set new buffer value
```

Fig. 23.16 Synchronizing access to shared mutable data using Object methods wait and notifyAll. (Part 1 of 2.)
