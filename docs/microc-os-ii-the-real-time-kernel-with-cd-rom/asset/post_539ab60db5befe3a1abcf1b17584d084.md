
opt contains task-specific options. The lower 8 bits are reserved by μC/OS-II, but you can use the upper 8 bits for application-specific options. Each option consists of one or more bits. The option is selected when the bit(s) is set. The current version of μC/OS-II supports the following options:

- OS_TASK_OPT_STK_CHK specifies whether stack checking is allowed for the task.
- OS_TASK_OPT_STK_CLR specifies whether the stack needs to be cleared.
- OS_TASK_OPT_SAVE_FP specifies whether floating-point registers are saved. This option is only valid if your processor has floating-point hardware and the processor-specific code saves the floating-point registers.

Refer to uCOS_II.H for other options.

### Returned Value

OSTaskCreateExt() returns one of the following error codes:

- OS_NO_ERR if the function is successful.
- OS_PRIO_EXIST if the requested priority already exists.
- OS_PRIO_INVALID if prio is higher than OS_LOWEST_PRIO.
- OS_NO_MORE_TCB if μC/OS-II doesn't have any more OS_TCBs to assign.

### Notes/Warnings

- 1. The stack must be declared with the OS_STK type.
- 2. A task must always invoke one of the services provided by μC/OS-II to wait for time to expire, suspend the task, or wait an event to occur (wait on a mailbox, queue, or semaphore). This allows other tasks to gain control of the CPU.
- 3. You should not use task priorities 0, 1, 2, 3, OS_LOWEST_PRIO-3, OS_LOWEST_PRIO-2, OS_LOWEST_PRIO-1, and OS_LOWEST_PRIO because they are reserved for use by μC/OS-II. This leaves you with up to 56 application tasks.

### Example 1

- E1(1) The task control block is extended using a user-defined data structure called OS_TASK_USER_DATA, which in this case contains the name of the task as well as other fields.
- E1(2) The task name is initialized with the standard library function strcpy().
- E1(3) Also, assume here that the stack grows downward on the processor used (i.e., OS_STK_GROWTH is set to 1; TOS stands for top-of-stack and BOS stands for bottom-of-stack).
- E1(4) Note that stack checking has been enabled for this task, so you are allowed to call OSTaskStkChk().

```
typedef struct {
    char    OSTaskName[20];
    INT16U  OSTaskCtr;
    INT16U  OSTaskExecTime;
    INT32U  OSTaskTotExecTime;
} OS_TASK_USER_DATA;

OS_STK    TaskStk[1024];
TASK_USER_DATA TaskUserData;

void main (void)
{
    INT8U err;

    .
    OSInit();
    .
    strcpy(TaskUserData.TaskName, "MyTaskName");
    err = OSTaskCreateExt(Task,
        (void *)0,
        &TaskStk[1023],
        10,
        &TaskStk[0],
        1024,
        (void *)&TaskUserData,
        OS_TASK_OPT_STK_CHK);
    .
    OSStart();
}

void Task(void *pdata)
{
    pdata = pdata;       /* Avoid compiler warning*/
    for (;;) {
        .
        .
        .
    }
}
/* Task code*/
```

### Example 2

- E2(1) Now create a task, but this time on a processor for which the stack grows upward. The Intel MCS-51 is an example of such a processor. In this case, OS_STK_GROWTH is set to 0.
- E2(2) Note that stack checking has been enabled for this task so you are allowed to call OSTaskStkChk() (TOS stands for top-of-stack and BOS stands for bottom-of-stack).

```
OS_STK *TaskStk[1024];

void main (void)
{
    INT8U err;

    .
    OSInit();                    /* Initialize µC/OS-II */
    .
    err = OSTaskCreateExt(Task,
                          (void *)0,
                          &TaskStk[0],      /* Stack grows up (TOS) */ (1)
                          10,
                          10,
                          &TaskStk[1023],   /* Stack grows up (BOS) */ (1)
                          1024,
                          (void *)0,
                          OS_TASK_OPT_STK_CHK); /* Stack checking enabled */ (2)
    .
    OSStart();                   /* Start Multitasking */
}

void Task (void *pdata)
{
    pdata = pdata;               /* Avoid compiler warning */
    for (;;) {
        .
        .                        /* Task code */
        .
    }
}
```

## OSTaskDel()

```
INT8U OSTaskDel(INT8U prio);
```

| Chapter | File | Called from | Code enabled by |
| :--- | :--- | :--- | :--- |
| 4 | OS_TASK.C | Task only | OS_TASK_DEL_EN |

OSTaskDel() deletes a task by specifying the priority number of the task to delete. The calling task can be deleted by specifying its own priority number or OS_PRIO_SELF (if the task doesn't know its own priority number). The deleted task is returned to the dormant state. The deleted task can be re-created by calling either OSTaskCreate() or OSTaskCreateExt() to make the task active again.

### Arguments

- prio is the priority number of the task to delete. You can delete the calling task by passing OS_PRIO_SELF, in which case the next highest priority task is executed.

### Returned Value

OSTaskDel() returns one of the following error codes:

- OS_NO_ERR if the task doesn't delete itself.
- OS_TASK_DEL_IDLE if you try to delete the idle task, which of course is not allowed.
- OS_TASK_DEL_ERR if the task to delete does not exist.
- OS_PRIO_INVALID if you specify a task priority higher than OS_LOWEST_PRIO.
- OS_TASK_DEL_ISR if you try to delete a task from an ISR.

### Notes/Warnings

- 1. OSTaskDel() verifies that you are not attempting to delete the µC/OS-II idle task.
- 2. You must be careful when you delete a task that owns resources. Instead, consider using OSTaskDelReq() as a safer approach.

### Example

```
void TaskX (void *pdata)
{
    INT8U err;
    for (;;) {
        .
        .
        err = OSTaskDel(10);    /* Delete task with priority 10 */
        if (err == OS_NO_ERR) {
            .
            /* Task was deleted */
            .
        }
        .
        .
    }
}
```

## OSTaskDelReq()

```
INT8U OSTaskDelReq(INT8U prio);
```

| Chapter | File | Called from | Code enabled by |
| :--- | :--- | :--- | :--- |
| 4 | OS_TASK.C | Task only | OS_TASK_DEL_EN |

OSTaskDelReq() requests that a task delete itself. Basically, use OSTaskDelReq() when you need to delete a task that can potentially own resources (e.g., the task might own a semaphore). In this case, you don’t want to delete the task until the resource is released. The requesting task calls OSTaskDelReq() to indicate that the task needs to be deleted. Deletion of the task is, however, deferred to the task being deleted. In other words, the task is actually deleted when it regains control of the CPU. For example, suppose Task 10 needs to be deleted. The task wanting to delete this task (example Task 5) calls OSTaskDelReq(10). When Task 10 executes, it calls OSTaskDelReq(OS_PRIO_SELF) and monitors the return value. If the return value is OS_TASK_DEL_REQ, then Task 10 is asked to delete itself. At this point, Task 10 calls OSTaskDel(OS_PRIO_SELF). Task 5 knows whether Task 10 has been deleted by calling OSTaskDelReq(10) and checking the return code. If the return code is OS_TASK_NOT_EXIST, then Task 5 knows that Task 10 has been deleted. Task 5 might have to check periodically until OS_TASK_NOT_EXIST is returned.

### Arguments

prio is the task’s priority number of the task to delete. If you specify OS_PRIO_SELF, you are asking whether another task wants the current task to be deleted.

### Returned Value

OSTaskDelReq() returns one of the following error codes:

- OS_NO_ERR: if the task deletion has been registered.
- OS_TASK_NOT_EXIST: if the task does not exist. The requesting task can monitor this return code to see if the task is actually deleted.
- OS_TASK_DEL_IDLE: if you ask to delete the idle task (which is obviously not allowed).
- OS_PRIO_INVALID: if you specify a task priority higher than OS_LOWEST_PRIO or do not specify OS_PRIO_SELF.
- OS_TASK_DEL_REQ: if a task (possibly another task) requests that the running task be deleted.

### Notes/Warnings

- 1. OSTaskDelReq() verifies that you are not attempting to delete the µC/OS-II idle task.

### Example

```
void TaskThatDeletes (void *pdata) /* My priority is 5 */
{
    INT8U err;

    for (;;) {
        .
        .
        err = OSTaskDelReq(10); /* Request task #10 to delete itself */
        if (err == OS_NO_ERR) {
            while (err != OS_TASK_NOT_EXIST) {
                err = OSTaskDelReq(10);
                OSTimeDly(1); /* Wait for task to be deleted */
            }
            .
            /* Task #10 has been deleted */
        }
        .
        .
    }
}
```

```
void TaskToBeDeleted (void *pdata) /* My priority is 10 */
{
    .
    .
    pdata = pdata;
    for (;;) {
        OSTimeDly(1);
        if (OSTaskDelReq(OS_PRIO_SELF) == OS_TASK_DEL_REQ) {
            /* Release any owned resources; */
            /* De-allocate any dynamic memory; */
            OSTaskDel(OS_PRIO_SELF);
        }
    }
}
```
