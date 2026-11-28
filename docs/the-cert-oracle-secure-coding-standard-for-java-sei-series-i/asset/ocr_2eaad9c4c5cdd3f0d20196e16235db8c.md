| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| THI02-J | low | unlikely | medium | P2 | L3 |

# Related Guidelines

CERT C Secure Coding Standard CON38-C. Notify all threads waiting on a condition variable instead of a single thread

# Bibliography

+   [API 2006] java.util.concurrent.locks.Condition interface
+   [JLS 2005] Chapter 17, Threads and Locks
+   [Goetz 2006a] Section 14.2.4, Notification
+   [Bloch 2001] Item 50. Never invoke wait outside a loop

# THI03-J. Always invoke wait() and await() methods inside a loop

The Object.wait() method temporarily cedes possession of a lock so that other threads that may be requesting the lock can proceed. Object.wait() must always be called from a synchronized block or method. The waiting thread resumes execution only after it has been notified, generally as a result of the invocation of the notify() or notifyAll() method by some other thread. The wait() method must be invoked from a loop that checks whether a condition predicate holds. Note that a condition predicate is the negation of the condition expression in the loop. For example, the condition predicate for removing an element from a vector is !isEmpty(), whereas the condition expression for the while loop condition is isEmpty(). Following is the correct way to invoke the wait() method when the vector is empty:

```
private Vector vector;
// ...
public synchronized void consumeElement() throws InterruptedException {
    synchronized (vector) {
        while (vector.isEmpty()) {
            vector.wait();
        }
    }
    // Resume when condition holds
}
```