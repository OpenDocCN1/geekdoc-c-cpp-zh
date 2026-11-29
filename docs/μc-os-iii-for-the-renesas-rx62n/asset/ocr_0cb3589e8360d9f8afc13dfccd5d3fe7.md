The code below shows creating and starting another timer. This is performed “before” the timer task is signaled.

```
// Continuation of code from previous code listing,
:
:
OSTmrCreate((OS_TMR     ) &MyTmr2,
            (CPU_CHAR   *)"My Timer #2",
            (OS_TICK     )10,
            (OS_TICK     )0,
            (OS_OPT      )(OS_OPT_TMR_ONE_SHOT,
                            OS_OPT_TMR_CALLBACKFct2,
            (void       *)0,
            (OS_ERR     *)&err);

/* Check "err" / */
OSTmrStart((OS_TMR   *)&MyTmr,
           (OS_ERR   *)&err);

/* Check "err" */
}
```

Listing 12-3 Creating and Starting a timer - continued

µC/OS-III will calculate the match value and index as follows:

+   MatchValue           = 12 + 10
+   Index into OSCfg_TmrWheel[] = 22 % 9
+   
+   or,
+   
+   MatchValue           = 22
+   Index into OSCfg_TickWheel[] = 4

The “second timer” will be inserted at the same table entry as shown in Figure 12-10, but sorted so that the timer with the least amount of time remaining before expiration is placed at the head of the list, and the timer with the longest to wait at the end.