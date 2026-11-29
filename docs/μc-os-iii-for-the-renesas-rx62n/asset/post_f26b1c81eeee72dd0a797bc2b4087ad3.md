
waiting for the semaphore to be signaled. This allows the calling task to perform other post functions (if needed) and make all the posts take effect simultaneously. Note that OS_OPT_POST_NO_SCHED is "additive," meaning that it can be used with either of the previous options. You can specify:

- OS_OPT_POST_1
- OS_OPT_POST_ALL
- OS_OPT_POST_1 + OS_OPT_POST_NO_SCHED
- OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED

## OS SEM

![](img/ef2060a572efd7e3a5e73acf821080ba_275_0.png)

Figure 14-6 Tasks waiting for semaphore

L14-5(3) OSSemPost() returns an error code based on the outcome of the call. If the call was successful, err will contain OS_ERR_NONE. If not, the error code will indicate the reason for the error (see Appendix A, "µC/OS-III API Reference" on page 383 for a list of possible error codes for OSSemPost().)

## 14-2 TASK SEMAPHORE

Signaling a task using a semaphore is a very popular method of synchronization and, in μC/OS-III, each task has its own built-in semaphore. This feature not only simplifies code, but is also more efficient than using a separate semaphore object. The semaphore, which is built into each task, is shown in Figure 14-7.

Task semaphore services in μC/OS-III start with the OSTaskSem???() prefix, and the services available to the application programmer are described in Appendix A, “μC/OS-III API Reference” on page 383. Task semaphores are built into μC/OS-III and cannot be disabled at compile time as can other services. The code for task semaphores is found in OS_TASK.C.

Use this feature if the code knows which task to signal when the event occurs. For example, if receiving an interrupt from an Ethernet controller, signal the task responsible for processing the received packet as it is preferable to perform this processing using a task instead of the ISR.

![](img/ef2060a572efd7e3a5e73acf821080ba_276_0.png)

Figure 14-7 Semaphore built-into a Task

There is a variety of operations to perform on task semaphores, summarized in Table 14-2.

| Function Name | Operation |
|---|---|
| OSTaskSemPend() | Wait on a task semaphore. |
| OSTaskSemPendAbort() | Abort the wait on a task semaphore. |
| OSTaskSemPost() | Signal a task. |
| OSTaskSemSet() | Force the semaphore count to a desired value. |

Table 14-2 Task Semaphore API summary

### 14-2-1 PENDING (i.e., WAITING) ON A TASK SEMAPHORE

When a task is created, it automatically creates an internal semaphore with an initial value of zero (0). Waiting on a task semaphore is quite simple, as shown in Listing 14-6.

```
void MyTask (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;
    :
    while (DEF_ON) {
        OSTaskSemPend(10,
                      OS_OPT_PEND_BLOCKING,
                      &ts,
                      &err);
        /* Check "err" */
        :
    }
}
```

Listing 14-6 Pending (or waiting) on Task's internal semaphore

- L14-6(1) A task pends (or waits) on the task semaphore by calling OSTaskSemPend(). There is no need to specify which task, as the current task is assumed. The first argument is a timeout specified in number of clock ticks. The actual timeout obviously depends on the tick rate. If the tick rate (see OS_CFG_APP.H) is set to 1000, a timeout of 10 ticks represents 10 milliseconds. Specifying a timeout of zero (0) means that the task will wait forever for the task semaphore.

- L14-6(2) The second argument specifies how to pend. There are two options: OS_OPT_PEND_BLOCKING and OS_OPT_PEND_NON_BLOCKING. The blocking option means that, if the task semaphore has not been signaled (or posted to), the task will wait until the semaphore is signaled, the pend is aborted by another task or, until the timeout expires.

- L14-6(3) When the semaphore is signaled, μC/OS-III reads a “timestamp” and places it in the receiving task’s OS_TCB. When OSTaskSemPend() returns, the value of the timestamp is placed in the local variable “ts”. This feature captures “when” the signal actually happened. Call OS_TS_GET() to read the current timestamp and compute the difference. This establishes how long it took for the task to receive the signal from the posting task or ISR.

- L14-6(4) OSTaskSemPend() returns an error code based on the outcome of the call. If the call was successful, err will contain OS_ERR_NONE. If not, the error code will indicate the reason of the error (see Appendix A, "μC/OS-III API Reference" on page 383 for a list of possible error code for OSTaskSemPend().)

### 14-2-2 POSTING (i.e., SIGNALING) A TASK SEMAPHORE

An ISR or a task signals a task by calling OSTaskSemPost(), as shown in Listing 14-7.

```
OS_TCB  MyTaskTCB;

void  MyISR (void *p_arg)
{
    OS_ERR  err;


    OSTaskSemPost(&MyTaskTCB,        (1)
                 OS_OPT_POST_NONE,   (2)
                 &err);              (3)

    /* Check "err" */
    :
    :
}
```

Listing 14-7 Posting (or signaling) a Semaphore

- L14-7(1) A task posts (or signals) the task by calling OSTaskSemPost(). It is necessary to pass the address of the desired task’s OS_TCB. Of course, the task must exist.

- L14-7(2) The next argument specifies how the user wants to post. There are only two choices.

Specify OS_OPT_POST_NONE, which indicates the use of the default option of calling the scheduler after posting the semaphore.

Or, specify OS_OPT_POST_NO_SCHED to indicate that the scheduler is not to be called at the end of OSTaskSemPost(), possibly because there will be additional postings, and rescheduling would take place when finished (the last post would not specify this option).

- L14-7(3) OSTaskSemPost() returns an error code based on the outcome of the call. If the call was successful, err will contain OS_ERR_NONE. If not, the error code will indicate the reason of the error (see Appendix A, “μC/OS-III API Reference” on page 383 for a list of possible error codes for OSTaskSemPost().)

### 14-2-3 BILATERAL RENDEZVOUS

Two tasks can synchronize their activities by using two task semaphores, as shown in Figure 14-8, and is called a _bilateral rendezvous_. A bilateral rendezvous is similar to a unilateral rendezvous, except that both tasks must synchronize with one another before proceeding. A bilateral rendezvous cannot be performed between a task and an ISR because an ISR cannot wait on a semaphore.

![](img/ef2060a572efd7e3a5e73acf821080ba_279_0.png)

The code for a bilateral rendezvous is shown in Listing 14-8. Of course, a bilateral rendezvous can use two separate semaphores, but the built-in task semaphore makes setting up this type of synchronization quite straightforward.

```
OS_TCB MyTask1_TCB;
OS_TCB MyTask2_TCB;

void Task1 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        :
        OSTaskSemPost(&MyTask2_TCB,
                       OS_OPT_POST_NONE,
                       &err);   (1)

        /* Check "err" */
        OSTaskSemPend(&MyTask1_TCB,
                       OS_OPT_PEND_BLOCKING,
                       &ts,
                       &err);   (2)

        /* Check "err" */
        :
    }
}

void Task2 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        :
        OSTaskSemPost(&MyTask1_TCB,
                       OS_OPT_POST_NONE,
                       &err);   (3)

        /* Check "err" */
        OSTaskSemPend(&MyTask2_TCB,
                       OS_OPT_PEND_BLOCKING,
                       &ts,
                       &err);   (4)

        /* Check "err" */
        :
    }
}
```

Listing 14-8 Tasks synchronizing their activities

- L14-8(1) Task #1 is executing and signals Task #2's semaphore.

- L14-8(2) Task #1 pends on its internal semaphore to synchronize with Task #2. Because Task #2 has not executed yet, Task #1 is blocked waiting on its semaphore to be signaled. µC/OS-III context switches to Task #2.

- L14-8(3) Task #2 executes, and signals Task #1's semaphore.

- L14-8(4) Since it has already been signaled, Task #2 is now synchronized to Task #1. If Task #1 is higher in priority than Task #2, µC/OS-III will switch back to Task #1. If not, Task #2 continues execution.

## 14-3 EVENT FLAGS

Event flags are used when a task needs to synchronize with the occurrence of multiple events. The task can be synchronized when any of the events have occurred, which is called disjunctive synchronization (logical OR). A task can also be synchronized when all events have occurred, which is called conjunctive synchronization (logical AND). Disjunctive and conjunctive synchronization are shown in Figure 14-9.

The application programmer can create an unlimited number of event flag groups (limited only by available RAM). Event flag services in μC/OS-III start with the `OSFlag???()` prefix. The services available to the application programmer are described in Appendix A, “μC/OS-III API Reference” on page 383.

The code for event flag services is found in the file `OS_FLAG.C`, and is enabled at compile time by setting the configuration constant `OS_CFG_FLAG_EN` to 1 in `OS_CFG.H`.
