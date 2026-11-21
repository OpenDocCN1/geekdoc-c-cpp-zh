# OSInitHookEnd()

```
void OSInitHookEnd(void)
```

| File | Called from | Code enabled in OS_CPU_C.Cif |
|---|---|---|
| OS_CPU_C.C | OSInit() | OS_CPU_HOOKS_EN == 1 |

This function is called by OSInit() at the very end of OSInit(). This function allows you to perform CPU (or other) initialization as part of OSInit(). For example, you can initialize I/O devices from OSInitHookEnd(). The function encapsulates the initialization as part of the port. The users of µC/OS-II, therefore, do no need to know anything about such additional initialization.

# Arguments

none

# Return Values

none

# Notes/Warnings

none

# Example

none