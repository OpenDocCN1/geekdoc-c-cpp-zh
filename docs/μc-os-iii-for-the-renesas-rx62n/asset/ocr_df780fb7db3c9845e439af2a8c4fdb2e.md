Even for users who understand the internals of the OS_SEM data type, the application code should never access any of the fields in this data structure directly. Instead, always use the APIs provided with µC/OS-III.

Semaphores must be created before they can be used by an application. Listing 14-3 shows how to create a semaphore.

```
OS_SEM MySem;                                  (1)

void MyCode (void)
{
    OS_ERR err;
    :
    OSSemCreate(&MySem,                        (2)
               "My Semaphore",                 (3)
               (OS_SEM_CTR)0,                  (4)
               &err);                          (5)
    /* Check "err" */
    :
}
```

# Listing 14-3 Creating a Semaphore

+   L14-3(1) The application must declare a variable of type OS_SEM This variable will be referenced by other semaphore services.

+   L14-3(2) Create a semaphore by calling OSSemCreate() and pass the address to the semaphore allocated in (1).

+   L14-3(3) Assign an ASCII name to the semaphore, which can used by debuggers or µC/Probe to easily identify this semaphore.

+   L14-3(4) Initialize the semaphore to zero (0) when using a semaphore as a signaling mechanism.

+   L14-3(5) OSSemCreate() returns an error code based on the outcome of the call. If all arguments are valid, err will contain OS_ERR_NONE.