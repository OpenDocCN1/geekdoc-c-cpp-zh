# Figure 1.1 Book layout and flow.

![](bbox=[0.09, 0.13, 0.9, 0.6])

**Chapter 4, Task Management** This chapter describes μC/OS-II services that create a task, delete a task, check the size of a task's stack, change a task's priority, suspend and resume a task, and get information about a task.

**Chapter 5, Time Management** This chapter describes how μC/OS-II can suspend a task's execution until some user-specified time expires, how such a task can be resumed, and how to get and set the current value of a 32-bit tick counter.

**Chapter 6, Event Control Blocks** This chapter describes a data structure that is used by most of the kernel objects to do synchronization and communication. This data structure allows tasks and Interrupt Service Routines (ISR) to communicate with one another and share resources. This chapter is a prerequisite to Chapters 7 through 11.

**Chapter 7, Semaphore Management** A semaphore is a kernel object that your tasks needs to acquire in order to gain exclusive access to shared resources. This chapter describes how semaphores are implemented in μC/OS-II.