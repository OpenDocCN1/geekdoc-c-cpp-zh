```
final class Flag {
private boolean flag = true;

public synchronized void toggle() {
    Flag ^= true; // Same as flag = !flag;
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

# Compliant Solution (Volatile-Read, Synchronized-Write)

In this compliant solution, the getFlag() method is not synchronized, and flag is declared as volatile. This solution is compliant because the read of flag in the getFlag() method is an atomic operation and the volatile qualification assures visibility. The toggle() method still requires synchronization because it performs a nonatomic operation.