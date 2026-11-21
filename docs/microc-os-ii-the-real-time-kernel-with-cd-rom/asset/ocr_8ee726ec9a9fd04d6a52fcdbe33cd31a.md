# Listing 9.5 Waiting for event(s) of an event flag group. (Continued)

```
OS_FlagUnlink(&node);
OSTCBCur->OSTCBStat = OS_STAT_RDY;
OS_EXIT_CRITICAL();
flags_cur = (OS_FLAGS)0;
*err = OS_TIMEOUT;
} else {
if (consume == TRUE) {
switch (wait_type) {
case OS_FLAG_WAIT_SET_ALL:
case OS_FLAG_WAIT_SET_ANY:
pgrp->OSFlagFlags &= ~OSTCBCur->OSTCBFlagsRdy;
break;
case OS_FLAG_WAIT_CLR_ALL:
case OS_FLAG_WAIT_CLR_ANY:
pgrp->OSFlagFlags |= OSTCBCur->OSTCBFlagsRdy;
break;
}
}
flags_cur = pgrp->OSFlagFlags;
OS_EXIT_CRITICAL();
*err = OS_NO_ERR;
}
return (flags_cur);
}
```

+   L9.5(1) As with all µC/OS-II PEND calls, OSFlagPend() cannot be called from an ISR, and thus OSFlagPend() checks for this condition first.

+   L9.5(2)

+   L9.5(3) Assuming that the configuration constant OS_ARG_CHK_EN is set to 1, OSFlagPend() makes sure that the handle pgrp is not a NULL pointer and that pgrp points to an event flag group that should have been created by OSFlagCreate().

OSFlagPend() allows you to specify whether you SET or CLEAR flags after they satisfy the condition for which you are waiting. This process is accomplished by ADDing (or ORing) OS_FLAG_CONSUME to the wait_type argument during the call to OSFlagPend(). For example, if you want to wait for BIT0 to be SET in the event flag group and if BIT0 is in fact SET, it is cleared by OSFlagPend() if you add OS_FLAG_CONSUME to the type of wait desired, as shown below

```
OSFlagPend(OSFlagMyGrp,
(OS_FLAGS)0x01,
FLAG_WAIT_SET_ANY + OS_FLAG_CONSUME,
0,
&err);
```