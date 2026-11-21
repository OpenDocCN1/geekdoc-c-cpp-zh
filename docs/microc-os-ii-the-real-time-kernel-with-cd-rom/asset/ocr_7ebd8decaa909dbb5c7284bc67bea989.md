# 9.04 Setting or Clearing Event(s) in an Event Flag Group, OSFlagPost()

The code for either setting or clearing bits in an event flag group is done by calling OSFlagPost(), and the code for this function is shown in Listing 9.7.

# Listing 9.7 Setting or clearing bits (i.e., events) in an event flag group.

```
OS_FLAGS  OSFlagPost (OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT8U opt, INT8U *err)
{
#if OS_CRITICAL_METHOD == 3
    OS_CPU_SR  cpu_sr;
#endif
    OS_FLAG_NODE *pnode;
    BOOLEAN      sched;
    OS_FLAGS     flags_cur;
    OS_FLAGS     flags_rdy;

#if OS_ARG_CHK_EN > 0
    if (pgrp == (OS_FLAG_GRP *)0) {                                  (1)
        *err = OS_FLAG_INVALID_PGRP;
        return ((OS_FLAGS)0);
    }

    if (pgrp->OSFlagType != OS_EVENT_TYPE_FLAG) {                    (2)
        *err = OS_ERR_EVENT_TYPE;
        return ((OS_FLAGS)0);
    }
#endif
    OS_ENTER_CRITICAL();
    switch (opt) {                                                   (3)
        case OS_FLAG_CLR:
            pgrp->OSFlagFlags &= ~flags;                             (4)
            break;

        case OS_FLAG_SET:
            pgrp->OSFlagFlags |= flags;                              (5)
            break;
```