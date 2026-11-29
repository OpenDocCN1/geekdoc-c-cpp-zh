# A-14 OSFlagDel()

```
void OSFlagDel( OS_FLAG_GRP *p_grp,
                OS_OPT     opt,
                OS_ERR    *p_err );
```

| File | Called from | Code enabled by |
| :--- | :--- | :--- |
| OS_FLAG.C | Task only | OS_CFG_FLAG_EN and OS_CFG_FLAG_DEL_EN |

OSFlagDel() is used to delete an event flag group. This function should be used with care since multiple tasks may be relying on the presence of the event flag group. Generally, before deleting an event flag group, first delete all of the tasks that access the event flag group. Also, it is recommended that the user not delete kernel objects at run time.

# ARGUMENTS

+   * **p_grp** is a pointer to the event flag group to delete.
+   * **opt** specifies whether the user wants to delete the event flag group only if there are no pending tasks (`OS_OPT_DEL_NO_PEND`), or whether the event flag group should always be deleted regardless of whether or not tasks are pending (`OS_OPT_DEL_ALWAYS`). In this case, all pending task are readied.
+   * **p_err** is a pointer to a variable used to hold an error code. The error code can be one of the following:
+       * `OS_ERR_NONE` if the call is successful and the event flag group has been deleted.
+       * `OS_ERR_DEL_ISR` if the user attempts to delete an event flag group from an ISR.
+       * `OS_ERR_OBJ_PTR_NULL` if `p_grp` is a NULL pointer.
+       * `OS_ERR_OBJ_TYPE` if `p_grp` is not pointing to an event flag group.
+       * `OS_ERR_OPT_INVALID` if the user does not specify one of the options mentioned in the opt argument.
+       * `OS_ERR_TASK_WAITING` if one or more tasks are waiting on the event flag group and `OS_OPT_DEL_NO_PEND` is specified.