# Figure 2.7 Priority inversion problem.

![](bbox=[0.094, 0.135, 0.891, 0.56])

+   F2.7(1) Task 1 and Task 2 are both waiting for an event to occurs and Task 3 is executing.
+   F2.7(2) At some point, Task 3 acquires a semaphore (see Section 2.18.04, “Semaphores”), which the task needs before it can access a shared resource.
+   F2.7(3) Task 3 performs some operations on the acquired resource.
+   F2.7(4) The event for which Task 1 was waiting occurs, and thus the kernel suspends Task 3 and starts executing Task 1 because Task 1 has a higher priority.
+   F2.7(5)
+   F2.7(6) Task 1 executes for a while until it also wants to access the resource (i.e., it attempts to get the semaphore that Task 3 owns). Because Task 3 owns the resource, Task 1 is placed in a list of tasks waiting for the kernel to free the semaphore.
+   F2.7(7)
+   F2.7(8) Task 3 resumes and continues execution until it is preempted by Task 2 because the event for which Task 2 was waiting occurred.
+   F2.7(9)
+   F2.7(10) Task 2 handles the event for which it was waiting, and, when it’s done, the kernel relinquishes the CPU back to Task 3.