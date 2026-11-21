+   L4.14(2) Because μC/OS-II cannot have multiple tasks running at the same priority, OSTaskChangePrio() needs to check that the new desired priority is available.

+   L4.14(3) If the desired priority is available, μC/OS-II reserves the priority by loading something into OSTCBPrioTbl[newprio], thus reserving that entry, which allows OSTaskChangePrio() to re-enable interrupts and know that no other task can either create a task at the desired priority or have another task call OSTaskChangePrio() by specifying the same new priority.

+   L4.14(4) OSTaskChangePrio() precomputes some values that are stored in the task’s OS_TCB. These values are used to put in or remove the task from the ready list (see Section 3.04, “Ready List”).

+   L4.14(5) OSTaskChangePrio() then checks to see if the current task is attempting to change its own priority.

+   L4.14(6) Next, we see if the task for which OSTaskChangePrio() is trying to change the priority exists. Obviously, if it’s the current task, this test succeeds.

+   L4.14(17) However, if OSTaskChangePrio() is trying to change the priority of a task that doesn’t exist, it must relinquish the “reserved” priority back to the priority table, OSTCBPrioTbl[], and return an error code to the caller.

+   L4.14(7) OSTaskChangePrio() now removes the pointer to the OS_TCB of the task from the priority table by inserting a NULL pointer, which makes the old priority available for reuse.

+   L4.14(8) Then, we check to see if the task for which OSTaskChangePrio() is changing the priority is ready to run.

+   L4.14(9)

+   L4.14(10) If the task is ready to run, the task must be removed from the ready list at the current priority and inserted back into the ready list at the new priority. Note here that OSTaskChangePrio() uses the precomputed values [L4.14(4)] to insert the task in the ready list.

+   L4.14(11) If the task is not ready, it could be waiting on a semaphore, mutex, mailbox, or queue. OSTaskChangePrio() knows that the task is waiting for one of these events if the OSTCBEventPtr is non-NULL.

+   L4.14(12) If the task is waiting for an event, OSTaskChangePrio() must remove the task from the wait list (at the old priority) of the event control block (see Chapter 6, “Event Control Blocks”) and insert the task back into the wait list, but this time at the new priority. The task could be waiting for time to expire (see Chapter 5, “Time Management”) or the task could be suspended [see section 4.07, Suspending a Task, OSTaskSuspend()]. In these cases, items L4.14(8) through L4.14(12) are skipped.

+   L4.14(13) Next, OSTaskChangePrio() stores a pointer to the task’s OS_TCB in OSTCBPrioTbl[].

+   L4.14(14)

+   L4.14(15) The new priority is saved in the OS_TCB, and the precomputed values are also saved in the OS_TCB.

+   L4.14(16) After OSTaskChangePrio() exits the critical section, the scheduler is called in case the new priority is higher than the old priority or the priority of the calling task.