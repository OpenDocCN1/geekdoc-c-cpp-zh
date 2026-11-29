+   **TC-2(6)** In µC/OS-III, OS_DBG.C should always be part of the build. In µC/OS-II, the equivalent file (OS_DBG_R.C) was optional.

+   **TC-2(7)** OS_INT.C contains the code for the Interrupt Queue handler, which is a new feature in µC/OS-III, allowing post calls from ISRs to be deferred to a task-level handler. This is done to reduce interrupt latency (see Chapter 9, "Interrupt Management" on page 165).

+   **TC-2(8)** Both kernels allow tasks to pend on multiple kernel objects. In µC/OS-II, this code is found in OS_CORE.C, while in µC/OS-III, the code is placed in a separate file.

+   **TC-2(9)** The code to determine the highest priority ready-to-run task is isolated in µC/OS-III and placed in OS_PRIO.C. This allows the port developer to replace this file by an assembly language equivalent file, especially if the CPU used supports certain bit manipulation instructions and a count leading zeros (CLZ) instruction.

+   **TC-2(10)** µC/OS-II provides message mailbox services. A message mailbox is identical to a message queue of size one. µC/OS-III does not have these services since they can be easily emulated by message queues.

+   **TC-2(11)** Management of messages for message queues is encapsulated in OS_MSG.C in µC/OS-III.

+   **TC-2(12)** The statistics task and its support functions have been extracted out of OS_CORE.C and placed in OS_STAT.C for µC/OS-III.

+   **TC-2(13)** All the µC/OS-III variables are instantiated in a file called OS_VAR.C.

+   **TC-2(14)** In µC/OS-III, the size of most data types is better adapted to the CPU architecture used. In µC/OS-II, the size of a number of these data types was assumed.

+   **TC-2(15)** In µC/OS-II, the main header file is called UCOS_II.H. In µC/OS-III, it is renamed to OS.H.