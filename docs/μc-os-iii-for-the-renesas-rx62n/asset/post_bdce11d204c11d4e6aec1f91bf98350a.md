
## 6-2 THE READY LIST

Tasks that are ready to run are placed in the Ready List. As shown in Figure 6-1, the ready list is an array (OSRdyList[]) containing OS_CFG_PRIO_MAX entries, with each entry defined by the data type OS_RDY_LIST (see OS.H). An OS_RDY_LIST entry consists of three fields: .Entries, .TailPtr and .HeadPtr.

.Entries contains the number of ready-to-run tasks at the priority level corresponding to the entry in the ready list. .Entries is set to zero (0) if there are no tasks ready to run at a given priority level.

.TailPtr and .HeadPtr are used to create a doubly linked list of all the tasks that are ready at a specific priority. .HeadPtr points to the head of the list and .TailPtr points to its tail.

The “index” into the array is the priority level associated with a task. For example, if a task is created at priority level 5 then it will be inserted in the table at OSRdyList[5] if that task is ready to run.

Table 6-2 shows the functions that µC/OS-III uses to manipulate entries in the ready list. These functions are internal to µC/OS-III and the application code must never call them.

| Function | Description |
| --- | --- |
| OS_RdyListInit() | Initialize the ready list to “empty” (see Figure 6-4) |
| OS_RdyListInsert() | Insert a TCB into the ready list |
| OS_RdyListInsertHead() | Insert a TCB at the head of the list |
| OS_RdyListInsertTail() | Insert a TCB at the tail of the list |
| OS_RdyListMoveHeadToTail() | Move a TCB from the head to the tail of the list |
| OS_RdyListRemove() | Remove a TCB from the ready list |

Table 6-2 Ready List access functions

![](img/ef2060a572efd7e3a5e73acf821080ba_138_0.png)

Figure 6-4 Empty Ready List

Assuming all internal µC/OS-III's tasks are enabled, Figure 6-5 shows the state of the ready list after calling OSInit() (i.e., µC/OS-III's initialization). It is assumed that each µC/OS-III task had a unique priority. With µC/OS-III, this does not have to be the case.

- F6-4(1) There is only one entry in OSRdyList[OS_CFG_PRIO_MAX-1], the idle task.
- F6-4(2) The list points to OS_TCBs. Only relevant fields of the TCB are shown. The .PrevPtr and .NextPtr are used to form a doubly linked list of OS_TCBs associated to tasks at the same priority. For the idle task, these fields always point to NULL.
- F6-4(3) Priority 0 is reserved to the ISR handler task when OS_CFG_ISR_DEFERRED_EN is set to 1 in OS_CFG.H. In this case, this is the only task that can run at priority 0.

![](img/ef2060a572efd7e3a5e73acf821080ba_139_0.png)

- F6-5(1) The tick task and the other two optional tasks have their own priority level, as shown, µC/OS-III enables the user to have multiple tasks at the same priority and thus, the tasks could be set up as shown. Typically, one would set the priority of the tick task higher than the timer task and, the timer task higher in priority than the statistic task.
- F6-5(2) Both the tail and head pointers point to the same TCB when there is only one TCB at a given priority level.

## 6-3 ADDING TASKS TO THE READY LIST

Tasks are added to the ready list by a number of µC/OS-III services. The most obvious service is OSTaskCreate(), which always creates a task in the ready-to-run state and adds the task to the ready list. As shown in Figure 6-6, when creating a task, and specifying a priority level where tasks already exist (two in this example) in the ready list at that priority level, OSTaskCreate() will insert the new task at the end of the list of tasks at that priority level.

![](img/ef2060a572efd7e3a5e73acf821080ba_140_0.png)

- F6-6(1) Before calling OSTaskCreate() (in this example), two tasks were in the ready list at priority “prio”.
- F6-6(2) A new TCB is passed to OSTaskCreate() and, µC/OS-III initialized the contents of that TCB.
- F6-6(3) OSTaskCreate() calls OS_RdyListInsertTail(), which links the new TCB to the ready list by setting up four pointers and also incrementing the .Entries field of OSRdyList[prio]. Not shown in Figure 6-6 is that OSTaskCreate() also calls OS_PrioInsert() to set the bit in the bitmap table. Of course, this operation is not necessary as there are already entries in the list at this priority. However, OS_PrioInsert() is a very fast call and thus it should not affect performance.

The reason the new TCB is added to the end of the list is that the current head of the list could be the task creator and, at the same priority, there is no reason to make the new task the next task to run. In fact, a task being made ready will be inserted at the tail of the list if the current task is at the same priority. However, if a task is being made ready at a different priority than the current task, it will be inserted at the head of the list.

## 6-4 SUMMARY

µC/OS-III supports any number of different priority levels. However, 256 different priority levels should be sufficient for the most complex applications and most systems will not require more than 64 levels.

The ready list consist of two data structures: a bitmap table that keeps track of which priority level is ready, and a table containing a list of all the tasks ready at each priority level.

Processors having “count leading zeros” instructions can accelerate the table lookup process used in determining the highest priority task.

## Chapter 7
Scheduling

The scheduler, also called the dispatcher, is part of µC/OS-III responsible for determining which task runs next. µC/OS-III is a preemptive, priority-based kernel. Each task is assigned a priority based on its importance. The priority for each task depends on the application, and µC/OS-III supports multiple tasks at the same priority level.

The word preemptive means that when an event occurs, and that event makes a more important task ready to run, then µC/OS-III will immediately give control of the CPU to that task. Thus, when a task signals or sends a message to a higher-priority task, the current task is suspended and the higher-priority task is given control of the CPU. Similarly, if an Interrupt Service Routine (ISR) signals or sends a message to a higher priority task, when the message is completed, the interrupted task remains suspended, and the new higher priority task resumes.

### 7-1 PREEMPTIVE SCHEDULING

µC/OS-III handles event posting from interrupts using two different methods: Direct and Deferred Post. These will be discussed in greater detail in Chapter 9, “Interrupt Management” on page 165. From a scheduling point of view, the end result of the two methods is the same; the highest priority and ready task will receive the CPU as shown in Figures 6-1 and 6-2.

![](img/ef2060a572efd7e3a5e73acf821080ba_143_0.png)

- F7-1(1) A low priority task is executing, and an interrupt occurs.
- F7-1(2) If interrupts are enabled, the CPU vectors (i.e., jumps) to the ISR that is responsible for servicing the interrupting device.
- F7-1(3) The ISR services the device and signals or sends a message to a higher-priority task waiting to service this device. This task is thus ready to run.
- F7-1(4) When the ISR completes its work it makes a service call to µC/OS-III.
- F7-1(5)
- F7-1(6) Since there is a more important ready-to-run task, µC/OS-III decides to not return to the interrupted task but switches to the more important task. See Chapter 8, “Context Switching” on page 155 for details on how this works.

- F7-1(7) F7-1(8) The higher priority task services the interrupting device and, when finished, calls µC/OS-III asking it to wait for another interrupt from the device.
- F7-1(9) F7-1(10) µC/OS-III blocks the high-priority task until the next device interrupts. Since the device has not interrupted a second time, µC/OS-III switches back to the original task (the one that was interrupted).
- F7-1(11) The interrupted task resumes execution, exactly at the point where it was interrupted.

Figure 7-2 shows that µC/OS-III performs a few extra steps when it is configured for the Deferred Post method. Notice that the end results is the same; the high-priority task preempts the low-priority one.

![](img/ef2060a572efd7e3a5e73acf821080ba_144_0.png)

Figure 7-2 Preemptive scheduling – Deferred Post Method
