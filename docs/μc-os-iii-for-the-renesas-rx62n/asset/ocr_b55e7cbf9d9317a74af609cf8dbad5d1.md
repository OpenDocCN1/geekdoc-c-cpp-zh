The calling task needs to initialize the `.PendObjPtr` of each element of the array to point to each of the objects to be pended on. For example:

```
OS_SEM   MySem1;
OS_SEM   MySem2;
OS_SEM   MySem3;
OS_Q     MyQ1;
OS_Q     MyQ2;

void  MyTask (void)
{
    OS_ERR   err;

    OS_PEND_DATA  my_pend_multi_tbl[5];

    while (DEF_ON) {
        my_pend_multi_tbl[0].PendObjPtr = (OS_PEND_OBJ *)MySem1;   // (6)
        my_pend_multi_tbl[1].PendObjPtr = (OS_PEND_OBJ *)MySem2;
        my_pend_multi_tbl[2].PendObjPtr = (OS_PEND_OBJ *)MySem3;
        my_pend_multi_tbl[3].PendObjPtr = (OS_PEND_OBJ *)MyQ1;
        my_pend_multi_tbl[4].PendObjPtr = (OS_PEND_OBJ *)MyQ2;
        OS_PendMulti((OS_PEND_DATA *)my_pend_multi_tbl,
                     (OS_OBJ_QTY)  5,
                     (OS_TICK     ) 0,
                     (OS_OPT      )OS_OPT_PEND_BLOCKING,
                     (CPU_TS     *)&err);
        /* Check "err" */
    }
}
```

L16-(2) This argument specifies the size of the `OS_PEND_DATA` table. In the above example, this is 5.

L16-(3) Specify whether or not to timeout in case none of the objects are posted within a certain amount of time. A non-zero value indicates the number of ticks to timeout. Specifying zero indicates the task will wait forever for any of the objects to be posted.

L16-(4) The "opt" argument specifies whether to wait for objects to be posted (set opt to `OS_OPT_PEND_BLOCKING`) or not block if none of the objects have already been posted (set opt to `OS_OPT_PEND_NON_BLOCKING`).