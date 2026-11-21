.OSEventCnt is used to hold the semaphore count when the ECB is used for a semaphore (see Chapter 7, “Semaphore Management”) or the mutex and PIP when the ECB is used for a mutex (see Chapter 8, “Mutual Exclusion Semaphores”).

# Figure 6.2 Event Control Block (ECB).

![](bbox=[0.25, 0.2, 0.7, 0.46])

Each task that needs to wait for the event to occur is placed in the wait list, which consists of the two variables, .OSEventGrp and .OSEventTbl[]. Note that I used a dot (.) in front of the variable name to indicate that the variable is part of a data structure. Task priorities are grouped (eight tasks per group) in .OSEventGrp. Each bit in .OSEventGrp is used to indicate when any task in a group is waiting for the event to occur. When a task is waiting, its corresponding bit is set in the wait table, .OSEventTbl[]. The size (in bytes) of .OSEventTbl[] depends on OS_LOWEST_PRIO (see uCOS_II.H). This allows µC/OS-II to reduce the amount of RAM (i.e., data space) when the application requires just a few task priorities.

The task that is resumed when the event occurs is the highest priority task waiting for the event and corresponds to the lowest priority number that has a bit set in .OSEventTbl[]. The relationship between .OSEventGrp and .OSEventTbl[] is shown in Figure 6.3 and is given by the following rules.

+   - Bit 0 in .OSEventGrp is 1 when any bit in .OSEventTbl[0] is 1.
+   - Bit 1 in .OSEventGrp is 1 when any bit in .OSEventTbl[1] is 1.
+   - Bit 2 in .OSEventGrp is 1 when any bit in .OSEventTbl[2] is 1.
+   - Bit 3 in .OSEventGrp is 1 when any bit in .OSEventTbl[3] is 1.
+   - Bit 4 in .OSEventGrp is 1 when any bit in .OSEventTbl[4] is 1.
+   - Bit 5 in .OSEventGrp is 1 when any bit in .OSEventTbl[5] is 1.
+   - Bit 6 in .OSEventGrp is 1 when any bit in .OSEventTbl[6] is 1.
+   - Bit 7 in .OSEventGrp is 1 when any bit in .OSEventTbl[7] is 1.