Figure 7-3 shows a timing diagram with tasks running at the same priority. There are three tasks that are ready to run at priority "X". For sake of illustration, the time quanta occurs every 4th clock tick. This is shown as a darker tick mark.

![](bbox=[0.107, 0.255, 0.892, 0.575])

Figure 7-3 Round Robin Scheduling

+   - **F7-3(1)** Task #3 is executing. During that time, tick interrupts occur but the time quanta have not expired yet for Task #3.
+   - **F7-3(2)** On the 4th tick interrupt, the time quanta for Task #3 expire.
+   - **F7-3(3)** µC/OS-III resumes Task #1 since it was the next task in the list of tasks at priority "X" that was ready to run.
+   - **F7-3(4)** Task #1 executes until its time quanta expires (i.e., after four ticks).