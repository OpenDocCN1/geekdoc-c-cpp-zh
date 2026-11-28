Here's the catch: the hardware generally makes the assumption that only a single thread is running. When two or more threads (or processes) share memory, this out-of-order execution can occasionally cause problems. To illustrate, consider the following two chunks of code.

Thread #1 is running this:

```
value = 42;
complete = true;
```

And Thread #2 is running this:

```
while(!complete) {
    Console.WriteLine(value);
}
```

What will Thread #2 write out?

Under normal rules, you would assume that it prints 42. But because of out-of-order execution, it is possible that the ordering in Thread #1 could get reversed and something besides 42 could appear instead.

In this context, you may hear people talking about the results of one memory operation (a read or a write) being "visible" to other threads. You could say an operation is **visible** if, from the perspective of all threads that have access to the memory location, all changes to the memory if it have completed.

In our code above, it's possible that setting **complete** to **true** might be visible before the change of **value** to 42, at least from Thread #2's perspective.

# Memory Barriers

Obviously, with a problem like what we're describing, you'd assume that there's a solution of some sort. The answer here is something called a **memory barrier**. A memory barrier is a special instruction at the hardware level that indicates that pending reads or writes must complete before continuing past the memory barrier. There are two ways that this can work:

+   1. **Acquire Semantics**: If an operation has acquire semantics, then it will be visible before later instructions.

+   2. **Release Semantics**: If an operation has release semantics, then earlier instructions will be visible before it.

# Creating Volatile Fields

In C#, fields (both static fields and instance variables) can be marked with the **volatile** keyword. The **volatile** keyword is intended to help sort out issues that come up when multiple threads have access to the field, and you're not using another mechanism for thread safety (like a lock).

In particular, reading from a **volatile** field is a "volatile read," which means it has acquire semantics. It is guaranteed to occur before any references to memory that occur after it in program order.

Additionally, writing to a volatile field is a "volatile write," which means it has release semantics. It is guaranteed to occur after any references to memory that occur before it in program order.

If we defined our original **complete** variable like this:

```
private bool complete;
```

We could make it volatile like so:

```
private volatile bool complete;
```

This now means that when Thread #1 runs this code: