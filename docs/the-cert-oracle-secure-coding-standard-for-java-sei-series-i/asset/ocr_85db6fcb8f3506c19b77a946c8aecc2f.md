# Risk Assessment

Failure to encase the wait() or await() methods inside a while loop can lead to indefinite blocking and denial of service (DoS).

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| THI03-J | low | unlikely | medium | P2 | L3 |

# Bibliography

+   - [API 2006] Class Object
+   - [Bloch 2001] Item 50. Never invoke wait outside a loop
+   - [Lea 2000a] 3.2.2, Monitor Mechanics; 1.3.2, Liveness
+   - [Goetz 2006a] Section 14.2, Using Condition Queues

# THI04-J. Ensure that threads performing blocking operations can be terminated

Threads and tasks that block on operations involving network or file I/O must provide callers with an explicit termination mechanism to prevent DoS vulnerabilities.

# Noncompliant Code Example (Blocking I/O, Volatile Flag)

This noncompliant code example uses a volatile done flag to indicate that it is safe to shut down the thread, as suggested in rule THI05-J. However, when the thread is blocked on network I/O as a consequence of invoking the readLine() method, it cannot respond to the newly set flag until the network I/O is complete. Consequently, thread termination may be indefinitely delayed.

```
// Thread-safe class
public final class SocketReader implements Runnable {
    private final Socket socket;
    private final BufferedReader in;
    private volatile boolean done = false;
    private final Object lock = new Object();

    public SocketReader(String host, int port) throws IOException {
        this.socket = new Socket(host, port);
        this.in = new BufferedReader(
                new InputStreamReader(this.socket.getInputStream())
        );
    }
}
```