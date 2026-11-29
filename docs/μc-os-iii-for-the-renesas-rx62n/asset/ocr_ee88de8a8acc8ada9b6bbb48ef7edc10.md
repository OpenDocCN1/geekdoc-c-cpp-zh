| ROM Variable | Data Type | Value |
|---|---|---|
| OSDbg_RdyListSize | CPU_INT32U | sizeof(OSRdyList) |

This variable indicates the RAM footprint (in bytes) of the ready list.

| ROM Variable | Data Type | Value |
|---|---|---|
| OSDbg_StkWidth | CPU_INT08U | sizeof(CPU_STK) |

This variable indicates the word size of a stack entry (in bytes). If a stack entry is declared as CPU_INT08U, this value will be 1, if a stack entry is declared as CPU_INT16U, the value will be 2, etc.

| ROM Variable | Data Type | Value |
|---|---|---|
| OSDbg_StatTaskEn | CPU_INT08U | OS_CFG_STAT_TASK_EN |

When 1, this variable indicates that μC/OS-III's statistic task is enabled. This value is set in OS_CFG.H.

| ROM Variable | Data Type | Value |
|---|---|---|
| OSDbg_StatTaskStkChkEn | CPU_INT08U | OS_CFG_STAT_TASK_STK_CHK_EN |

When 1, this variable indicates that μC/OS-III will perform run-time stack checking by walking the stack of each task to determine the usage of each. This value is set in OS_CFG.H.

| ROM Variable | Data Type | Value |
|---|---|---|
| OSDbg_TaskChangePrioEn | CPU_INT08U | OS_CFG_TASK_CHANGE_PRIO_EN |

When 1, this variable indicates that the function OSTaskChangePrio() is available to the application. This value is set in OS_CFG.H.