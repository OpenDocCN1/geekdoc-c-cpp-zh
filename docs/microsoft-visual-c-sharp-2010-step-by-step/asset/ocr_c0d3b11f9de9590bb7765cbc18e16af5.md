The output from this code is shown here:

```
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
Signaling CountdownEvent
CountdownEvent has been signaled 5 times
```

# The ReaderWriterLockSlim Class

The ReaderWriterLockSlim class is an advanced synchronization primitive that supports a single writer and multiple readers. The idea is that modifying (writing) to a resource requires exclusive access, but reading a resource does not; multiple readers can access the same resource at the same time.

A thread that wants to read a resource calls the EnterReadLock method of a ReaderWriterLockSlim object. This action grabs a read lock on the object. When the thread has finished with the resource, it calls the ExitReadLock method, which releases the read lock. Multiple threads can read the same resource at the same time, and each thread obtains its own read lock.

If a thread wants to modify the resource, it calls the EnterWriteLock method of the same ReaderWriterLockSlim object to obtain a write lock. If one or more threads currently have a read lock for this object, the EnterWriteLock method blocks until they are all released. The thread can then modify the resource and call the ExitWriteLock method to release the write lock. A ReaderWriterLockSlim object has only a single write lock. If another thread attempts to obtain the write lock, it is blocked until the first thread releases the write lock.

To ensure that writing threads are not blocked indefinitely, as soon as a thread requests the write lock all subsequent calls to EnterReadLock are blocked until the write lock has been obtained and released.

The blocking mechanism is similar to that used by the other primitives described in this section; it spins the processor for a number of cycles before suspending the thread if it is still blocked.

The following code creates a ReaderWriterLockSlim object to protect a shared resource and then creates three tasks. Two of the tasks obtain a read lock over the object, and the third obtains a write lock. The two tasks readerTask1 and readerTask2 can access the shared resource simultaneously, but the task writerTask can access the resource only when readerTask1 and readerTask2 have both released their read locks.