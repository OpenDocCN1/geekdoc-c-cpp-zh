# Bibliography

+   [API 2006]

+   [Galter 2006] A Thread Pool Puzzler

+   [Goetz 2006a] 8.3.2, Managing queued tasks; 8.3.3, Saturation Policies; 5.3.3, Dequeues and work stealing

# TPS02-J. Ensure that tasks submitted to a thread pool are interruptible

Programs may submit _only_ tasks that support interruption using `Thread.interrupt()` to thread pools that require the ability to shut down the thread pool or cancel individual threads within the pool. Programs must not submit tasks that lack interruption support to such thread pools. According to the Java API interface [API 2006], the `java.util.concurrent.ExecutorService.shutdownNow()` method:

... attempts to stop all actively executing tasks, halts the processing of waiting tasks, and returns a list of the tasks that were awaiting execution. There are no guarantees beyond best-effort attempts to stop processing actively executing tasks. For example, typical implementations will cancel via `Thread.interrupt()`, so any task that fails to respond to interrupts may never terminate.

# Noncompliant Code Example (Shutting Down Thread Pools)

This noncompliant code example submits the `SocketReader` class as a task to the thread pool declared in `PoolService`.

```
public final class SocketReader implements Runnable { // Thread-safe class
    private final Socket socket;
    private final BufferedReader in;
    private final Object lock = new Object();
    public SocketReader(String host, int port) throws IOException {
        this.socket = new Socket(host, port);
        this.in = new BufferedReader(
            new InputStreamReader(this.socket.getInputStream())
        );
    }
    // Only one thread can use the socket at a particular time
    @Override public void run() {
```