
Line 46 sets occupied to false to indicate that buffer is now empty (i.e., a Consumer cannot read the value, but a Producer can place another value in buffer), line 48 calls method displayState to indicate that the consumer is reading and line 50 invokes method notifyAll. If any threads are in the waiting state for the lock on this SynchronizedBuffer object, they enter the runnable state and can now attempt to reacquire the lock. Method notifyAll returns immediately, then method get returns the value of buffer to its caller. When method get returns, the lock on the SynchronizedBuffer object is implicitly released.

> **Error-Prevention Tip 26.3**
> Always invoke method wait in a loop that tests the condition the task is waiting on. It’s possible that a thread will reenter the runnable state (via a timed wait or another thread calling notifyAll) before the condition is satisfied. Testing the condition again ensures that the thread will not erroneously execute if it was notified early.

### Testing Class SynchronizedBuffer

Class SharedBufferTest2 (Fig. 26.17) is similar to class SharedBufferTest (Fig. 26.13). SharedBufferTest2 contains method main (lines 8–24), which launches the application. Line 11 creates an ExecutorService to run the Producer and Consumer tasks. Line 14 creates a SynchronizedBuffer object and assigns its reference to Buffer variable sharedLocation. This object stores the data that will be shared between the Producer and Consumer. Lines 16–17 display the column heads for the output. Lines 20–21 execute a Producer and a Consumer. Finally, line 23 calls method shutdown to end the application when the Producer and Consumer complete their tasks. When method main ends (line 24), the main thread of execution terminates.

```java
// Fig. 26.17: SharedBufferTest2.java
// Two threads correctly manipulating a synchronized buffer.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class SharedBufferTest2
{
   public static void main( String[] args )
   {
      // create a newCachedThreadPool
      ExecutorService application = Executors.newCachedThreadPool();

      // create SynchronizedBuffer to store ints
      Buffer sharedLocation = new SynchronizedBuffer();

      System.out.printf( "%-40s%s\t\t%s\n%-40s%s\n\n", "Operation",
         "Buffer", "Occupied", "----------", "------\t\t--------" );

      // execute the Producer and Consumer tasks
      application.execute( new Producer( sharedLocation ) );
      application.execute( new Consumer( sharedLocation ) );
   }
}
```

Fig. 26.17 Two threads correctly manipulating a synchronized buffer. (Part 1 of 3.)

```java
application.shutdown();
} // end main
} // end class SharedBufferTest2
```

| Operation | Buffer | Occupied |
|---|---|---|
| Consumer tries to read.<br>Buffer empty. Consumer waits. | -1 | false |
| Producer writes 1 | 1 | true |
| Consumer reads 1 | 1 | false |
| Consumer tries to read.<br>Buffer empty. Consumer waits. | 1 | false |
| Producer writes 2 | 2 | true |
| Consumer reads 2 | 2 | false |
| Producer writes 3 | 3 | true |
| Consumer reads 3 | 3 | false |
| Producer writes 4 | 4 | true |
| Producer tries to write.<br>Buffer full. Producer waits. | 4 | true |
| Consumer reads 4 | 4 | false |
| Producer writes 5 | 5 | true |
| Consumer reads 5 | 5 | false |
| Producer writes 6 | 6 | true |
| Producer tries to write.<br>Buffer full. Producer waits. | 6 | true |
| Consumer reads 6 | 6 | false |
| Producer writes 7 | 7 | true |
| Producer tries to write.<br>Buffer full. Producer waits. | 7 | true |
| Consumer reads 7 | 7 | false |
| Producer writes 8 | 8 | true |
| Consumer reads 8 | 8 | false |
| Consumer tries to read.<br>Buffer empty. Consumer waits. | 8 | false |
| Producer writes 9 | 9 | true |
| Consumer reads 9 | 9 | false |
| Consumer tries to read.<br>Buffer empty. Consumer waits. | 9 | false |
| Producer writes 10 | 10 | true |
| Consumer reads 10 | 10 | false |

Producer done producing
Terminating Producer
Consumer read values totaling 55
Terminating Consumer

Fig. 26.17 Two threads correctly manipulating a synchronized buffer. (Part 3 of 3.)

Study the outputs in Fig. 26.17. Observe that every integer produced is consumed exactly once—no values are lost, and no values are consumed more than once. The synchronization ensures that the Producer produces a value only when the buffer is empty and the Consumer consumes only when the buffer is full. The Producer always goes first, the Consumer waits if the Producer has not produced since the Consumer last consumed, and the Producer waits if the Consumer has not yet consumed the value that the Producer most recently produced. Execute this program several times to confirm that every integer produced is consumed exactly once. In the sample output, note the highlighted lines indicating when the Producer and Consumer must wait to perform their respective tasks.

## 26.8 Producer/Consumer Relationship: Bounded Buffers

The program in Section 26.7 uses thread synchronization to guarantee that two threads manipulate data in a shared buffer correctly. However, the application may not perform optimally. If the two threads operate at different speeds, one of them will spend more (or most) of its time waiting. For example, in the program in Section 26.7 we share a single integer variable between the two threads. If the Producer thread produces values faster than the Consumer can consume them, then the Producer thread waits for the Consumer, because there are no other locations in the buffer in which to place the next value. Similarly, if the Consumer consumes values faster than the Producer produces them, the Consumer waits until the Producer places the next value in the shared buffer. Even when we have threads that operate at the same relative speeds, those threads may occasionally become “out of sync” over a period of time, causing one of them to wait for the other. We cannot make assumptions about the relative speeds of concurrent threads—interactions that occur with the operating system, the network, the user and other components can cause the threads to operate at different and ever-changing speeds. When this happens, threads wait. When threads wait excessively, programs become less efficient, interactive programs become less responsive and applications suffer longer delays.

### Bounded Buffers

To minimize the amount of waiting time for threads that share resources and operate at the same average speeds, we can implement a bounded buffer that provides a fixed number of buffer cells into which the Producer can place values, and from which the Consumer can retrieve those values. (In fact, we’ve already done this with the ArrayBlockingQueue class in Section 26.6.) If the Producer temporarily produces values faster than the Consumer can consume them, the Producer can write additional values into the extra buffer cells, if any are available. This capability enables the Producer to perform its task even though the Consumer is not ready to retrieve the current value being produced. Similarly, if the Consumer consumes values faster than the Producer produces new values, the Consumer can read additional values (if there are any) from the buffer. This enables the Consumer to keep busy even though the Producer is not ready to produce additional values.

Even a bounded buffer is inappropriate if the Producer and the Consumer operate consistently at different speeds. If the Consumer always executes faster than the Producer, then a buffer containing one location is enough. Additional locations would simply waste memory. If the Producer always executes faster, only a buffer with an “infinite” number of locations would be able to absorb the extra production. However, if the Producer and Consumer execute at about the same average speed, a bounded buffer helps to smooth the effects of any occasional speeding up or slowing down in either thread’s execution.

The key to using a bounded buffer with a Producer and Consumer that operate at about the same speed is to provide the buffer with enough locations to handle the anticipated “extra” production. If, over a period of time, we determine that the Producer often produces as many as three more values than the Consumer can consume, we can provide a buffer of at least three cells to handle the extra production. Making the buffer too small would cause us to wait longer; making the buffer too large would waste memory.

**Performance Tip 26.3** Even when using a bounded buffer, it’s possible that a producer thread could fill the buffer, which would force the producer to wait until a consumer consumed a value to free an element in the buffer. Similarly, if the buffer is empty at any given time, a consumer thread must wait until the producer produces another value. The key to using a bounded buffer is to optimize the buffer size to minimize the amount of thread wait time, while not wasting space.

### Bounded Buffers Using ArrayBlockingQueue

The simplest way to implement a bounded buffer is to use an ArrayBlockingQueue for the buffer so that all of the synchronization details are handled for you. This can be done by modifying the example from Section 26.6 to pass the desired size of the bounded buffer into the ArrayBlockingQueue constructor. Rather than repeat our previous ArrayBlockingQueue example with a different size, we instead present an example that illustrates how you can build a bounded buffer yourself. Again, using an ArrayBlockingQueue will result in more maintainable and better-performing code. In Exercise 26.11, we ask you to reimplement this section’s example, using the Java Concurrency API techniques presented in Section 26.9.

### Implementing Your Own Bounded Buffer as a Circular Buffer

The program in Fig. 26.18 and Fig. 26.19 demonstrates a Producer and a Consumer accessing a bounded buffer with synchronization. Again, we reuse interface Buffer and classes
