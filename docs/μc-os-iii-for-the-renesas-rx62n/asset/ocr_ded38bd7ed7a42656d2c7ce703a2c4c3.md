F12-8(3) Each entry in the table contains three fields: .NbrEntriesMax, .NbrEntries and .FirstPtr. .NbrEntries indicates how many timers are linked to this table entry. .NbrEntriesMax keeps track of the highest number of entries in the table. Finally, .FirstPtr contains a pointer to a doubly linked list of timers (through the tasks OS_TMR) belonging into the list at that table position.

The counter is incremented by OSTmrTask() every time the tick ISR signals the task.

Timers are inserted in the timer list by calling OSTmrStart(). However, a timer must be created before it can be used.

An example to illustrate the process of inserting a timer in the timer list is as follows. Let's assume that the timer list is completely empty, OS_CFG_TMR_WHEEL_SIZE is configured to 9, and the current value of OSTmrTickCtr is 12 as shown in Figure 12-9. A timer is placed in the timer list when calling OSTmrStart(), and assumes that the timer was created with a delay of 1 and that this timer will be a one-shot timer as follows:

```
OS_TMR MyTmr1;
OS_TMR MyTmr2;

void MyTask (void *p_arg)
{
    OS_ERR err;

    while (DEF_ON) {
        ;
        OSTmrCreate((OS_TMR   *)&MyTmr1,
                    (CPU_CHAR   *)"My Timer #1",
                    (OS_TICK     )1,
                    (OS_TICK     )0,
                    (OS_OPT      )OS_OPT_TMR_ONE_SHOT,
                    (OS_TMR_CALLBACK_PTR)&MyAppTmrCallbackFct,
                    (void       *)0,
                    (OS_ERR     *)&err);

        /* Check "err" */
        OSTmrStart((OS_TMR   *)&MyTmr1,
                   (OS_ERR   *)&err);

        /* Check "err" */
        // Continues in the next code listing!
}
```