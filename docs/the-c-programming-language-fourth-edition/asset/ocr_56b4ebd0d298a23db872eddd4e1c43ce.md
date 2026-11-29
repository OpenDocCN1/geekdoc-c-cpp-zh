+   * Executing a return-statement.

+   * “Falling off the end” of a function; that is, simply reaching the end of the function body.

ptg10564057

This is allowed only in functions that are not declared to return a value (i.e., **void** functions) and in **main**(), where falling off the end indicates successful completion (§12.1.4).

+   * Throwing an exception that isn’t caught locally (§13.5).

+   * Terminating because an exception was thrown and not caught locally in a **noexcept** function (§13.5.1.1).

+   * Directly or indirectly invoking a system function that doesn’t return (e.g., **exit**(); §15.4).

A function that does not return normally (i.e., through a **return** or “falling off the end”) can be marked [[noreturn]] (§12.1.7).

# ## 12.1.5 inline Functions

A function can be defined to be inline. For example:

```
inline int fac(int n)
{
```