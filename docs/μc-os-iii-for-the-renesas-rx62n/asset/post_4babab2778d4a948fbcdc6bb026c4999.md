
```
MatchValue        = 10 + 1
Index into OSCfg_TickWheel[] = (10 + 1) % 12
```

or,

```
MatchValue        = 11
Index into OSCfg_TickWheel[] = 11
```

Because of the “circular” nature of the table (a modulo operation using the size of the table), the table is referred to as a tick wheel and each entry is a spoke in the wheel.

The OS_TCB of the task being delayed is entered at index 11 in OSCfg_TickWheel[] (i.e., spoke 11 using the wheel analogy). The OS_TCB of the task is inserted in the first entry of the list (i.e., pointed to by OSCfg_TickWheel[11].FirstPtr), and the number of entries at spoke 11 is incremented (i.e., OSCfg_TickWheel[11].NbrEntries will be 1). Notice that the OS_TCB also links back to &OSCfg_TickWheel[11] and the “MatchValue” are placed in the OS_TCB field .TickCtrMatch. Since this is the first task inserted in the tick list at spoke 11, the .TickNextPtr and .TickPrevPtr both point to NULL.

![](img/ef2060a572efd7e3a5e73acf821080ba_122_0.png)

Figure 5-10 Inserting a task in the tick list

OSTimeDly() takes care of a few other details. Specifically, the task is removed from µC/OS-III's ready list (described in Chapter 6, “The Ready List” on page 131) since the task is no longer eligible to run (because it is waiting for time to expire). Also, the scheduler is called because µC/OS-III will need to run the next most important ready-to-run task.

If the next task to run also happens to call OSTimeDly() “before” the next tick arrives and calls OSTimeDly() as follows:

```
:
OSTimeDly(10, OS_OPT_TIME_DLY, &err);
:
```

µC/OS-III will calculate the match value and spoke as follows:

- MatchValue = 10 + 13
- OSCfg_TickWheel[] spoke number = (10 + 13) % 12

or,

- MatchValue = 23
- OSCfg_TickWheel[] spoke number = 11

The “second task” will be inserted at the same table entry as shown in Figure 5-11. Tasks sharing the same spoke are sorted in ascending order such that the task with the least amount of time remaining is placed at the head of the list.

![](img/ef2060a572efd7e3a5e73acf821080ba_124_0.png)

Figure 5-11 Inserting a second task in the tick list

When the tick task executes (see OS_TickTask() and also OS_TickListUpdate() in OS_TICK.C), it starts incrementing OSTickCtr and determines which table entry (i.e., which spoke) needs to be processed. Then, if there are tasks in the list at this entry (i.e., .FirstPtr is not NULL), each OS_TCB is examined to determine whether the .TickCtrMatch value "matches" OSTickCtr and, if so, we remove the OS_TCB from the list. If the task is only waiting for time to expire, it will be placed in the ready list (described later). If the task is pending on an object, not only will the task be removed from the tick list, but it will also be removed from the list of tasks waiting on that object. The search through the list terminates as soon as OSTickCtr does not match the task's .TickCtrMatch value; since there is no point in looking any further in the list.

Note that OS_TickTask() does most of its work in a critical section when the tick list is updated. However, because the list is sorted, the critical section has a chance to be fairly short.

### 5-6-3 THE STATISTIC TASK (OS_STATTASK())

μC/OS-III contains an internal task that provides such run-time statistics as overall CPU utilization (0 to 100%), per-task CPU utilization (0-100%), and per-task stack usage.

The statistic task is optional in a μC/OS-III application and its presence is controlled by a compile-time configuration constant OS_CFG_STAT_TASK_EN defined in OS_CFG.H. Specifically, the code is included in the build when OS_CFG_STAT_TASK_EN is set to 1.

Also, the priority of this task and the location and size of the statistic task's stack is configurable via OS_CFG_APP.H (OS_CFG_STAT_TASK_PRIO).

If the application uses the statistic task, it should call OSStatTaskCPUUsageInit() from the first, and only the application task created in the main() function as shown in Listing 5-5. The startup code should create only one task before calling OSSStart(). The single task created is, of course, allowed to create other tasks, but only after calling OSStatTaskCPUUsageInit().

```
void main (void)                                (1)
{
    OS_ERR  err;
    ;
    OSInit(&err);                               (2)
    if (err != OS_ERR_NONE) {
        /* Something wasn't configured properly, µC/OS-III not properly initialized */
    }
    /* (3) Create ONE task (we'll call it AppTaskStart() for sake of discussion) */
    OSTaskStart(&err);                          (4)
}

void AppTaskStart (void *p_arg)
{
    OS_ERR  err;
    ;
    /* (5) Initialize the tick interrupt         */
    #if OS_CFG_STAT_TASK_EN > 0
        OSStatTaskCPUUsageInit(&err);           (6)
    #endif
    /* (7) Create other tasks                    */
    while (DEF_ON) {
                                                 */
        /* AppTaskStart() body                   */
    }
}
```

Listing 5-5 Proper startup for computing CPU utilization

L5-5(1) The C compiler should start up the CPU and bring it to main() as is typical in most C applications.

L5-5(2) main() calls OSInit() to initialize µC/OS-III. It is assumed that the statistics task is enabled by setting OS_CFG_STAT_TASK_EN to 1 in OS_CFG_APP.H. Always examine µC/OS-III's returned error code to make sure the call was done properly. Refer to OS_ERR for a list of possible errors, OS_ERR_???.

L5-5(3) As the comment indicates, creates a single task called AppTaskStart() in the example (its name is left to the creator's discretion). When creating this task, give it a fairly high priority (do not use priority 0 since it's reserved for µC/OS-III).

Normally, µC/OS-III allows the user to create as many tasks as are necessary prior to calling OSSStart(). However, when the statistic task is used to compute overall CPU utilization, it is necessary to create only one task.

- L5-5(4) Call OSSStart() to let µC/OS-III start the highest-priority task which, should be AppTaskStart(). At this point, there should be either four or five tasks created (the timer task is optional): µC/OS-III creates up to four tasks (OS_IdleTask(), OS_TickTask(), OS_StatTask() and OS_TaskTmr()), and now AppTaskStart().

- L5-5(5) The start task should then configure and enable tick interrupts. This most likely requires that the user initialize the hardware timer used for the clock tick and have it interrupt at the rate specified by OS_CFG_STAT_TASK_RATE (see OS_CFG_APP.H). Additionally, Micrium provides sample projects that include a basic board-support package (BSP). The BSP initializes many aspects of the CPU as well as the periodic time source required by µC/OS-III. If available, the user may utilize BSP services by calling BSP_Init() from the startup task. After this point, no further time source initialization is required from the user.

- L5-5(6) Call OSStatTaskCPUUsageInit(). This function determines the maximum value that OSStatTaskCtr (see OS_IdleTask()) can count up to for 1/OS_CFG_STAT_TASK_RATE second when there are no other tasks running in the system (apart for the other µC/OS-III tasks). For example, if the system does not contain an application task and OSStatTaskCtr counts from 0 to 10,000,000 for 1/OS_CFG_STAT_TASK_RATE second, when adding tasks, and the test is redoing every 1/OS_CFG_STAT_TASK_RATE second, the OSStatTaskCtr will not reach 10,000,000 and actual CPU utilization is determined as follows:

```
CPU_Utilization% = (100 - 100x OSStatTaskCtr / OSStatTaskCtr_Max)
```

For example, if when redoing the test, OSStatTaskCtr reaches 7,500,000 the CPU is busy 25% of its time running application tasks:

```
25% = (100 - 100x7,500,000 / 10,000,000)
```

- L5-5(7) AppTaskStart() can then create other application tasks as needed.

As previously described, µC/OS-III stores run-time statistics for a task in each task's OS_TCB.

OS_StatTask() also computes stack usage of all created tasks by calling OS_TaskStkChk() and stores the return values of this function (free and used stack space) in the .StkFree and .StkUsed field of the task's OS_TCB, respectively.

### 5-6-4 THE TIMER TASK (OS_TMRTASK())

µC/OS-III provides timer services to the application programmer. Code to handle timers is found in OS_TMR.C.

The timer task is optional in a µC/OS-III application and its presence is controlled by the compile-time configuration constant OS_CFG_TMR_EN defined in OS_CFG.H. Specifically, the code is included in the build when OS_CFG_TMR_EN is set to 1.

Timers are countdown counters that perform an action when the counter reaches zero. The action is provided by the user through a callback function. A callback function is a function that the user declares and that will be called when the timer expires. The callback can thus be used to turn on or off a light, a motor, or perform whatever action needed. It is important to note that the callback function is called from the context of the timer task. The application programmer may create an unlimited number of timers (limited only by the amount of available RAM). Timer management is fully described in Chapter 12, “Timer Management” on page 201 and the timer services available to the application programmer are described in Appendix A, “µC/OS-III API Reference” on page 383.

OS_TmrTask() is a task created by µC/OS-III (this assumes setting OS_CFG_TMR_EN to 1 in OS_CFG.H) and its priority is configurable by the user through µC/OS-III’s configuration file OS_CFG_APP.H (see OS_CFG_TMR_TASK_PRIO). OS_TmrTask() is typically set to a medium priority.
