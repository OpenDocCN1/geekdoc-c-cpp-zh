```
Task t4 = Task.Factory.StartNew(() =>
{
    // This task will be blocked until one of the previous three calls Release
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});
Task.WaitAll(t1, t2, t3, t4);
```

# The CountdownEvent Class

You can think of the CountdownEvent class as a cross between the inverse of a semaphore and a manual reset event. When a thread creates a CountdownEvent object, it specifies an initial value (a non-negative integer). One or more threads can call the Wait method of the CountdownEvent object, and if its value is non-zero the threads are blocked. (The thread spins initially and is then suspended.) Wait does not decrement the value of the CountdownEvent object; instead, other threads can call the Signal method to reduce the value. When the value of the CountdownEvent object reaches zero, all blocked threads are signaled and can resume running.

A thread can set the value of a CountdownEvent object back to the value specified in its constructor by using the Reset method, and a thread can increase the value by calling the AddCount method. You can query the value of a CountdownEvent object and determine whether a call to Wait is likely to block by examining the CurrentCount property. The following code creates a CountdownEvent object that must be signaled five times before threads blocked waiting for it can continue. The countDownWaitTask waits on this object, and the task countDownSignalTask signals it five times.

```
CountdownEvent countDown = new CountdownEvent(5);
```

```
Task countDownWaitTask = Task.Factory.StartNew(() =>
{
    countDown.Wait();
    Console.WriteLine("CountdownEvent has been signaled 5 times");
});
```

```
Task countDownSignalTask = Task.Factory.StartNew(() =>
{
    for (int i = 0; i < 5; i++)
    {
        Console.WriteLine("Signaling CountdownEvent");
        countDown.Signal();
    }
});
```

```
Task.WaitAll(countDownWaitTask, countDownSignalTask);
```