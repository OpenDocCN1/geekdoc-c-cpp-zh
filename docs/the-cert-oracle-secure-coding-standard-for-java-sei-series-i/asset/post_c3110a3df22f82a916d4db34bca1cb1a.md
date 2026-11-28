
```
public final class Client {
    public void doSomething(File file) {
        final Lock lock = new ReentrantLock();
        InputStream in = null;
        try {
            lock.lock();
            in = new FileInputStream(file);

            // Perform operations on the open file

            lock.unlock();
        } catch (FileNotFoundException x) {
            // Handle exception
        } finally {
            if (in != null) {
                try {
                    in.close();
                } catch (IOException x) {
                    // Handle exception
                }
            }
        }
    }
}
```

### Compliant Solution (finally Block)

This compliant solution encapsulates operations that could throw an exception in a try block immediately after acquiring the lock. The lock is acquired just before the try block, which guarantees that it is held when the finally block executes. Invoking lock.unlock() in the finally block ensures that the lock is released regardless of whether an exception occurs or not.

```
public final class Client {
    public void doSomething(File file) {
        final Lock lock = new ReentrantLock();
        InputStream in = null;
        lock.lock();
        try {
            in = new FileInputStream(file);

            // Perform operations on the open file
        } catch (FileNotFoundException fnf) {
            // Forward to handler
        } finally {
            lock.unlock();
            if (in != null) {
                try {
                    in.close();
                } catch (IOException e) {
                    // Forward to handler
                }
            }
        }
    }
}
```

### Compliant Solution (Execute-Around Idiom)

The execute-around idiom provides a generic mechanism to perform resource allocation and cleanup operations so that the client can focus on specifying only the required functionality. This idiom reduces clutter in client code and provides a secure mechanism for resource management.

In this compliant solution, the client's doSomething() method provides only the required functionality by implementing the doSomethingWithFile() method of the LockAction interface without having to manage the acquisition and release of locks or the open and close operations of files. The ReentrantLockAction class encapsulates all resource management actions.

```
public interface LockAction {
    void doSomethingWithFile(InputStream in);
}

public final class ReentrantLockAction {
    public static void doSomething(File file, LockAction action) {
        Lock lock = new ReentrantLock();
        InputStream in = null;
        lock.lock();
        try {
            in = new FileInputStream(file);
            action.doSomethingWithFile(in);
        } catch (FileNotFoundException fnf) {
            // Forward to handler
        } finally {
            lock.unlock();
        }

        if (in != null) {
            try {
                in.close();
            } catch (IOException e) {
                // Forward to handler
            }
        }
    }
}

public final class Client {
    public void doSomething(File file) {
        ReentrantLockAction.doSomething(file, new LockAction() {
            public void doSomethingWithFile(InputStream in) {
                // Perform operations on the open file
            }
        });
    }
}
```

### Noncompliant Code Example (Unchecked Exception)

This noncompliant code example uses a ReentrantLock to protect a java.util.Date instance—recall that java.util.Date is thread-unsafe by design.

```
final class DateHandler {
    private final Date date = new Date();
    final Lock lock = new ReentrantLock();

    public void doSomething(String str) {
        lock.lock();
        String dateString = date.toString();
        if (str.equals(dateString)) {
            // ...
        }
        // ...
        lock.unlock();
    }
}
```

A runtime exception can occur because the `doSomething()` method fails to check whether `str` is a null reference, preventing the lock from being released.

### Compliant Solution (finally Block)

This compliant solution encapsulates all operations that can throw an exception in a try block and releases the lock in the associated finally block. Consequently, the lock is released even in the event of a runtime exception.

```
final class DateHandler {
    private final Date date = new Date();
    final Lock lock = new ReentrantLock();

    public void doSomething(String str) {
        lock.lock();
        try {
            String dateString = date.toString();
            if (str != null && str.equals(dateString)) {
                // ...
            }
            // ...
        } finally {
            lock.unlock();
        }
    }
}
```

The doSomething() method also avoids throwing a NullPointerException by ensuring that the string does not contain a null reference.

### Risk Assessment

Failure to release locks on exceptional conditions could lead to thread starvation and deadlock.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|------|----------|------------|------------------|----------|-------|
| LCK08-J | low | likely | low | P9 | L2 |

### Related Vulnerabilities

The GERONIMO-2234 issue report describes a vulnerability in the Geronimo application server. If the user single-clicks the keystore portlet, the user will lock the default keystore without warning. This causes a crash and stack trace to be produced. Furthermore, the server cannot be restarted because the lock is never cleared.

### Related Guidelines

- MITRE CWE CWE-883. Deadlock

### Bibliography

- [API 2006] Class ReentrantLock

## LCK09-J. Do not perform operations that can block while holding a lock

Holding locks while performing time-consuming or blocking operations can severely degrade system performance and can result in starvation. Furthermore, deadlock can result if interdependent threads block indefinitely. Blocking operations include network, file, and console I/O (for example, Console.readLine()) and object serialization. Deferring a thread indefinitely also constitutes a blocking operation. Consequently, programs must not perform blocking operations while holding a lock.

When the JVM interacts with a file system that operates over an unreliable network, file I/O might incur a large performance penalty. In such cases, avoid file I/O over the network while holding a lock. File operations (such as logging) that could block waiting for the output stream lock or for I/O to complete could be performed in a dedicated thread to speed up task processing. Logging requests can be added to a queue, assuming that the queue's put() operation incurs little overhead as compared to file I/O [Goetz 2006a].

- 1. https://issues.apache.org/jira/browse/GERONIMO-2234

### Noncompliant Code Example (Deferring a Thread)

This noncompliant code example defines a utility method that accepts a time argument.

```
public synchronized void doSomething(long time)
        throws InterruptedException {
    // ...
    Thread.sleep(time);
}
```

Because the method is synchronized, when the thread is suspended, other threads cannot use the synchronized methods of the class. The current object's monitor continues to be held because the Thread.sleep() method lacks synchronization semantics.

### Compliant Solution (Intrinsic Lock)

This compliant solution defines the doSomething() method with a timeout parameter rather than the time value. Using Object.wait() instead of Thread.sleep() allows setting a timeout period during which a notification may awaken the thread.

```
public synchronized void doSomething(long timeout)
        throws InterruptedException {
    // ...
    while (<condition does not hold>) {
        wait(timeout); // Immediately releases the current monitor
    }
}
```

The current object's monitor is immediately released upon entering the wait state. After the timeout period has elapsed, the thread resumes execution after reacquiring the current object's monitor.

According to the Java API class Object documentation [API 2006]:

Note that the wait method, as it places the current thread into the wait set for this object, unlocks only this object; any other objects on which the current thread may be synchronized remain locked while the thread waits. This method should only be called by a thread that is the owner of this object's monitor.

Programs must ensure that threads that hold locks on other objects release those locks appropriately before entering the wait state. Additional guidance on waiting and notification is available in rules THI03-J and THI02-J.

### Noncompliant Code Example (Network I/O)

This noncompliant code example defines a sendPage() method that sends a Page object from a server to a client. The method is synchronized to protect the pageBuff array when multiple threads request concurrent access.

```java
// Class Page is defined separately.
// It stores and returns the Page name via getName()
Page[] pageBuff = new Page[MAX_PAGE_SIZE];

public synchronized boolean sendPage(Socket socket, String pageName)
        throws IOException {
    // Get the output stream to write the Page to
    ObjectOutputStream out =
            new ObjectOutputStream(socket.getOutputStream());

    // Find the Page requested by the client
    // (this operation requires synchronization
    Page targetPage = null;
    for (Page p : pageBuff) {
        if (p.getName().compareTo(pageName) == 0) {
            targetPage = p;
        }
    }

    // Requested Page does not exist
    if (targetPage == null) {
        return false;
    }

    // Send the Page to the client
    // (does not require any synchronization)
    out.writeObject(targetPage);
}
```
