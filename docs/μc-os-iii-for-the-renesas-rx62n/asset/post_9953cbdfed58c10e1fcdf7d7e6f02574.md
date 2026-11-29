
There are a number of operations the application is able to perform on semaphores, summarized in Table 13-2. In this chapter, only three functions used most often are discussed: OSSemCreate(), OSSemPend(), and OSSemPost(). Other functions are described in Appendix A, “µC/OS-III API Reference” on page 383. When semaphores are used for sharing resources, every semaphore function must be called from a task and never from an ISR. The same limitation does not apply when using semaphores for signaling, as described later in Chapter 13.

| Function Name | Operation |
| :--- | :--- |
| OSSemCreate() | Create a semaphore. |
| OSSemDel() | Delete a semaphore. |
| OSSemPend() | Wait on a semaphore. |
| OSSemPendAbort() | Abort the wait on a semaphore. |
| OSSemPost() | Release or signal a semaphore. |
| OSSemSet() | Force the semaphore count to a desired value. |

Table 13-2 Semaphore API summary

## 13-3-1 BINARY SEMAPHORES

A task that wants to acquire a resource must perform a Wait (or Pend) operation. If the semaphore is available (the semaphore value is greater than 0), the semaphore value is decremented, and the task continues execution (owning the resource). If the semaphore’s value is 0, the task performing a Wait on the semaphore is placed in a waiting list, µC/OS-III allows a timeout to be specified. If the semaphore is not available within a certain amount of time, the requesting task is made ready to run, and an error code (indicating that a timeout has occurred) is returned to the caller.

A task releases a semaphore by performing a Signal (or Post) operation. If no task is waiting for the semaphore, the semaphore value is simply incremented. If there is at least one task waiting for the semaphore, the highest-priority task waiting on the semaphore is made ready to run, and the semaphore value is not incremented. If the readied task has a higher priority than the current task (the task releasing the semaphore), a context switch occurs and the higher-priority task resumes execution. The current task is suspended until it again becomes the highest-priority task that is ready to run.

The operations described above are summarized using the pseudo-code shown in Listing 13-5.

```
OS_SEM MySem;                                       (1)

void  main (void)
{
    OS_ERR  err;

    OSInit(&err);

    OSSemCreate(&MySem,
               "My Semaphore",                       (3)
               1,                                    (4)
               &err);                                (5)
    /* Check "err" */
    /* Create task(s) */
    OSStart(&err);
    while (DEF_ON) {
    }
}
```

### Listing 13-5 Using a semaphore to access a shared resource

- L13-5(1) The application must declare a semaphore as a variable of type OS_SEM. This variable will be referenced by other semaphore services.
- L13-5(2) Create a semaphore by calling OSSemCreate() and pass the address to the semaphore allocated in (1). The semaphore must be created before it can be used by other tasks. Here, the semaphore is initialized in startup code (i.e., main()), however it could also be initialized by a task (but it must be initialized before it is used).
- L13-5(3) Assign an ASCII name to the semaphore, which can be used by debuggers or µC/Probe to easily identify the semaphore. Storage for the ASCII characters is typically in ROM, which is typically more plentiful than RAM. If it is necessary to change the name of the semaphore at runtime, store the characters in an array in RAM and simply pass the address of the array to OSSemCreate(). Of course, the array must be NULL terminated.
- L13-5(4) Specify the initial value of the semaphore. Initialize the semaphore to 1 when the semaphore is used to access a single shared resource (as in this example).
- L13-5(5) OSSemCreate() returns an error code based on the outcome of the call. If all the arguments are valid, err will contain OS_ERR_NONE. Refer to the description of OSSemCreate() in Appendix A, “µC/OS-III API Reference” on page 383 for a list of other error codes and their meaning.

```
void Task1 (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;

    while (DEF_ON) {
        OSSemPend(&MySem,
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);
        switch (err) {
        case OS_ERR_NONE:
            Access Shared Resource;
            OSSemPost(&MySem,
                      OS_OPT_POST_1,
                      &err);
            /* Check "err" */
            break;

        case OS_ERR_PEND_ABORT:
            /* The pend was aborted by another task */
            break;

        case OS_ERR_OBJ_DEL:
            /* The semaphore was deleted */
            break;

        default:
            /* Other errors */
            break;
        }
    }
}
```

### Listing 13-6 Using a semaphore to access a shared resource

- L13-6(6) The task pends (or waits) on the semaphore by calling OSSemPend(). The application must specify the desired semaphore to wait upon, and the semaphore must have been previously created.
- L13-6(7) The next argument is a timeout specified in number of clock ticks. The actual timeout depends on the tick rate. If the tick rate (see OS_CFG_APP.H) is set to 1000, a timeout of 10 ticks represents 10 milliseconds. Specifying a timeout of zero (0) means waiting forever for the semaphore.
- L13-6(8) The third argument specifies how to wait. There are two options: OS_OPT_PEND_BLOCKING and OS_OPT_PEND_NON_BLOCKING. The blocking option means that if the semaphore is not available, the task calling OSSemPend() will wait until the semaphore is posted or until the timeout expires. The non-blocking option indicates that if the semaphore is not available, OSSemPend() will return immediately and not wait. This last option is rarely used when using a semaphore to protect a shared resource.
- L13-6(9) When the semaphore is posted, µC/OS-III reads a “timestamp” and returns this timestamp when OSSemPend() returns. This feature allows the application to know “when” the post happened and the semaphore was released. At this point, OS_TS_GET() is read to get the current timestamp and compute the difference, indicating the length of the wait.
- L13-6(10) OSSemPend() returns an error code based on the outcome of the call. If the call is successful, err will contain OS_ERR_NONE. If not, the error code will indicate the reason for the error. See Appendix A, “µC/OS-III API Reference” on page 383 for a list of possible error code for OSSemPend(). Checking for error return values is important since other tasks might delete or otherwise abort the pend. However, it is not a recommended practice to delete kernel objects at run time as the action may cause serious problems.
- L13-6(11) The resource can be accessed when OSSemPend() returns, if there are no errors.
- L13-6(12) When finished accessing the resource, simply call OSSemPost() and specify the semaphore to be released.
- L13-6(13) OS_OPT_POST_1 indicates that the semaphore is signaling a single task, if there are many tasks waiting on the semaphore. In fact, always specify this option when a semaphore is used to access a shared resource.
- L13-6(14) As with most µC/OS-III functions, specify the address of a variable that will receive an error message from the call.

```
void Task2 (void *p_arg)
{
    OS_ERR err;
    CPU_TS ts;

    while (DEF_ON) {
        ;
        OSSemPend(&MySem,             (15)
                  0,
                  OS_OPT_PEND_BLOCKING,
                  &ts,
                  &err);

        switch (err) {
        case OS_ERR_NONE:
            Access Shared Resource;
            OSSemPost(&MySem,
                      OS_OPT_POST_1,
                      &err);
            /* Check err */
            break;

        case OS_ERR_PEND_ABORT:
            /* The pend was aborted by another task */
            break;

        case OS_ERR_OBJ_DEL:
            /* The semaphore was deleted */
            break;

        default:
            /* Other errors */
            ;
        }
    }
}
```

### Listing 13-7 Using a semaphore to access a shared resource

- L13-7(15) Another task wanting to access the shared resource needs to use the same procedure to access the shared resource.
