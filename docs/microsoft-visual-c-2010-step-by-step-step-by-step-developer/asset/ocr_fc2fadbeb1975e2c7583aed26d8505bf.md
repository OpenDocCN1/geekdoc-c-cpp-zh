# The SemaphoreSlim Class

You can use the SemaphoreSlim class to control access to a pool of resources. A SemaphoreSlim object has an initial value (a non-negative integer) and an optional maximum value. Typically, the initial value of a SemaphoreSlim object is the number of resources in the pool. Threads accessing the resources in the pool first call the Wait method. This method attempts to decrement the value of the SemaphoreSlim object, and if the result is non-zero the thread is allowed to continue and can take a resource from the pool. When it has finished, the thread should call the Release method on the SemaphoreSlim object. This action increments the value of the Semaphore.

If a thread calls the Wait method and the result of decrementing the value of the SemaphoreSlim object would result in a negative value, the thread waits until another thread calls Release. The thread spins initially, but the thread is suspended if the waiting time is too long.

The SemaphoreSlim class also provides the CurrentCount property, which you can use to determine whether a Wait operation is likely to succeed immediately or will result in blocking. The following example shows how to create a SemaphoreSlim object to protect a pool of three shared resources. Concurrent tasks can call the Wait method before they access a resource from this pool, and they call the Release method when they have finished. In this way, no more than three tasks can use a resource at any one time—the fourth task will be blocked until one of the first three calls Release.

```
// SemaphoreSlim object shared by threads
SemaphoreSlim semaphore = new SemaphoreSlim(3);
...
Task t1 = Task.Factory.StartNew(() =>
{
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});
...
Task t2 = Task.Factory.StartNew(() =>
{
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});
...
Task t3 = Task.Factory.StartNew(() =>
{
    semaphore.Wait();
    // Access a resource from the pool
    semaphore.Release();
});
```