# C-4-10 MISCELLANEOUS

Table C-17 shows the difference in API for miscellaneous services.

| \muC/OS-II [OS_CORE.C] | \muC/OS-III [OS_CORE.C] | Note |
| :--- | :--- | :--- |
| INT8U OS_EventNameGet( OS_EVENT *pevent, INT8U *pname, INT8U *perr); | | |
| void OS_EventNameSet( OS_EVENT *pevent, INT8U *pname, INT8U *perr); | | (1) |
| INT16U OS_EventPendMulti( OS_EVENT **pevent_pend, OS_FLAG_GRP **p_pend_rdy, void **pmsg_rdy, INT8U *p_err, INT16U timeout); | OS_OBJ_QTY OS_PendMulti( OS_PEND_DATA *p_pend_data_tbl, OS_OBJ_QTY nbr_pend_tbl, OS_TICK timeout, OS_OPT opt, OS_ERR *p_err); | (2) |
| void OSInit(void); | void OSInit( OS_ERR *p_err); | (3) |
| void OSIntEnter(void); | void OSIntEnter(void); | |
| void OSIntExit(void); | void OSIntExit(void); | |
| | void OSSched(void); | |
| void OSSchedLock(void); | void OSSchedLock( OS_ERR *p_err); | (4) |
| | void OSSchedRoundRobinCfg( CPU_BOOLEAN en, OS_TICK dflt_time_quanta, OS_ERR *p_err); | (5) |
| | void OSSchedRoundRobinYield( OS_ERR *p_err); | (6) |