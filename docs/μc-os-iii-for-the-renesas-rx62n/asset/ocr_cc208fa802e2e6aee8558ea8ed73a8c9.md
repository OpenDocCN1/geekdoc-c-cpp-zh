| μC/OS-II (OS_MUTEX.C) | μC/OS-III (OS_MUTEX.C) | Note |
| :--- | :--- | :--- |
| INT8U OSMutexPost( OS_EVENT *pevent); | void OSMutexPost( OS_MUTEX *p_mutex, OS_OPT opt, OS_ERR *p_err); | |
| INT8U OSMutexQuery( OS_EVENT *pevent, OS_MUTEX_DATA *p_mutex_data); | | |

Table C-11 Mutual Exclusion Semaphore Management API

TC-11(1) In μC/OS-III, there is no "accept" API, since this feature is built into the OSMutexPend() by specifying the OS_OPT_PEND_NON_BLOCKING option.

TC-11(2) In μC/OS-II, OSmutexCreate() returns the address of an OS_EVENT, which is used as the "handle" to the message mailbox. In μC/OS-III, the application must allocate storage for an OS_MUTEX, which serves the same purpose as the OS_EVENT. The benefit in μC/OS-III is that it is not necessary to predetermine the number of mutual-exclusion semaphores at compile time.

TC-11(3) μC/OS-III returns additional information when a mutex is released. The releaser takes a snapshot of the current time stamp and stores it in the OS_MUTEX. The new owner of the mutex therefore knows when the mutex was released.

TC-11(4) μC/OS-III does not provide query services as they were rarely used.