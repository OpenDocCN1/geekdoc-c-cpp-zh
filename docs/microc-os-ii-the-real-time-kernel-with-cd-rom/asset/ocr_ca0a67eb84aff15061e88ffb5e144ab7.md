# Notes/Warnings

+   1. Mutexes must be created before they are used.

+   2. You should **not** suspend the task that owns the mutex, have the mutex owner wait on any other µC/OS-II objects (i.e., semaphore, mailbox, or queue), and delay the task that owns the mutex. In other words, your code should hurry up and release the resource as quickly as possible.

# Example

```
OS_EVENT *DispMutex;

void DispTask (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        OSMutexPend(DispMutex, 0, &err);       /* The only way this task continues is if ... */
        .                                       /* ... the mutex is available or signaled!    */
        .
    }
}
```