
(1) class Queue
(2) {
(3) ... synchronized public Object dequeue()
(4) { try // wait can generate InterruptedException
(5) { while (empty()) wait();
(6) ...
(7) }
(8) catch (InterruptedException e) // reset interrupt
(9) { Thread.currentThread().interrupt(); }
(10) }
(11) synchronized public void enqueue(Object obj)
(12) { // add obj into the queue
(13) ...
(14) notifyAll();
(15) }
(16) ...
(17) }

Two things deserve special mention here. First, a while loop is used on line 5 in dequeue, because empty() should be retested after a wake-up. Another thread may have already emptied the queue before this thread acquires the lock. Second, a call to wait() can generate an InterruptedException, which must be handled or rethrown. This exception will be generated if another thread calls interrupt() on a thread that is in the wait-queue, causing it to wake up and resume execution as though the exception occurred in the usual way.

We have noted previously that a call to interrupt() does not actually stop a thread from executing but sets a flag that can be tested by the thread code, so that it may perform cleanup before exiting. However, if a thread is waiting for a lock prior to executing a synchronized method, or is in a wait-list, then it is not executing and so cannot test for an interrupt. This problem is solved by having a call to interrupt() generate an exception if the thread is not currently executing and simultaneously wake the stalled thread. Also, the interrupt flag is cleared when the exception is generated. Thus, a thread typically will want to test for both the interrupt flag and InterruptedException, if it is to handle InterruptedException itself. Alternatively (and this is often the simplest), the synchronized method itself can handle the exception, in which case it is reasonable to reset the interrupt flag before exiting, as in line 9, so that the client thread can still discover that it has been interrupted. Then, the client thread code could be as follows:

```
class Remover implements Runnable{
public Remover(Queue q) {...}
public void run(){
while (Thread.currentThread().isInterrupted()){
... q.dequeue() ...
}
// perform some cleanup
} // and now exit
...
}
```

Note how the interrupt flag is set and tested by calls to the interrupt and isInterrupted methods of Thread.currentThread(). Indeed, currentThread is a static method of the Thread class (i.e., a class method) and must be called on the Thread class object, in which case it returns the current Thread object. This is necessary, since the run code inside a Runnable class has no way of identifying the actual thread that has been interrupted, but it will always be the currently executing thread.

## 13.3.2 A Bounded Buffer Example in Java

To finish our discussion of Java threads, we discuss in some detail a solution to the bounded buffer problem mentioned in Section 13.2. We will cast this problem as an input-output problem, with the producer reading characters from standard input and inserting them into the buffer, and the consumer removing characters from the buffer and writing them to standard output. To add interest to this example, we set the following additional requirements:

- The producer thread will continue to read until an end of file is encountered, whence it will exit.
- The consumer thread will continue to write until the producer has ended and no more characters remain in the buffer. Thus, the consumer should echo all the characters that the producer enters into the buffer.

The complete code for this Java program is given in Figure 13.6. We make the following explanatory remarks about this code.

```
(1) import java.io.*;

(2) class BoundedBuffer{

(3) public static void main(String[] args){
(4) Buffer buffer = new Buffer(5); // buffer has size 5
(5) Producer prod = new Producer(buffer);
(6) Consumer cons = new Consumer(buffer);
(7) Thread read = new Thread(prod);
(8) Thread write = new Thread(cons);
(9) read.start();
(10) write.start();
(11) try {
(12) read.join();
(13) write.join();
(14) }
(15) catch (InterruptedException e) {}
(16) }
(17) }

(18) class Buffer{
(19) private final char[] buf;
```

Figure 13.6 Java code for a bounded buffer problem (continues)

(continued)

```
(20) private int start = -1;
(21) private int end = -1;
(22) private int size = 0;
(23)
(24) public Buffer(int length){
(25) buf = new char[length];
(26) }
(27)
(28) public boolean more()
(29) { return size > 0; }
(30)
(31) public synchronized void put(char ch)
(32) { try {
(33) while (size == buf.length) wait();
(34) end = (end+1) % buf.length;
(35) buf[end] = ch;
(36) size++;
(37) notifyAll();
(38) }
(39) catch (InterruptedException e)
(40) { Thread.currentThread().interrupt(); }
(41) }
(42)
(43) public synchronized char get()
(44) { try {
(45) while (size == 0) wait();
(46) start = (start+1) % buf.length;
(47) char ch = buf[start];
(48) size--;
(49) notifyAll();
(50) return ch;
(51) }
(52) catch (InterruptedException e)
(53) { Thread.currentThread().interrupt(); }
(54) return 0;
(55) }
(56)
(57) }
```

Figure 13.6 Java code for a bounded buffer problem (continues)

```
(58)      public void run() {
(59)         while (!Thread.currentThread().isInterrupted())
(60)         {
(61)            char c = buffer.get();
(62)            System.out.print(c);
(63)         }
(64)         while(buffer.more()) // clean-up
(65)         {
(66)            char c = buffer.get();
(67)            System.out.print(c);
(68)         }
(69)      }

(70) class Producer implements Runnable{
(71)    private final Buffer buffer;
(72)    private final InputStreamReader in =
(73)        new InputStreamReader(System.in);

(74)    public Producer(Buffer b) { buffer = b; }

(75)    public void run() {
(76)        try {
(77)            while (!Thread.currentThread().isInterrupted()) {
(78)                int c = in.read();
(79)                if (c == -1) break; // -1 is end of file
(80)                buffer.put((char)c);
(81)            }
(82)        }
(83)        catch (IOException e) {}
(84) }
```

Figure 13.6 Java code for a bounded buffer problem

The main program creates a buffer of five characters, a reader (the producer) for the buffer and a writer (the consumer) that prints characters. Two threads are created, one for the producer and one for the consumer (so that three threads in all exist for this program, including the main thread). The main thread then waits for the reader to finish (line 12), and then interrupts the writer (line 13). (Since join can, like wait, generate InterruptedException, we must also handle this exception.)

The bounded buffer class itself uses an array to hold the characters, along with two indices that traverse the array in a circular fashion, keeping track of the last positions where insertions and removals took place (this is a standard implementation technique discussed in many data structures books). Both the put (insert) and get (remove) operations are synchronized to ensure mutual exclusion. The put operation delays a thread if the buffer is full (line 30), while the get operation delays a thread if the buffer is empty (line 41). As a result, both operations must handle the InterruptedException. Both also call notifyAll after performing their respective operations (lines 34 and 45).

The Producer class (lines 69–84) is relatively simple. Its run method checks for an interrupt—even though interrupt will never be called on its thread in this program, it is reasonable to write general code such as this. Its only other behavior is to check for an end of file (line 78, where EOF = -1), whence it exits.

The Consumer class is almost symmetrical to the Producer class. The major difference is that, when a Consumer is interrupted, we want to make sure that the buffer has been emptied before the Consumer exits. Thus, on reaching line 63, we know that the producer has finished, so we simply test for more characters in the buffer and write line 63 before exiting.

## 13.4 Semaphores

A semaphore is a mechanism to provide mutual exclusion and synchronization in a shared-memory model. It was first developed by E. W. Dijkstra in the mid-1960s and included in the languages Algol68 and PL/I. A semaphore is a shared integer variable that may be accessed only via three operations: InitSem, Signal, and Delay. The Delay operation tests the semaphore for a positive value, decrementing it if it is positive and suspending the calling process if it is zero or negative. The Signal operation tests whether processes are waiting, causing one of them to continue if so and incrementing the semaphore if not. (These operations were originally called P and V by Dijkstra, but we will use the more descriptive names as given; note that Signal is analogous to notify in Java, and Delay is analogous to wait.)

Given a semaphore S, the Signal and Delay operations can be defined in terms of the following pseudocode:

```
Delay(S): if S > 0 then S := S - 1 else suspend the calling process
Signal(S): if processes are waiting then wake up a process else S := S + 1
```

Unlike ordinary code, however, the system must ensure that each of these operations executes atomically, that is, by only one process at a time. (If two processes were to try to increment S at the same time, the actual final value of S would be unpredictable; see Exercise 13.52.)

Given a semaphore, S, we can ensure mutual exclusion by defining a critical region, that is, a region of code that can be executed by only one process at a time. If S is initialized to 1, then the following code defines such a critical region:

```
Delay(S);
(critical region)
Signal(S);
```

A typical critical region is code where shared data is read and/or updated. Sometimes semaphores are referred to as locks, since they lock out processes from critical regions.

Semaphores can also be used to synchronize processes. If, for example, process p must wait for process q to finish, then we can initialize a semaphore S to 0, call Delay(S) in p to suspend its execution, and call Signal(S) at the end of q to resume the execution of p.
