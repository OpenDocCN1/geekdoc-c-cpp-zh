# OSMutexDel()

```
OS_EVENT *OSMutexDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 8 | OS_MUTEX.C | Task | OS_MUTEX_EN and OS_MUTEX_DEL_EN |

OSMutexDel() is used to delete a mutex. This function is dangerous to use because multiple tasks could attempt to access a deleted mutex. You should always use this function with great care. Generally speaking, before you delete a mutex, you must first delete all the tasks that can access the mutex.

# Arguments

+   * **pevent**: is a pointer to the mutex. This pointer is returned to your application when the mutex is created [see OSMutexCreate()].
+   * **opt**: specifies whether you want to delete the mutex only if there are no pending tasks (OS_DEL_NO_PEND) or whether you always want to delete the mutex regardless of whether tasks are pending or not (OS_DEL_ALWAYS). In this case, all pending task are readied.
+   * **err**: is a pointer to a variable that is used to hold an error code. The error code can be one of the following:
+       * OS_NO_ERR: if the call is successful and the mutex has been deleted.
+       * OS_ERR_DEL_ISR: if you attempt to delete a mutex from an ISR.
+       * OS_ERR_INVALID_OPT: if you don't specify one of the two options mentioned in the opt argument.
+       * OS_ERR_TASK_WAITING: if one or more task are waiting on the mutex and you specify OS_DEL_NO_PEND.
+       * OS_ERR_EVENT_TYPE: if pevent is not pointing to a mutex.
+       * OS_ERR_PEVENT_NULL: if no more OS_EVENT structures are available.

# Returned Value

A NULL pointer if the mutex is deleted or pevent if the mutex is not deleted. In the latter case, you need to examine the error code to determine the reason.

# Notes/Warnings

+   1. You should use this call with care because other tasks might expect the presence of the mutex.