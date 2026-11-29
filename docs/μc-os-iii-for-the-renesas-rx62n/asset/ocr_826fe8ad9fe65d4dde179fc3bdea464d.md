| µC/OS-II (OS_TMR.C) | µC/OS-III (OS_TMR.C) | Note |
| :--- | :--- | :--- |
| BOOLEAN<br>OSTmrDel(<br>OS_TMR<br>*ptmr,<br>INT8U<br>*perr); | CPU_BOOLEAN<br>OSTmrDel(<br>OS_TMR<br>*p_tmr,<br>OS_ERR<br>*p_err); | |
| INT8U<br>OSTmrNameGet(<br>OS_TMR<br>*ptmr,<br>INT8U<br>*pdest,<br>INT8U<br>*perr); | | |
| INT32U<br>OSTmrRemainGet(<br>OS_TMR<br>*ptmr,<br>INT8U<br>*perr); | OS_TICK<br>OSTmrRemainGet(<br>OS_TMR<br>*p_tmr,<br>OS_ERR<br>*p_err); | |
| INT8U<br>OSTmrStateGet(<br>OS_TMR<br>*ptmr,<br>INT8U<br>*perr); | OS_STATE<br>OSTmrStateGet(<br>OS_TMR<br>*p_tmr,<br>OS_ERR<br>*p_err); | |
| BOOLEAN<br>OSTmrStart(<br>OS_TMR<br>*ptmr,<br>INT8U<br>*perr); | CPU_BOOLEAN<br>OSTmrStart(<br>OS_TMR<br>*p_tmr,<br>OS_ERR<br>*p_err); | |
| BOOLEAN<br>OSTmrStop(<br>OS_TMR<br>*ptmr,<br>OPT,<br>INT8U<br>*callback_arg,<br>INT8U<br>*perr); | CPU_BOOLEAN<br>OSTmrStop(<br>OS_TMR<br>*p_tmr,<br>OS_OPT,<br>void<br>*p_callback_arg,<br>OS_ERR<br>*p_err); | |
| INT8U<br>OSTmrSignal(void); | | |