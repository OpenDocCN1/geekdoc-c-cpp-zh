| µC/OS-II (os_task.c) | µC/OS-III (os_task.c) | Note |
| :--- | :--- | :--- |
| void<br>OSTaskReqSet(<br>INT8U   prio,<br>INT8U   id,<br>INT32U  value,<br>INT8U   *perr); | void<br>OSTaskReqSet(<br>OS_TCB   *p_tcb,<br>OS_REG   id,<br>OS_REG   value,<br>OS_ERR   *p_err); | |
| INT8U<br>OSTaskResume(<br>INT8U   prio); | void<br>OSTaskResume(<br>OS_TCB   *p_tcb,<br>OS_ERR   *p_err); | |
| | OS_SEM_CTR<br>OSTaskSemPend(<br>OS_TICK   timeout,<br>OS_OPT    opt,<br>CPU_TS   *p_ts,<br>OS_ERR   *p_err); | (5) |
| | CPU_BOOLEAN<br>OSTaskSemPendAbort(<br>OS_TCB   *p_tcb,<br>OS_OPT   opt,<br>OS_ERR   *p_err); | (5) |
| | CPU_BOOLEAN<br>OSTaskSemPendAbort(<br>OS_TCB   *p_tcb,<br>OS_OPT   opt,<br>OS_ERR   *p_err); | (5) |
| | OS_SEM_CTR<br>OSTaskSemPost(<br>OS_TCB   *p_tcb,<br>OS_OPT   opt,<br>OS_ERR   *p_err); | (5) |
| | OS_SEM_CTR<br>OSTaskSemSet(<br>OS_TCB   *p_tcb,<br>OS_REG   cnt,<br>OS_ERR   *p_err); | (5) |
| INT8U<br>OSTaskSuspend(<br>INT8U   prio); | void<br>OSTaskSuspend(<br>OS_TCB   *p_tcb,<br>OS_ERR   *p_err); | |