it may be necessary to claim a deviation from this rule after completing an appropriate risk analysis.

The reason for this is that Windows is a nonpersistent platform as discussed above. Just before calling the current handler function, Windows resets the handler for the next occurrence of the same signal to SIG_DFL. If the handler calls signal() to reinstall itself, there is still a race window. A signal might occur between the start of the handler and the call to signal(), which would invoke the default behavior instead of the desired handler.

# 12.3.5 Exceptions

SIG34-C-EX1: For implementations with persistent signal handlers, it is safe for a handler to modify the behavior of its own signal. Behavior modifications include ignoring the signal, resetting to the default behavior, and having the signal handled by a different handler. A handler reasserting its binding is also safe but unnecessary.

The following code example resets a signal handler to the system's default behavior:

```
#include <signal.h>

void handler(int signum) {
#if !defined(_WIN32)
    if (signal(signum, SIG_DFL) == SIG_ERR) {
        /* Handle error */
    }
#endif
    /* Handle signal */
}

void func(void) {
    if (signal(SIGUSR1, handler) == SIG_ERR) {
        /* Handle error */
    }
}
```

# 12.3.6 Risk Assessment

Two signals in quick succession can trigger a race condition on nonpersistent platforms, causing the signal's default behavior despite a handler's attempt to override it.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| SIG34-C | Low | Unlikely | Low | P3 | L3 |