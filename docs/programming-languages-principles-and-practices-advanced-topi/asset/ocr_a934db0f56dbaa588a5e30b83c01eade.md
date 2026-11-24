Note how the interrupt flag is set and tested by calls to the interrupt and isInterrupted methods of Thread.currentThread(). Indeed, currentThread is a static method of the Thread class (i.e., a class method) and must be called on the Thread class object, in which case it returns the current Thread object. This is necessary, since the run code inside a Runnable class has no way of identifying the actual thread that has been interrupted, but it will always be the currently executing thread.

# 13.3.2 A Bounded Buffer Example in Java

To finish our discussion of Java threads, we discuss in some detail a solution to the bounded buffer problem mentioned in Section 13.2. We will cast this problem as an input-output problem, with the producer reading characters from standard input and inserting them into the buffer, and the consumer removing characters from the buffer and writing them to standard output. To add interest to this example, we set the following additional requirements:

+   - The producer thread will continue to read until an end of file is encountered, whence it will exit.

+   - The consumer thread will continue to write until the producer has ended and no more characters remain in the buffer. Thus, the consumer should echo all the characters that the producer enters into the buffer.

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