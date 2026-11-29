# # A-90 OSTmrStart()

```
CPU_BOOLEAN OSTmrStart ( OS_TMR *p_tmr,
             OS_ERR *p_err );
```

| File | Called from | Code enabled by |
|---|---|---|
| os_tmr.c | Task only | OS_CFG_TMR_EN |

OSTmrStart() allows the user to start (or restart) the countdown process of a timer. The timer must have previously been created.

# ## ARGUMENTS

**p_tmr** is a pointer to the timer to start (or restart).

**p_err** a pointer to an error code and can be any of the following:

+   - OS_ERR_NONE if the timer was started.
+   - OS_ERR_OBJ_TYPE 'p_tmr' is not pointing to a timer.
+   - OS_ERR_TMR_INVALID if p_tmr is a NULL pointer.
+   - OS_ERR_TMR_INACTIVE p_tmr is pointing to an inactive timer. In other words, this error occurs if pointing to a timer that has been deleted or was not created.
+   - OS_ERR_TMR_INVALID_STATE the timer is in an invalid state.
+   - OS_ERR_TMR_ISR This function is called from an ISR, which is not allowed.

# ## RETURNED VALUES

+   - DEF_TRUE if the timer was started
+   - DEF_FALSE if an error occurred.