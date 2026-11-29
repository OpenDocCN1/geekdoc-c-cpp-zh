# A-68 OSTaskResume()

```
void OSTaskResume (OS_TCB *p_tcb,
OS_ERR *p_err)
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| OS_TASK.C | Task only | OS_CFG_TASK_SUSPEND_EN |

OSTaskResume() resumes a task suspended through the OSTaskSuspend() function. In fact, OSTaskResume() is the only function that can unsuspend a suspended task. Obviously, the suspended task can only be resumed by another task. If the suspended task is also waiting on another kernel object such as an event flag, semaphore, mutex, message queue etc., the suspension will simply be lifted (i.e., removed), but the task will continue waiting for the object.

The user can “nest” suspension of a task by calling OSTaskSuspend() and therefore must call OSTaskResume() an equivalent number of times to resume such a task. In other words, if suspending a task five times, it is necessary to unsuspend the same task five times to remove the suspension of the task.

# ARGUMENTS

+   - **p_tcb** is a pointer to the TCB of the task that is resuming. A NULL pointer is not a valid value as one cannot resume the calling task because, by definition, the calling task is running and is not suspended.
+   - **p_err** is a pointer to a variable that will contain an error code returned by this function.
+   - **OS_ERR_NONE** if the call was successful and the desired task is resumed.
+   - **OS_ERR_TASK_RESUME_ISR** if calling this function from an ISR.
+   - **OS_ERR_TASK_RESUME_SELF** if passing a NULL pointer for p_tcb. It is not possible to resume the calling task since, if suspended, it cannot be executing.
+   - **OS_ERR_TASK_NOT_SUSPENDED** if the task attempting to be resumed is not suspended.