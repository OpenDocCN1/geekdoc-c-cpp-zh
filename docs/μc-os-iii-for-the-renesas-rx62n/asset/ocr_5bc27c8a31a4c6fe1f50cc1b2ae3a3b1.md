| \muC/OS-II (os_sem.c) | \muC/OS-III (os_sem.c) | Note |
| :--- | :--- | :--- |
| void<br>OSsemSet(<br>OS_EVENT<br>INT16U<br>*pevent,<br>cnt,<br>INT8U<br>*err); | void<br>OSSemSet(<br>OS_SEM<br>OS_ERR<br>*p_sem,<br>cnt,<br>*p_err); | |

Table C-13 Semaphore Management API

TC-13(1) In \muC/OS-III, there is no “accept” API since this feature is built into the OSSemPend() by specifying the OS_OPT_PEND_NON_BLOCKING option.

TC-13(2) In \muC/OS-II, OSSemCreate() returns the address of an OS_EVENT, which is used as the “handle” to the semaphore. In \muC/OS-III, the application must allocate storage for an OS_SEM object, which serves the same purpose as the OS_EVENT. The benefit in \muC/OS-III is that it is not necessary to predetermine the number of semaphores at compile time.

TC-13(3) \muC/OS-III returns additional information when a semaphore is signaled. The ISR or task that signals the semaphore takes a snapshot of the current timestamp and stores this in the OS_SEM object signaled. The receiver of the signal therefore knows when the signal was sent.

TC-13(4) \muC/OS-III does not provide query services, as they were rarely used.