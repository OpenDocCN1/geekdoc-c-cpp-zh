# 6-3 ADDING TASKS TO THE READY LIST

Tasks are added to the ready list by a number of µC/OS-III services. The most obvious service is OSTaskCreate(), which always creates a task in the ready-to-run state and adds the task to the ready list. As shown in Figure 6-6, when creating a task, and specifying a priority level where tasks already exist (two in this example) in the ready list at that priority level, OSTaskCreate() will insert the new task at the end of the list of tasks at that priority level.

![](bbox=[0.105, 0.325, 0.805, 0.755])

+   F6-6(1) Before calling OSTaskCreate() (in this example), two tasks were in the ready list at priority “prio”.

+   F6-6(2) A new TCB is passed to OSTaskCreate() and, µC/OS-III initialized the contents of that TCB.