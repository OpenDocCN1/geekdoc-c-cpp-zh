# 6-3 HOW THE EXAMPLE CODE WORKS

APP.C contains most of the code for this example. main() is identical to main() shown in the previous examples.

AppTaskStart() is also nearly identical to the previous examples, except for a call to the function AppObjCreate(). This function initializes kernel objects that are used in this example. The code for AppObjCreate() is shown in Listing 6-1.

```
static void AppObjCreate (void)
{
    OS_ERR err;

    OSSemCreate ((OS_SEM *)&AppSem,
                 (CPU_CHAR *)"App Sem",
                 (OS_SEM_CTR)0,
                 (OS_ERR *)&err);

    OSFlagCreate ((OS_FLAG_GRP *)&AppFlagGrp,
                  (CPU_CHAR *)"App Flag Group",
                  (OS_FLAGS)0,
                  (OS_ERR *)&err);

    OSQCreate ((OS_Q *)&AppQ,
               (CPU_CHAR *)"App Queue",
               (OS_MSG_QTY)20,
               (OS_ERR *)&err);

    OSMutexCreate ((OS_MUTEX *)&AppMutex,
                   (CPU_CHAR *)"App Mutex",
                   (OS_ERR *)&err);
}
```

AppTaskCreate() creates two tasks called: AppTaskRx() and AppTaskTx(). These tasks are used in the post-to-pend performance measurements. AppTaskRx() has a higher priority than AppTaskTx(). AppTaskRx() receives signals or messages from AppTaskTx().

Figure 6-3 shows how the two tasks interact to perform the tests.