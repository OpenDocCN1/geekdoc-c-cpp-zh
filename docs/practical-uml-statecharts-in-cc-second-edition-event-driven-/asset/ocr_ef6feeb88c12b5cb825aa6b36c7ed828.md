```
#define QS_FUN_DICTIONARY (fun_)        ((void)0)
#define QS_FLUSH()                      ((void)0)
...
#endif /* qs_dummy_h */
```

+   (1) A compile-time error is reported if the qs_dummy.h header file is included when the Q_SPY macro is defined (see also Listing 11.3(1)).

+   (2) The dummy QS initialization always returns 1, meaning successful initialization.

+   (3) Most other QS dummy macros are defined as ((void)0), which is a valid empty C expression that can be terminated with a semicolon.

+   (4) The dummy QS macro for obtaining a byte from the trace buffer always returns 0xFFFF, which means that end of data is reached. I discuss QS API for accessing the trace buffer in Section 11.3.7.

+   (5) The dummy QS macro for obtaining a block of data to output always returns a NULL pointer, which means that there is no data in the buffer. I discuss QS API for accessing the trace buffer in Section 11.3.7.

+   (6,7) The dummy QS macros for opening and closing a trace record compile as if (0) {...}. Any active code between the braces is eliminated because of the FALSE condition of the if statement.

| NOTE |
|---|
| Some trace records might contain temporary variables and expressions that are only used for the trace output. The "if (0) {" statement establishes a new scope to define such temporary variables. |

# 11.3.3 QS Critical Section

The QS target component must protect the internal integrity of the trace buffer, which is shared among concurrently running tasks and interrupts (see Figure 11.3). To guarantee mutually exclusive access to the trace buffer, QS uses the same mechanism as the rest of the QP platform, that is, QS locks interrupts on entry to the critical section of code and unlocks interrupts again on exit.