
filter(t);
}});
}
// Default implementations of setExceptionReporter() and report()
}

Other threads can see the this reference of the outer class because it is published by the inner class. Furthermore, the issue described in the noncompliant code example for handlers will resurface if the class is subclassed.

### Compliant Solution

Use a private constructor and a public static factory method to safely publish the exception reporter that invokes a filter() method from within the constructor [Goetz 2006a].

```
public class DefaultExceptionReporter implements ExceptionReporter {
private final DefaultExceptionReporter defaultER;

private DefaultExceptionReporter(ExceptionReporter excr) {
defaultER = new DefaultExceptionReporter(excr) {
public void report(Throwable t) {
filter(t);
}
};
}

public static DefaultExceptionReporter newInstance(
ExceptionReporter excr) {
DefaultExceptionReporter der = new DefaultExceptionReporter(excr);
excr.setExceptionReporter(der.defaultER);
return der;
}
// Default implementations of setExceptionReporter() and report()
}
```

Because the constructor is private, untrusted code cannot create instances of the class; consequently, the this reference cannot escape. Using a public static factory method to create new instances also protects against untrusted manipulation of internal object state and publication of partially initialized objects. See rule TSM03-J for additional information.

### Noncompliant Code Example (Thread)

This noncompliant code example starts a thread inside the constructor.

```
final class ThreadStarter implements Runnable {
  public ThreadStarter() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

The new thread can access the this reference of the current object [Goetz 2002], [Goetz 2006a]. Notably, the Thread() constructor is alien to the ThreadStarter class.

### Compliant Solution (Thread)

This compliant solution creates and starts the thread in a method rather than in the constructor.

```
final class ThreadStarter implements Runnable {
  public void startThread() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

### Exceptions

TSM01-EX0: It is safe to create a thread in the constructor, provided the thread is not started until after object construction is complete, because a call to start() on a thread happens-before any actions in the started thread [JLS 2005].

Even though this code example creates a thread that references this in the constructor, the thread is started only when its start() method is called from the startThread() method [Goetz 2002], [Goetz 2006a].

```
final class ThreadStarter implements Runnable {
    Thread thread;
    public ThreadStarter() {
        thread = new Thread(this);
    }
    public void startThread() {
        thread.start();
    }
    @Override public void run() {
        // ...
    }
}
```

TSM01-EX1: Use of the ObjectPreserver pattern [Grand 2002] described in rule TSM02-J is safe and is permitted.

### Risk Assessment

Allowing the this reference to escape can result in improper initialization and runtime exceptions.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|------|----------|------------|------------------|----------|-------|
| TSM01-J | medium | probable | High | P4 | L3 |

### Bibliography

- [JLS 2005] Keyword this
- [Goetz 2002]
- [Goetz 2006a] Section 3.2, Publication and Escape
- [Grand 2002] Chapter 5, Creational Patterns, Singleton

## TSM02-J. Do not use background threads during class initialization

Starting and using background threads during class initialization can result in class initialization cycles and deadlock. For example, the main thread responsible for performing class initialization can block waiting for the background thread, which in turn will wait for the main thread to finish class initialization. This issue can arise, for example, when a database connection is established in a background thread during class initialization [Bloch 2005b]. Consequently, programs must ensure that class initialization is complete before starting any threads.

### Noncompliant Code Example (Background Thread)

In this noncompliant code example, the static initializer starts a background thread as part of class initialization. The background thread attempts to initialize a database connection but should wait until all members of the ConnectionFactory class, including dbConnection, are initialized.

```
public final class ConnectionFactory {
    private static Connection dbConnection;
    // Other fields ...

    static {
        Thread dbInitializerThread = new Thread(new Runnable() {
            @Override public void run() {
                // Initialize the database connection
                try {
                    dbConnection = DriverManager.getConnection("connection string");
                } catch (SQLException e) {
                    dbConnection = null;
                }
            }
        });
        // Other initialization, for example, start other threads

        dbInitializerThread.start();
        try {
            dbInitializerThread.join();
        } catch (InterruptedException ie) {
            throw new AssertionError(ie);
        }
    }

    public static Connection getConnection() {
        if (dbConnection == null) {
            throw new IllegalStateException("Error initializing connection");
        }
        return dbConnection;
    }
}
```

```
public static void main(String[] args) {
    // ...
    Connection connection = getConnection();
}
```

Statically initialized fields are guaranteed to be fully constructed before they are made visible to other threads (see rule TSM03-J for more information). Consequently, the background thread must wait for the main (or foreground) thread to finish initialization before it can proceed. However, the ConnectionFactory class's main thread invokes the join() method, which waits for the background thread to finish. This interdependence causes a class initialization cycle that results in a deadlock situation [Bloch 2005b].

Similarly, it is inappropriate to start threads from constructors (see rule TSM01-J for more information). Creating timers that perform recurring tasks and starting those timers from within code responsible for initialization also introduces liveness issues.

### Compliant Solution (Static Initializer, No Background Threads)

This compliant solution initializes all fields on the main thread rather than spawning background threads from the static initializer.

```
public final class ConnectionFactory {
    private static Connection dbConnection;
    // Other fields ...

    static {
        // Initialize a database connection
        try {
            dbConnection = DriverManager.getConnection("connection string");
        } catch (SQLException e) {
            dbConnection = null;
        }
    }
    // Other initialization (do not start any threads)
}
// ...
```

### Compliant Solution (ThreadLocal)

This compliant solution initializes the database connection from a ThreadLocal object so that each thread can obtain its own unique instance of the connection.

```
public final class ConnectionFactory {
    private static final ThreadLocal<Connection> connectionHolder =
        new ThreadLocal<Connection>() {
            @Override public Connection initialValue() {
                try {
                    Connection dbConnection =
                        DriverManager.getConnection("connection string");
                    return dbConnection;
                } catch (SQLException e) {
                    return null;
                }
            }
        };
    // Other fields ...
    static {
        // Other initialization (do not start any threads)
    }
    public static Connection getConnection() {
        Connection connection = connectionHolder.get();
        if (connection == null) {
            throw new IllegalStateException("Error initializing connection");
        }
        return connection;
    }
    public static void main(String[] args) {
        // ...
        Connection connection = getConnection();
    }
}
```

The static initializer can be used to initialize any shared class field. Alternatively, the fields can be initialized from the initialValue() method.

### Exceptions

TSM02-EX0: Programs are permitted to start a background thread (or threads) during class initialization, provided the thread cannot access any fields. For example, the following ObjectPreserver class (based on [Grand 2002]) provides a mechanism for storing object references, which prevents an object from being garbage-collected even when the object is never again dereferenced.
