F4-17(6) The “CtxSwCtr” column indicates the number of times the task executed. In other words, the number of times it has been context switched to.

F4-17(7) The “Interrupt Disable Time” column indicates the maximum amount of time interrupts were disabled when running the corresponding task.

F4-17(8) The “Scheduler Lock Time” column indicates the maximum amount of time the scheduler was locked when running the corresponding task.

F4-17(9) The next three columns indicate the stack usage of each task. This information is collected by the statistics task 10 times per second. These numbers represent the number of stack entries. Specifically, on the RX architecture, each entry corresponds to 4 bytes.

F4-17(10) These next five columns provide statistics about each task’s internal message queue. If a task does not make use of its task message queue, all its entries are zero.

F4-17(11) The last three columns provide run-time statistics for each task’s internal semaphore.