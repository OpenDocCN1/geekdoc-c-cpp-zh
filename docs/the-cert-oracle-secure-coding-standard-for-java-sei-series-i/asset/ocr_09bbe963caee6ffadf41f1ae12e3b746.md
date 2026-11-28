```
// Only one thread can use the socket at a particular time
@Override public void run() {
    try {
        synchronized (lock) {
            readData();
        }
    } catch (IOException ie) {
        // Forward to handler
    }
}

public void readData() throws IOException {
    String string;
    while ((done && (string = in.readLine()) != null) {
        // Blocks until end of stream (null)
    }
}

public void shutdown() {
    done = true;
}

public static void main(String[] args)
    throws IOException, InterruptedException {
    SocketReader reader = new SocketReader("somehost", 25);
    Thread thread = new Thread(reader);
    thread.start();
    Thread.sleep(1000);
    reader.shutdown(); // Shutdown the thread
}
```

# Noncompliant Code Example (Blocking I/O, Interruptible)

This noncompliant code example is similar to the preceding example but uses thread interruption to shut down the thread. Network I/O on a java.net.Socket is unresponsive to thread interruption.

```
// Thread-safe class
public final class SocketReader implements Runnable {
    // other methods...

    public void readData() throws IOException {
        String string;
        while (!Thread.interrupted() && (string = in.readLine()) != null) {
```