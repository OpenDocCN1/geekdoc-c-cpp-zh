# D-4 MISRA-C:2004, RULE 15.2 (REQUIRED)

# Rule Description

An unconditional break statement shall terminate every non-empty switch clause.

# Offending code appears as

```
switch (value) {
    case constant_value:
        /* Code */
        return;
}
```

# Rule suppressed

The problem involves using a return statement to exit the function instead of using a break. When adding a “break” statement after the return, the compiler complains about the unreachable code of the “break” statement.

# Occurs in

+   - OS_FLAG.C
+   - OS_MUTEX.C
+   - OS_Q.C
+   - OS_TMR.C