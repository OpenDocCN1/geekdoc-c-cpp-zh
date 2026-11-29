| Code | Description |
| :--- | :--- |
| OS_ERR_PEND_ABORT | the wait on the flags was aborted by another task that called OSFlagPendAbort(). |
| OS_ERR_PEND_ISR | An attempt was made to call OSFlagPend from an ISR, which is not allowed. |
| OS_ERR_SCHED_LOCKED | When calling this function while the scheduler was locked. |
| OS_ERR_PEND_WOULD_BLOCK | if specifying non-blocking but the flags were not available and the call would block if the user had specified OS_OPT_PEND_BLOCKING. |
| OS_ERR_TIMEOUT | the flags are not available within the specified amount of time. |

# ## RETURNED VALUES

The flag(s) that cause the task to be ready, 0 if either none of the flags are ready, or indicate an error occurred.

# ## NOTES/WARNINGS

The event flag group must be created before it is used.