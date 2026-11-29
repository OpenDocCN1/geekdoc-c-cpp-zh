**Chapter 15, Message Passing.** µC/OS-III allows a task or an ISR to send messages to a task. This chapter describes some of the services provided by the message queue management module.

**Chapter 16, Pending on multiple objects.** In this chapter, see how µC/OS-III allows an application to pend (or wait) on multiple kernel objects (semaphores or message queues) at the same time. This feature makes the waiting task ready to run as soon as any one of the objects is posted (i.e., OR condition), or a timeout occurs.

**Chapter 17, Memory Management.** Here is how µC/OS-III's fixed-size memory partition manager can be used to allocate and deallocate dynamic memory.

**Chapter 18, Porting µC/OS-III.** This chapter explains, in generic terms, how to port µC/OS-III to any CPU architecture.

**Chapter 19, Run-Time Statistics.** µC/OS-III provides a wealth of information about the run-time environment, such as number of context switches, CPU usage (as a percentage), stack usage on a per-task basis, µC/OS-III RAM usage, maximum interrupt disable time, maximum scheduler lock time, and more.

**Appendix A, µC/OS-III API Reference Manual.** This appendix provides a alphabetical reference for all user-available services provided by µC/OS-III.

**Appendix B, µC/OS-III Configuration Manual.** This appendix describes how to configure a µC/OS-III based application. OS_CFG.H configures the µC/OS-III features (semaphores, queues, event flags, etc.), while OS_CFG_APP.H configures the run-time characteristics (tick rate, tick wheel size, stack size for the idle task, etc.).

**Appendix C, Migrating from µC/OS-II to µC/OS-III.** µC/OS-III has its roots in µC/OS-II and, in fact, most of the µC/OS-II ports can be easily converted to µC/OS-III. However, most APIs have changed from µC/OS-II to µC/OS-III, and this appendix describes some of the differences.

**Appendix D, MISRA-C:2004 rules and µC/OS-III.** µC/OS-III follows most of the MISRA-C:2004, except for 7 of these rules.

**Appendix E, Bibliography.**

**Appendix F, Licensing µC/OS-III.**