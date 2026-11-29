If further specifying a non-zero timeout, the task will also be inserted in the tick list. A zero value for a timeout indicates that the calling task is willing to wait forever for the desired bits.

The scheduler is then called since the current task is no longer able to run (it is waiting for the desired bits). The scheduler will run the next highest-priority task that is ready to run.

When the event flag group is posted to and the task that called OSFlagPend() has its desired bits set or cleared, a task status is examined to determine the reason why OSFlagPend() is returning to its caller. The possibilities are:

+   1) The desired bits were set (or cleared)
+   2) The pend was aborted by another task
+   3) The bits were not set (or cleared) within the specified timeout
+   4) The event flag group was deleted

When OSFlagPend() returns, the caller is notified of the above outcome through an appropriate error code.

L14-12(2) If OSFlagPend() returns with err set to OS_ERR_NONE, assume that the desired bits were set (or cleared) and the task can proceed with servicing the ISR or task that created those events. If err contains anything else, OSFlagPend() either timed out (if the timeout argument was non-zero), the pend was aborted by another task or, if the event flag group was deleted by another task. It is always important to examine the returned error code and not assume everything went as planned.

To set (or clear) event flags (either from an ISR or a task), simply call OSFlagPost(), as shown in Listing 14-13.