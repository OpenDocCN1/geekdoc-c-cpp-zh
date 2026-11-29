# C-1 DIFFERENCES IN SOURCE FILE NAMES AND CONTENTS

Table C-2 shows the source files used in both kernels. Note that a few of the files have the same or similar name. Even though µC/OS-III has more source files, the final compiled footprint is actually smaller for a full configuration.

| µC/OS-II | µC/OS-III | Note |
| :--- | :--- | :--- |
| | OS_APP_HOOKS.C | (1) |
| | OS_CFG_APP.C | (2) |
| | OS_CFG_APP.H | (3) |
| OS_CFG_R.H | OS_CFG.H | (4) |
| OS_CORE.C | OS_CORE.C | |
| OS_CPU.H | OS_CPU.H | (5) |
| OS_CPU_A.ASM | OS_CPU_A.ASM | (5) |
| OS_CPU_C.C | OS_CPU_C.C | (5) |
| OS_DBG_R.C | OS_DBG.C | (6) |
| OS_FLAG.C | OS_FLAG.C | |
| | OS_INT.C | (7) |
| | OS_PEND_MULTI.C | (8) |
| | OS_PRIO.C | (9) |
| OS_MBOX.C | | (10) |
| OS_MEM.C | OS_MEM.C | |
| | OS_MSG.C | (11) |
| OS_MUTEX.C | OS_MUTEX.C | |
| OS_Q.C | OS_Q.C | |
| OS_SEM.C | OS_SEM.C | |
| | OS_STAT.C | (12) |
| OS_TASK.C | OS_TASK.C | |
| OS_TIME.C | OS_TIME.C | |
| OS_TMR.C | OS_TMR.C | |
| | OS_VAR.C | (13) |
| | OS_TYPE.H | (14) |
| UCOS_II.H | OS.H | (15) |