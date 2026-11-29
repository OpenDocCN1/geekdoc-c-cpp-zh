```
OS_FLAG_GRP  MyEventFlagGrp;

void  MyTask (void *p_arg)
{
    OS_ERR  err;
    CPU_TS  ts;


    while (DEF_ON) {
                                               /* (1) Pointer to event flag group      */
        OSFlagPend(&MyEventFlagGrp,            /* (2) Pointer to Error returned        */
                        (OS_FLAGS )0x00,     /* Which bits to wait on                */
                        10,                  /* Maximum time to wait                 */
                        OS_OPT_PEND_BLOCKING +
                        OS_OPT_PEND_FLAG_SET_ANY, /* Option(s)                            */
                        &ts,                 /* Timestamp of when posted to          */
                        &err);               /* (2) Pointer to Error returned        */

            /* Check "err"                   */
            :
        }
    }
}
```

# Listing 14-12 Pending (or waiting) on an Event Flag Group

L14-12(1) When called, OSFlagPend() starts by checking the arguments passed to this function to ensure they have valid values. If the bits the task is waiting for are set (or cleared depending on the option), OSFlagPend() returns and indicate which flags satisfied the condition. This is the outcome that the caller expects.

If the event flag group does not contain the flags that the caller is looking for, the calling task might need to wait for the desired flags to be set (or cleared). If specifying OS_OPT_PEND_NON_BLOCKING as the option (the task is not to block), OSFlagPend() returns immediately to the caller and the returned error code indicates that the bits have not been set (or cleared).

If specifying OS_OPT_PEND_BLOCKING as the option, the calling task will be inserted in the list of tasks waiting for the desired event flag bits. The task is not inserted in priority order but simply inserted at the beginning of the list. This is done because whenever bits are set (or cleared), it is necessary to examine all tasks in this list to see if their desired bits have been satisfied.