# ## A-44 OSSchedRoundRobinYield()

```
void OSSchedRoundRobinYield (OS_ERR *p_err);
```

| File | Called from | Code enabled by |
|---|---|---|
| os_core.c | Task only | OS_CFG_SCHED_ROUND_ROBIN_EN |

OSSchedRoundRobinYield() is used to voluntarily give up a task's time slot, assuming that there are other tasks running at the same priority.

# ### ARGUMENTS

+   * **p_err** is a pointer to a variable used to hold an error code:
+       * **OS_ERR_NONE**: if the call was successful.
+       * **OS_ERR_ROUND_ROBIN_1**: if there is only one task at the current priority level that is ready to run.
+       * **OS_ERR_ROUND_ROBIN_DISABLED**: if round-robin scheduling has not been enabled. See OSSchedRoundRobinCfg() to enable or disable.
+       * **OS_ERR_SCHED_LOCKED**: if the scheduler is locked and µC/OS-III cannot switch tasks.
+       * **OS_ERR_YIELD_ISR**: if calling this function from an ISR.

# ### RETURNED VALUE

None

# ### NOTES/WARNINGS

None