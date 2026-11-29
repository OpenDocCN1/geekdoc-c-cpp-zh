keep track in the programmer’s head (and hopefully documentation!) what locks the program holds where.

The second solution is to change our definition of the acquire and release operations so that it is okay for a thread to (re)acquire a lock it already holds. Locks that support this are called reentrant locks. (The name fits well with our do-not-disturb analogy.) To define reentrant locks, we need to adjust the definitions for the three operations by adding a count to track how many times the current holder has reacquired the lock (as well as the identity of the current holder):

+   • new creates a new lock with no current holder and a count of 0.
+   • acquire blocks the calling thread if there is a current holder different from the calling thread. If the current holder is the thread calling it, acquire increments the counter and does not block the thread. If there is no current holder, acquire sets the current holder to the calling thread.
+   • release releases the lock (sets the current holder to “none”) only if the count is 0. Otherwise, it decrements the count.

In other words, a lock is released when the number of release operations by the holding thread equals the number of acquire operations.

# 8.3.3 LOCKS IN JAVA

The Java language has built-in support for locks that is different from the pseudocode in the previous section, but is easy to understand in terms of what we have already discussed. The main addition to the language is a synchronized statement, which looks like this:

```
synchronized (expression) {
    statements
}
```

Here, synchronized is a keyword. Basically, the syntax is just like a while loop using a different keyword, but this is not a loop. Instead it works as follows:

+   1. The expression is evaluated. It must produce (a reference to) an object—not null or a number. This object is treated as a lock. In Java, every object is a lock that any thread can acquire or release. This decision is a bit strange, but is convenient in an object-oriented language, as we will see.
+   2. The synchronized statement acquires the lock—that is, the object that is the result of step 1. Naturally, this may block the calling thread until the lock is available. Locks are reentrant in Java, so the statement will not block a thread that already holds the lock.
+   3. After the lock has been successfully acquired, the statements are executed.
+   4. When control leaves the statements, the lock is released. This happens either when the final } is reached or when the program “jumps out of the statement” via an exception, a return, a break, or a continue.