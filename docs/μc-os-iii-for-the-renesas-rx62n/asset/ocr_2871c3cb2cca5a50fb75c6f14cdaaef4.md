# A-18 OSFlagPost()

```
OS_FLAGS OSFlagPost (OS_FLAG_GRP *p_grp,
OS_FLAGS flags,
OS_OPT opt,
OS_ERR *p_err)
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| OS_FLAG.C | Task or ISR | OS_CFG_FLAG_EN |

Set or clear event flag bits by calling OSFlagPost(). The bits to be cleared are specified in a bit mask (i.e., the flags argument). OSFlagPost() readies each task that has its desired bits satisfied by this call. The user can set or clear bits that are already set or cleared.

# ARGUMENTS

+   - **p_grp** is a pointer to the event flag group.
+   - **flags** specifies which bits to be set or cleared. If opt is OS_OPT_POST_FLAG_SET, each bit that is set in flags will set the corresponding bit in the event flag group. For example to set bits 0, 4, and 5, set flags to 0x31 (note that bit 0 is the least significant bit). If opt is OS_OPT_POST_FLAG_CLR, each bit that is set in flags will clear the corresponding bit in the event flag group. For example to clear bits 0, 4, and 5, specify flags as 0x31 (again, bit 0 is the least significant bit).
+   - **opt** indicates whether the flags are set (OS_OPT_POST_FLAG_SET) or cleared (OS_OPT_POST_FLAG_CLR).
+   The user may also “add” OS_OPT_POST_NO_SCHED so that µC/OS-III will not call the scheduler after the post.
+   - **p_err** is a pointer to an error code and can be:
+     - OS_ERR_NONE: the call is successful.
+     - OS_ERR_FLAG_INVALID_OPT: specify an invalid option.
+     - OS_ERR_OBJ_PTR_NULL: the user passed a NULL pointer.
+     - OS_ERR_OBJ_TYPE: the user is not pointing to an event flag group.