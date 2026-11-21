# OSTaskResume()

```
INT8U OSTaskResume(INT8U prio);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 4 | OS_TASK.C | Task only | OS_TASK_SUSPEND_EN |

OSTaskResume() resumes a task suspended through the OSTaskSuspend() function. In fact, OSTaskResume() is the only function that can unsuspend a suspended task.

# Arguments

+   prio specifies the priority of the task to resume.

# Returned Value

OSTaskResume() returns one of the these error codes:

+   - OS_NO_ERR if the call is successful.
+   - OS_TASK_RESUME_PRIO if the task you are attempting to resume does not exist.
+   - OS_TASK_NOT_SUSPENDED if the task to resume has not been suspended.
+   - OS_PRIO_INVALID if prio is higher or equal to OS_LOWEST_PRIO.

# Notes/Warnings

none

# Example

```
void TaskX (void *pdata)
{
    INT8U err;

    for (;;) {
        .
        .
        err = OSTaskResume(10); /* Resume task with priority 10 */
        if (err == OS_NO_ERR) { /* Task was resumed */
            .
            .
        }
    }
}
```