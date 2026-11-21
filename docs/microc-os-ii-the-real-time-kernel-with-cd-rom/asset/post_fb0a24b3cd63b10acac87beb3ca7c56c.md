
## OSFlagDel()

```
OS_FLAG_GRP *OSFlagDel(OS_FLAG_GRP *pgrp, INT8U opt, INT8U *err);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 9 | OS_FLAG.C | Task | OS_FLAG_EN and OS_FLAG_DEL_EN |

OSFlagDel() is used to delete an event flag group. This function is dangerous to use because multiple tasks could be relying on the presence of the event flag group. You should always use this function with great care. Generally speaking, before you delete an event flag group, you must first delete all the tasks that access the event flag group.

### Arguments

- **pgrp**: is a pointer to the event flag group. This pointer is returned to your application when the event flag group is created [see OSFlagCreate()].
- **opt**: specifies whether you want to delete the event flag group only if there are no pending tasks (OS_DEL_NO_PEND) or whether you always want to delete the event flag group regardless of whether tasks are pending or not (OS_DEL_ALWAYS). In this case, all pending task are readied.
- **err**: is a pointer to a variable that is used to hold an error code. The error code can be one of the following:
  - OS_NO_ERR: if the call is successful and the event flag group has been deleted.
  - OS_ERR_DEL_ISR: if you attempt to delete an event flag group from an ISR.
  - OS_FLAG_INVALID_PGRP: if you pass a NULL pointer in pgrp.
  - OS_ERR_EVENT_TYPE: if pgrp is not pointing to an event flag group.
  - OS_ERR_INVALID_OPT: if you do not specify one of the two options mentioned in the opt argument.
  - OS_ERR_TASK_WAITING: if one or more task are waiting on the event flag group and you specify OS_DEL_NO_PEND.

### Returned Values

A NULL pointer if the event flag group is deleted or pgrp if the event flag group is not deleted. In the latter case, you need to examine the error code to determine the reason for the error.

### Notes/Warnings

- You should use this call with care because other tasks might expect the presence of the event flag group.
- This call can potentially disable interrupts for a long time. The interrupt-disable time is directly proportional to the number of tasks waiting on the event flag group.

### Example

```
OS_FLAG_GRP *EngineStatusFlags;

void Task (void *pdata)
{
    INT8U   err;
    OS_FLAG_GRP *pgrp;

    pdata = pdata;
    while (1) {
        .
        .
        .
        pgrp = OSFlagDel(EngineStatusFlags, OS_DEL_ALWAYS, &err);
        if (pgrp == (OS_FLAG_GRP *)0) {
            /* The event flag group was deleted */
        }
        .
        .
        .
    }
}
```

## OSFlagPend()

```
OS_FLAGS OSFlagPend(OS_FLAG_GRP *pgrp,
    OS_FLAGS flags,
    INT8U wait_type,
    INT16U timeout,
    INT8U *err);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 9 | OS_FLAG.C | Task only | OS_FLAG_EN |

OSFlagPend() is used to have a task wait for a combination of conditions (i.e., events or bits) to be set (or cleared) in an event flag group. Your application can wait for **any** condition to be set or cleared or for **all** conditions to be set or cleared. If the events that the calling task desires are not available, then the calling task is blocked until the desired conditions are satisfied or the specified timeout expires.

### Arguments

- **pgrp**: is a pointer to the event flag group. This pointer is returned to your application when the event flag group is created [see OSFlagCreate()].
- **flags**: is a bit pattern indicating which bit(s) (i.e., flags) you wish to check. The bits you want are specified by setting the corresponding bits in flags.
- **wait_type**: specifies whether you want **all** bits to be set/cleared or **any** of the bits to be set/cleared. You can specify the following arguments:
  - OS_FLAG_WAIT_CLR_ALL: You check **all** bits in `flags` to be clear (0)
  - OS_FLAG_WAIT_CLR_ANY: You check **any** bit in `flags` to be clear (0)
  - OS_FLAG_WAIT_SET_ALL: You check **all** bits in `flags` to be set (1)
  - OS_FLAG_WAIT_SET_ANY: You check **any** bit in `flags` to be set (1)
  - You can also specify whether the flags are consumed by adding `OS_FLAG_CONSUME` to the `wait_type`. For example, to wait for **any** flag in a group and then **clear** the flags that satisfy the condition, set `wait_type` to `OS_FLAG_WAIT_SET_ANY + OS_FLAG_CONSUME`
- **err**: is a pointer to an error code and can be:
  - OS_NO_ERR: No error.
  - OS_ERR_PEND_ISR: You try to call OSFlagPend from an ISR, which is not allowed.
  - OS_FLAG_INVALID_PGRP: You pass a NULL pointer instead of the event flag handle.
  - OS_ERR_EVENT_TYPE: You are not pointing to an event flag group.
  - OS_TIMEOUT: The flags are not available within the specified amount of time.
  - OS_FLAG_ERR_WAIT_TYPE: You don't specify a proper `wait_type` argument.

### Returned Value

The value of the flags in the event flag group after they are consumed (if OS_FLAG_CONSUME is specified) or the state of the flags just before OSFlagPend() returns. OSFlagPend() returns 0 if a timeout occurs.

### Notes/Warnings

- The event flag group must be created before it's used.

### Example

```
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP *EngineStatus;

void Task (void *pdata)
{
    INT8U err;
    OS_FLAGS value;

    pdata = pdata;
    for (;;) {
        value = OSFlagPend(EngineStatus,
                           ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                           OS_FLAG_WAIT_SET_ALL + OS_FLAG_CONSUME,
                           10,
                           &err);
        switch (err) {
            case OS_NO_ERR:
            /* Desired flags are available */
            break;

            case OS_TIMEOUT:
            /* The desired flags were NOT available before 10 ticks occurred */
            break;
        }
    }
}
```

## OSFlagPost()

```
OS_FLAGS OSFlagPost(OS_FLAG_GRP *pgrp,
OS_FLAGS flags,
INT8U opt,
INT8U *err);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 9 | OS_FLAG.C | Task or ISR | OS_FLAG_EN |

You set or clear event flag bits by calling OSFlagPost(). The bits set or cleared are specified in a bit mask. OSFlagPost() readies each task that has its desired bits satisfied by this call. You can set or clear bits that are already set or cleared.

### Arguments

- **pgrp**: is a pointer to the event flag group. This pointer is returned to your application when the event flag group is created [see OSFlagCreate()].
- **flags**: specifies which bits you want set or cleared. If opt is OS_FLAG_SET, each bit that is set in flags sets the corresponding bit in the event flag group. For example to set bits 0, 4, and 5, you set flags to 0x31 (note, bit 0 is the least significant bit). If opt is OS_FLAG_CLR, each bit that is set in flags will clears the corresponding bit in the event flag group. For example to clear bits 0, 4, and 5, you specify flags as 0x31 (note, bit 0 is the least significant bit).
- **opt**: indicates whether the flags are set (OS_FLAG_SET) or cleared (OS_FLAG_CLR).
- **err**: is a pointer to an error code and can be:
  - OS_NO_ERR: The call is successful.
  - OS_FLAG_INVALID_PGRP: You pass a NULL pointer.
  - OS_ERR_EVENT_TYPE: You are not pointing to an event flag group.
  - OS_FLAG_INVALID_OPT: You specify an invalid option.

### Returned Value

The new value of the event flags.

### Notes/Warnings

- Event flag groups must be created before they are used.
- The execution time of this function depends on the number of tasks waiting on the event flag group. However, the execution time is deterministic.
- The amount of time interrupts are disabled also depends on the number of tasks waiting on the event flag group.

### Example

```
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP *EngineStatusFlags;

void TaskX (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSFlagPost(EngineStatusFlags, ENGINE_START, OS_FLAG_SET, &err);
        .
        .
    }
}
```
