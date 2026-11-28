
The Java Language Specification also permits reads and writes of 64-bit values to be nonatomic. For more information, see rule VNA05-J.

### Noncompliant Code Example (Logical Negation)

This noncompliant code example declares a shared boolean `flag` variable and provides a `toggle()` method that negates the current value of `flag`.

```
final class Flag {
  private boolean flag = true;
  public void toggle() { // Unsafe
    flag = !flag;
  }
  public boolean getFlag() { // Unsafe
    return flag;
  }
}
```

Execution of this code may result in a data race because the value of `flag` is read, negated, and written back.

Consider, for example, two threads that call `toggle()`. The expected effect of toggling `flag` twice is that it is restored to its original value. However, the following scenario leaves `flag` in the incorrect state:

| Time | flag= | Thread | Action |
|---|---|---|---|
| 1 | true | t1 | reads the current value of flag, true, into a temporary variable |
| 2 | true | t2 | reads the current value of flag, (still) true, into a temporary variable |
| 3 | true | t1 | toggles the temporary variable to false |
| 4 | true | t2 | toggles the temporary variable to false |
| 5 | false | t1 | writes the temporary variable's value to flag |
| 6 | false | t2 | writes the temporary variable's value to flag |

As a result, the effect of the call by t1 is not reflected in flag; the program behaves as if toggle() were called only once, not twice.

### Noncompliant Code Example (Bitwise Negation)

The toggle() method may also use the compound assignment operator ^= to negate the current value of flag.

```
final class Flag {
    private boolean flag = true;

    public void toggle() { // Unsafe
        flag ^= true; // Same as flag = !flag;
    }

    public boolean getFlag() { // Unsafe
        return flag;
    }
}
```

This code is also not thread-safe. A data race exists because ^= is a nonatomic compound operation.

### Noncompliant Code Example (Volatile)

Declaring flag volatile also fails to solve the problem:

```
final class Flag {
    private volatile boolean flag = true;

    public void toggle() { // Unsafe
        flag ^= true;
    }

    public boolean getFlag() { // Safe
        return flag;
    }
}
```

This code remains unsuitable for multithreaded use because declaring a variable volatile fails to guarantee the atomicity of compound operations on the variable.

### Compliant Solution (Synchronization)

This compliant solution declares both the toggle() and getFlag() methods as synchronized.

```
final class Flag {
    private boolean flag = true;

    public synchronized void toggle() {
        flag ^= true; // Same as flag = !flag;
    }

    public synchronized boolean getFlag() {
        return flag;
    }
}
```

This solution guards reads and writes to the flag field with a lock on the instance, that is, this. Furthermore, synchronization ensures that changes are visible to all threads. Now, only two execution orders are possible, one of which is shown in the following scenario:

| Time | flag= | Thread | Action |
|---|---|---|---|
| 1 | true | t1 | reads the current value of flag, true, into a temporary variable |
| 2 | true | t1 | toggles the temporary variable to false |
| 3 | false | t1 | writes the temporary variable's value to flag |
| 4 | false | t2 | reads the current value of flag, false, into a temporary variable |
| 5 | false | t2 | toggles the temporary variable to true |
| 6 | true | t2 | writes the temporary variable's value to flag |

The second execution order involves the same operations, but t2 starts and finishes before t1.

Compliance with rule LCK00-J can reduce the likelihood of misuse by ensuring that untrusted callers cannot access the lock object.

### Compliant Solution (Volatile-Read, Synchronized-Write)

In this compliant solution, the getFlag() method is not synchronized, and flag is declared as volatile. This solution is compliant because the read of flag in the getFlag() method is an atomic operation and the volatile qualification assures visibility. The toggle() method still requires synchronization because it performs a nonatomic operation.

```
final class Flag {
    private volatile boolean flag = true;

    public synchronized void toggle() {
        flag ^= true; // Same as flag = !flag;
    }

    public boolean getFlag() {
        return flag;
    }
}
```

This approach must not be used for getter methods that perform any additional operations other than returning the value of a volatile field without use of synchronization. Unless read performance is critical, this technique may lack significant advantages over synchronization [Goetz 2006a].

### Compliant Solution (Read-Write Lock)

This compliant solution uses a read-write lock to ensure atomicity and visibility.

```
final class Flag {
    private boolean flag = true;
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    private final Lock readLock = lock.readLock();
    private final Lock writeLock = lock.writeLock();

    public void toggle() {
        writeLock.lock();
        try {
            flag ^= true; // Same as flag = !flag;
        } finally {
            writeLock.unlock();
        }
    }

    public boolean getFlag() {
        readLock.lock();
        try {
            return flag;
        } finally {
            readLock.unlock();
        }
    }
}
```

Read-write locks allow shared state to be accessed by multiple readers or a single writer, but never both. According to Goetz [Goetz 2006a]:

> In practice, read-write locks can improve performance for frequently accessed read-mostly data structures on multiprocessor systems; under other conditions they perform slightly worse than exclusive locks due to their greater complexity.

Profiling the application can determine the suitability of read-write locks.

### Compliant Solution (AtomicBoolean)

This compliant solution declares flag to be of type AtomicBoolean.

```
import java.util.concurrent.atomic.AtomicBoolean;

final class Flag {
    private AtomicBoolean flag = new AtomicBoolean(true);

    public void toggle() {
        boolean temp;
        do {
            temp = flag.get();
        } while (!flag.compareAndSet(temp, !temp));
    }

    public AtomicBoolean getFlag() {
        return flag;
    }
}
```

The flag variable is updated using the compareAndSet() method of the AtomicBoolean class. All updates are visible to other threads.

### Noncompliant Code Example (Addition of Primitives)

In this noncompliant code example, multiple threads can invoke the setValues() method to set the a and b fields. Because this class fails to test for integer overflow, users of the Adder class must ensure that the arguments to the setValues() method can be added without overflow. (See rule NUM00-J for more information.)

```
final class Adder {
    private int a;
    private int b;

    public int getSum() {
        return a + b;
    }

    public void setValues(int a, int b) {
        this.a = a;
        this.b = b;
    }
}
```

The getSum() method contains a race condition. For example, when a and b currently have the values 0 and Integer.MAX_VALUE, respectively, and one thread calls getSum() while another calls setValues(Integer.MAX_VALUE, 0), the getSum() method might return either 0 or Integer.MAX_VALUE, or it might overflow. Overflow will occur when the first thread reads a and b after the second thread has set the value of a to Integer.MAX_VALUE but before it has set the value of b to 0.

Note that declaring the variables as volatile fails to resolve the issue because these compound operations involve reads and writes of multiple variables.

### Noncompliant Code Example (Addition of Atomic Integers)

In this noncompliant code example, a and b are replaced with atomic integers.

```
final class Adder {
    private final AtomicInteger a = new AtomicInteger();
    private final AtomicInteger b = new AtomicInteger();

    public int getSum() {
        // Check for overflow
        return a.get() + b.get();
    }

    public void setValues(int a, int b) {
        this.a.set(a);
        this.b.set(b);
    }
}
```

The simple replacement of the two int fields with atomic integers fails to eliminate the race condition because the compound operation a.get() + b.get() is still nonatomic.
