blockingPut simply assigns its argument to buffer (line 11), and method blockingGet simply returns the value of buffer (line 18). As you'll see in Fig. 23.13, Unsynchronized-Buffer object is shared between the Producer and the Consumer.

# Fig. 23.12 UnsynchronizedBuffer.java

```
1 // Fig. 23.12: UnsynchronizedBuffer.java
2 // UnsynchronizedBuffer maintains the shared integer that is accessed by
3 // a producer thread and a consumer thread.
4 public class UnsynchronizedBuffer implements Buffer {
5 private int buffer = -1; // shared by producer and consumer threads
6
7 // place value into buffer
8 @Override
9 public void blockingPut(int value) throws InterruptedException {
10 System.out.printf("Producer writes\%2d\n", value);
11 buffer = value;
12 }
13
14 // return value from buffer
15 @Override
16 public int blockingGet() throws InterruptedException {
17 System.out.printf("Consumer reads\%2d\n", buffer);
18 return buffer;
19 }
20 }
```

Fig. 23.12 | UnsynchronizedBuffer maintains the shared integer that is accessed by a producer thread and a consumer thread. (Caution: The example of fig. 23.9–Fig. 23.13 is not thread safe.)

# Class SharedBufferTest

In SharedBufferTest (Fig. 23.13), line 10 creates an ExecutorService to execute the Producer and Consumer Runnables. Line 13 creates an UnsynchronizedBuffer and assigns it to Buffer variable sharedLocation. This object stores the data that the Producer and Consumer threads will share. Lines 22–23 create and execute the Producer and Consumer. The Producer and Consumer constructors are each passed the same Buffer object (sharedLocation), so each object refers to the same Buffer. These lines also implicitly launch the threads and call each Runnable's run method. Finally, line 25 calls method shutdown so that the application can terminate when the threads executing the Producer and Consumer complete their tasks and line 26 waits for the scheduled tasks to complete. When main terminates, the main thread of execution enters a terminated state.

# Fig. 23.13 SharedBufferTest.java

```
1 // Fig. 23.13: SharedBufferTest.java
2 // Application with two threads manipulating an unsynchronized buffer.
3 import java.util.concurrent.ExecutorService;
4 import java.util.concurrent.Executors;
5 import java.util.concurrent.TimeUnit;
6
```

Fig. 23.13 | Application with two threads manipulating an unsynchronized buffer—the italicized text in the output is our commentary, which is not part of the program's output. (Caution: The example of figs. 23.9–23.13 is not thread safe.) (Part 1 of 3.)