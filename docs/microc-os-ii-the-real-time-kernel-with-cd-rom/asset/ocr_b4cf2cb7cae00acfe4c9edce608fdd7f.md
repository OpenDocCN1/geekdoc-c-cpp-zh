+   L6.7(3)

+   L6.7(4) OS_EventTaskRdy() then determines the bit position of the task in .OSEventTbl[], a value between 0 and OS_LOWEST_PRIO/8 + 1, and the bit mask of the HPT in .OSEventTbl[] (see Table 6.1 for possible values).

+   L6.7(5) The priority of the task being made ready to run is determined by combining the x and y indices.

+   L6.7(6) At this point, you can extract the task from the wait list. The code looks a little bit different than what was presented in Listing 6.3, but otherwise, it works just the same.

+   L6.7(7) The task control block (TCB) of the task being readied contains information that needs to be changed. Knowing the task's priority, you can obtain a pointer to that TCB.

+   L6.7(8) Because the HPT is not waiting anymore, you need to make sure that OSTimeTick() does not attempt to decrement the .OSTCBDly value of that task, which is done by forcing .OSTCBDly to 0.

+   L6.7(9) The pointer to the ECB is forced to NULL because the HPT is no longer waiting on this ECB.

+   L6.7(10) A message is sent to the HPT if OS_EventTaskRdy() is called by the POST functions for message mailboxes and message queues. This message is passed as an argument and needs to be placed in the task's TCB.

+   L6.7(11) When OS_EventTaskRdy() is called, the msk argument contains the appropriate bit mask to clear the bit in .OSTCBStat, which corresponds to the type of event signaled (OS_STAT_SEM, OS_STAT_MUTEX, OS_STAT_MBOX, or OS_STAT_Q).

+   L6.7(12)

+   L6.7(13) If .OSTCBStat indicates that the task is now ready to run, OS_EventTaskRdy() inserts this task in µC/OS-II's ready list. Note that the task might not be ready to run because it could have been explicitly suspended [see Section 4.07, “Suspending a Task, OSTaskSuspend()”, and Section 4.08, “Resuming a Task, OSTaskResume()”].

+   L6.7(14) OS_EventTaskRdy() returns the priority of the task readied.

Note that OS_EventTaskRdy() is called with interrupts disabled.

# 6.06 Making a Task Wait for an Event, OS_EventTaskWait()

Listing 6.8 shows the code for OS_EventTaskWait(). This function is called by the PEND functions of a semaphore, mutex, message mailbox, and message queue when a task must wait on an ECB. In other words, OS_EventTaskWait() removes the current task from the ready list and places it in the wait list of the ECB.