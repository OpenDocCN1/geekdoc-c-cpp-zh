may now be written

```
Lock l = new ReentrantLock();
l.lock();
try {
    ... // critical section
} finally {
    l.unlock();
}
```

A similar interface supports reader-writer locks.
Like semaphores, Java Lock variables lack the implicit release at end of scope
associated with synchronized statements and methods. The need for explicit
release introduces a potential source of bugs, but allows programmers to create
algorithms in which locks are acquired and released in non-LIFO order (see
Example 13.14). In a manner reminiscent of the timed entry calls of Ada 95, Java
Lock variables also support a tryLock method, which acquires the lock only if
it is available immediately, or within an optionally specified timeout interval (a
Boolean return value indicates whether the attempt was successful). Finally, a
Lock variable may have an arbitrary number of associated Condition variables,
making it easy to write algorithms in which threads wait for multiple conditions,
without resorting to notifyAll:

# EXAMPLE 13.46 Multiple Conditions in Java 5

```
Condition c1 = 1.newCondition();
Condition c2 = 1.newCondition();
...
c1.await();
...
c2.signal();
```

Java objects that use only synchronized methods (no locks or synchronized
statements) closely resemble Mesa monitors in which there is a limit of one condition
variable per monitor (and in fact objects with synchronized statements are
sometimes referred to as monitors in Java). By the same token, a synchronized
statement in Java that begins with a wait in a loop resembles a CCR in which the
resetting of conditions has been made explicit. Because notify is also explicit, a
Java implementation need not reevaluate conditions (or wake up threads that do
so explicitly) on every exit from a critical section—only those in which a notify
occurs.

# The Java Memory Model

The Java Memory Model, which we introduced in Section 13.3.3, specifies exactly
which operations are guaranteed to be ordered across threads. It also specifies,
for each pair of reads and writes in a program execution, whether the read is
permitted to return the value written by the write.
Informally, a Java thread is allowed to buffer or reorder its writes (in hardware
or in software) until the point at which it writes a volatile variable or leaves a