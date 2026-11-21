```
try {
 Thread.sleep(1000);
 } catch (InterruptedException e) {
 }
 }
```

# 1.13 Why should a thread not be stopped by calling its method stop() ?

A thread should not be stopped by using the deprecated methods stop() of java.lang.Thread, as a call of this method causes the thread to unlock all monitors it has acquired. If any object protected by one of the released locks was in an inconsistent state, this state gets visible to all other threads. This can cause arbitrary behavior when other threads work this inconsistent object.

# 1.14 Is it possible to start a thread twice?

No, after having started a thread by invoking its start() method, a second invocation of start() will throw an IllegalThreadStateException.

# 1.15 What is the output of the following code?

```
public class MultiThreading {
 private static class MyThread extends Thread {
 public MyThread(String name) {
 super(name);
 }

 @Override
 public void run() {
 System.out.println(Thread.currentThread().getName());
 }
 }

 public static void main(String[] args) {
 MyThread myThread = new MyThread("myThread");
 myThread.run();
 }
}
```

The code above produces the output "main" and not "myThread". As can be seen in line two of the main() method, we invoke by mistake the method run() instead of start(). Hence, no new thread is started, but the method run() gets executed within the main thread.

# 1.16 What is a daemon thread?

A daemon thread is a thread whose execution state is not evaluated when the JVM decides if it should stop or not. The JVM stops when all user threads (in contrast to the daemon threads) are terminated. Hence daemon threads can be used to implement for example monitoring functionality as the thread is stopped by the JVM as soon as all user threads have stopped: