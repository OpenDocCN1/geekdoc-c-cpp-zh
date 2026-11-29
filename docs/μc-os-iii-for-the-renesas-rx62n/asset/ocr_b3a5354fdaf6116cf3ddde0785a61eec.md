| µC/OS-II [OS_CORE.C] | µC/OS-III [OS_CORE.C] | Note |
| :--- | :--- | :--- |
| void OSSchedUnlock(void) | void OSSchedUnlock(void) OS_ERR *p_err); | (7) |
| void OSStart(void) | void OSStart(void); | |
| void OSStatInit(void) | void OSStatTaskCPUUsageInit(void) OS_ERR *p_err); | (8) |
| INT16U OSVersion(void) | CPU_INT16U OSVersion(void) OS_ERR *p_err); | (9) |

Table C-17 Miscellaneous API

+   TC-17(1) Objects in µC/OS-III are named when they are created and these functions are not required in µC/OS-III.

+   TC-17(2) The implementation of the multi-pend functionality is changed from µC/OS-II. However, the purpose of multi-pend is the same, to allow a task to pend (or wait) on multiple objects. In µC/OS-III, however, it is possible to only multi-pend on semaphores and message queues and not event flags and mutexes.

+   TC-17(3) An error code is returned in µC/OS-III for this function. Initialization is successful if OS_ERR_NONE is received back from OSInit(). In µC/OS-II, there is no way of knowing whether there is an error in the configuration that caused OSInit() to fail.

+   TC-17(4) An error code is returned in µC/OS-III for this function.

+   TC-17(5) Enable or disable µC/OS-III's round-robin scheduling at run time, as well as change the default time quanta.

+   TC-17(6) A task that completes its work before its time quanta expires may yield the CPU to another task at the same priority.

+   TC-17(7) An error code is returned in µC/OS-III for this function.