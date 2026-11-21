# OSFlagAccept()

```
OS_FLAGS OSFlagAccept(OS_FLAG_GRP *pgrp,
OS_FLAGS flags,
INT8U wait_type,
INT8U *err);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 9 | OS_FLAG.C | Task | OS_FLAG_EN && OS_FLAG_ACCEPT_EN |

OSFlagAccept() allows you to check the status of a combination of bits to be either set or cleared in an event flag group. Your application can check for **any** bit to be set/cleared or **all** bits to be set/cleared. This function behaves exactly as OSFlagPend() does, except that the caller does NOT block if the desired event flags are not present.

# Arguments

+   * **pgrp**: is a pointer to the event flag group. This pointer is returned to your application when the event flag group is created [see OSFlagCreate()].
+   * **flags**: is a bit pattern indicating which bit(s) (i.e., flags) you wish to check. The bits you want are specified by setting the corresponding bits in `flags`.
+   * **wait_type**: specifies whether you want **all** bits to be set/cleared or **any** of the bits to be set/cleared. You can specify the following arguments:
+       * OS_FLAG_WAIT_CLR_ALL: You check **all** bits in `flags` to be clear (0)
+       * OS_FLAG_WAIT_CLR_ANY: You check **any** bit in `flags` to be clear (0)
+       * OS_FLAG_WAIT_SET_ALL: You check **all** bits in `flags` to be set (1)
+       * OS_FLAG_WAIT_SET_ANY: You check **any** bit in `flags` to be set (1)
+       You can add OS_FLAG_CONSUME if you want the event flag(s) to be consumed by the call. For example, to wait for **any** flag in a group and then clear the flags that are present, set `wait_type` to OS_FLAG_WAIT_SET_ANY + OS_FLAG_CONSUME
+   * **err**: a pointer to an error code and can be any of the following:
+       * OS_NO_ERR: No error
+       * OS_ERR_EVENT_TYPE: You are not pointing to an event flag group
+       * OS_FLAG_ERR_WAIT_TYPE: You didn't specify a proper `wait_type` argument.
+       * OS_FLAG_INVALID_PGRP: You passed a NULL pointer instead of the event flag handle.
+       * OS_FLAG_ERR_NOT_RDY: The desired flags for which you are waiting are not available.

# Returned Values

The state of the flags in the event flag group.