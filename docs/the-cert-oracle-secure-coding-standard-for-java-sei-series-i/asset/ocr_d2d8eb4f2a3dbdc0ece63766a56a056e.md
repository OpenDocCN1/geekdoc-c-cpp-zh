The shutdownNow() method may fail to shut down the thread pool because the task lacks support for interruption using the Thread.interrupt() method, and because the shutdown() method must wait until all executing tasks have finished.

Similarly, tasks that use some mechanism other than Thread.interrupted() to determine when to shut down will be unresponsive to shutdown() or shutdownNow(). For instance, tasks that check a volatile flag to determine whether it is safe to shut down are unresponsive to these methods. Rule THI05-J provides more information on using a flag to terminate threads.

# Compliant Solution (Submit Interruptible Tasks)

This compliant solution defines an interruptible version of the SocketReader class, which is instantiated and submitted to the thread pool.

```
public final class SocketReader implements Runnable {
private final SocketChannel sc;
private final Object lock = new Object();

public SocketReader(String host, int port) throws IOException {
sc = SocketChannel.open(new InetSocketAddress(host, port));
}

@Override public void run() {
ByteBuffer buf = ByteBuffer.allocate(1024);
try {
synchronized (lock) {
while (!Thread.interrupted()) {
sc.read(buf);
// ...
}
}
} catch (IOException ie) {
// Forward to handler
}
}
}

public final class PoolService {
// ...
}
```

# Exceptions

TPS02-EX0: Short-running tasks that execute without blocking are exempt from this rule.