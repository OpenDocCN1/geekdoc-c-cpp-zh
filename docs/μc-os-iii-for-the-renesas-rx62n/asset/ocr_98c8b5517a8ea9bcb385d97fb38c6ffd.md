# **Rule suppressed**

There is no choice other than to suppress or add a fictitious size, which would not be proper. For example, we could specify a size of 1 and the MISRA-C:2004 would pass.

# **Occurs in:**

+   OS_.H

# # D-3 MISRA-C:2004, RULE 14.7 (REQUIRED)

# **Rule Description**

A function shall have a single point of exit at the end of the function.

# **Offending code appears as**

```
if (argument is invalid) {
    Set error code;
    return;
}
```

# **Rule suppressed**

We prefer to exit immediately upon finding an invalid argument rather than create nested "if" statements.

# **Occurs in:**

+   OS_CORE.C
+   OS_FLAG.C
+   OS_INT.C
+   OS_MEM.C
+   OS_MUTEX.C
+   OS_PEND_MULTI.C
+   OS_PRIO.C
+   OS_Q.C
+   OS_SEM.C
+   OS_STAT.C
+   OS_TASK.C
+   OS_TICK.C
+   OS_TIME.C
+   OS_TMR.C