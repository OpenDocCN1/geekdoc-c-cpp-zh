+   L13-13(5) If the mutex is owned by a task, it will point to the OS_TCB of that task.

+   L13-13(6) If the mutex is owned by a task, this field contains the “original” priority of the task that owns the mutex. This field is required in case the priority of the task must be raised to a higher priority to prevent unbounded priority inversions.

+   L13-13(7) μC/OS-III allows a task to “acquire” the same mutex multiple times. In order for the mutex to be released, the owner must release the mutex the same number of times that it was acquired. Nesting can be performed up to 250-levels deep.

+   L13-13(8) A mutex contains a timestamp, used to indicate the last time it was released. μC/OS-III assumes the presence of a free-running counter that allows applications to make time measurements. When the mutex is released, the free-running counter is read and the value is placed in this field, which is returned when OSMutexPend() returns.

Application code should never access any of the fields in this data structure directly. Instead, always use the APIs provided with μC/OS-III.

A mutual exclusion semaphore (mutex) must be created before it can be used by an application. Listing 13-14 shows how to create a mutex.

```
OS_MUTEX MyMutex; (1)

void MyTask (void *p_arg)
{
    OS_ERR err;
    :
    :
    OSMutexCreate(&MyMutex, (2)
                  "My Mutex", (3)
                  &err); (4)
    /* Check "err" */
    :
}
```

Listing 13-14 Creating a mutex