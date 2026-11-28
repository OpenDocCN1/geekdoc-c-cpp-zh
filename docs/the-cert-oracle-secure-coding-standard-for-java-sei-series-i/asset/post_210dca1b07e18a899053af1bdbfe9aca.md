

```java
public final class BookWrapper {
    private final Book book;
    private final Object lock = new Object();

    BookWrapper(Book book) {
        this.book = book;
    }

    public void issue(int days) {
        synchronized (lock) {
            book.issue(days);
        }
    }

    public Calendar getDueDate() {
        synchronized (lock) {
            return book.getDueDate();
        }
    }

    public void renew() {
        synchronized (lock) {
            if (book.getDueDate().before(Calendar.getInstance())) {
                throw new IllegalStateException("Book overdue");
            } else {
                book.issue(14); // Issue book for 14 days
            }
        }
    }
}
```

The BookWrapper class's locking strategy is now independent of the locking policy of the Book instance.

## Noncompliant Code Example (Class Extension and Accessible Member Lock)

Goetz and colleagues describe the fragility of class extension for adding functionality to thread-safe classes [Goetz 2006a]:

Extension is more fragile than adding code directly to a class, because the implementation of the synchronization policy is now distributed over multiple, separately maintained source files. If the underlying class were to change its synchronization policy by choosing a different lock to guard its state variables, the subclass would subtly and silently break because it no longer used the right lock to control concurrent access to the base class's state.

In this noncompliant code example, the PrintableIPAddressList class extends the thread-safe IPAddressList class. PrintableIPAddressList locks on IPAddressList.ips in the addAndPrintIPAddresses() method. This is another example of client-side locking because a subclass is using an object owned and locked by its superclass.

```java
// This class could change its locking policy in the future,
// for example, if new non-atomic methods are added
class IPAddressList {
  private final List<InetAddress> ips =
      Collections.synchronizedList(new ArrayList<InetAddress>());

  public List<InetAddress> getList() {
    return ips; // No defensive copies required
               // as visibility is package-private
  }

  public void addIPAddress(InetAddress address) {
    ips.add(address);
  }
}

class PrintableIPAddressList extends IPAddressList {
  public void addAndPrintIPAddresses(InetAddress address) {
    synchronized (getList()) {
      addIPAddress(address);
      InetAddress[] ia =
          (InetAddress[]) getList().toArray(new InetAddress[0]);
      // ...
    }
  }
}
```

If the IPAddressList class were modified to block synchronization on a private final lock object, as recommended by rule LCK00-J, the PrintableIPAddressList subclass would silently break. Moreover, if a wrapper such as Collections.synchronizedList() were used, it would be difficult for a client to determine the type of the class being wrapped [Goetz 2006a].

## Compliant Solution (Composition)

This compliant solution wraps an object of the IPAddressList class and provides synchronized accessors to manipulate the state of the object. Composition offers encapsulation benefits, usually with minimal overhead. Refer to rule OBJ02-J for more information on composition.

```java
// Class IPAddressList remains unchanged
class PrintableIPAddressList {
    private final IPAddressList ips;

    public PrintableIPAddressList(IPAddressList list) {
        this.ips = list;
    }

    public synchronized void addIPAddress(InetAddress address) {
        ips.addIPAddress(address);
    }

    public synchronized void addAndPrintIPAddresses(InetAddress address) {
        addIPAddress(address);
        InetAddress[] ia =
        // (InetAddress[]) ips.getList().toArray(new InetAddress[0]);
        ...
    }
}
```

In this case, composition allows the PrintableIPAddressList class to use its own intrinsic lock independent of the underlying list class's lock. The underlying collection lacks a requirement for thread-safety because the PrintableIPAddressList wrapper prevents direct access to its methods by publishing its own synchronized equivalents. This approach provides consistent locking even when the underlying class changes its locking policy in the future [Goetz 2006a].

## Risk Assessment

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK11-J | low | probable | medium | P4 | L3 |

## Bibliography

- [API 2006] Class Vector, Class WeakReference, Class ConcurrentHashMap<K, V>
- [JavaThreads 2004] 8.2, Synchronization and Collection Classes
- [Goetz 2006a] 4.4.1, Client-side Locking; 4.4.2, Composition; and 5.2.1, ConcurrentHashMap
- [Lee 2009] Map & Compound Operation

## Thread APIs (THI)

### Rules

| Rule | Page |
| :--- | :--- |
| THI00-J. Do not invoke Thread.run() | 388 |
| THI01-J. Do not invoke ThreadGroup methods | 390 |
| THI02-J. Notify all waiting threads rather than a single thread | 394 |
| THI03-J. Always invoke wait() and await() methods inside a loop | 401 |
| THI04-J. Ensure that threads performing blocking operations can be terminated | 404 |
| THI05-J. Do not use Thread.stop() to terminate threads | 412 |

### Risk Assessment Summary

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| THI00-J | low | probable | medium | P4 | L3 |
| THI01-J | low | probable | medium | P4 | L3 |
| THI02-J | low | unlikely | medium | P2 | L3 |
| THI03-J | low | unlikely | medium | P2 | L3 |
| THI04-J | low | probable | medium | P4 | L3 |
| THI05-J | low | probable | medium | P4 | L3 |

## THI00-J. Do not invoke Thread.run()

Thread startup can be misleading because the code can appear to be performing its function correctly when it is actually being executed by the wrong thread. Invoking the `Thread.start()` method instructs the Java runtime to start executing the thread's `run()` method using the started thread. Invoking a `Thread` object's `run()` method directly is incorrect. When a `Thread` object's `run()` method is invoked directly, the statements in the `run()` method are executed by the current thread rather than by the newly created thread. Furthermore, if the `Thread` object was constructed by instantiating a subclass of `Thread` that fails to override the `run()` method rather than constructed from a `Runnable` object, any calls to the subclass's `run()` method would invoke `Thread.run()`, which does nothing. Consequently, programs must not directly invoke a `Thread` object's `run()` method.

### Noncompliant Code Example

This noncompliant code example explicitly invokes `run()` in the context of the current thread.

```java
public final class Foo implements Runnable {
    @Override public void run() {
        // ...
    }

    public static void main(String[] args) {
        Foo foo = new Foo();
        new Thread(foo).run();
    }
}
```

The newly created thread is never started because of the incorrect assumption that `run()` starts the new thread. Consequently, the statements in the `run()` method are executed by the current thread rather than by the new thread.

### Compliant Solution

This compliant solution correctly uses the `start()` method to tell the Java runtimes to start a new thread.

```java
public final class Foo implements Runnable {
    @Override public void run() {
        // ...
    }

    public static void main(String[] args) {
        Foo foo = new Foo();
        new Thread(foo).start();
    }
}
```

### Exceptions

THI00-EX0: The run() method may be directly invoked during unit testing. Note that this method cannot be used to test a class for multithreaded use.

Given a Thread object that has been constructed with a runnable argument, when invoking the Thread.run() method, the Thread object may be cast to Runnable to eliminate analyzer diagnostics.

```java
public void sampleRunTest() {
    Thread thread = new Thread(new Runnable() {
        @Override public void run() {
            // ...
        }
    });
    ((Runnable) thread).run(); // THI00-EX0: Does not start a new thread
}
```

Casting a thread to Runnable before calling the run() method documents the explicit call to Thread.run() is intentional. Adding an explanatory comment alongside the invocation is highly recommended.

THI00-EX1: Runtime system code involved in starting new threads is permitted to invoke a Thread object's run() method directly; this is an obvious necessity for a working Java runtime system. Note that the likelihood that this exception applies to user-written code is vanishingly small.

