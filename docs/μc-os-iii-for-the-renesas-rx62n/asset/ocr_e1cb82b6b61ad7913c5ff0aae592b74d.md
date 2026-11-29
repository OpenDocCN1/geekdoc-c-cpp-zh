Another convention change is the use of the acronym “cfg” which stands for configuration. Now, all #define configuration constants and variables have the “CFG” or “Cfg” acronym in them as shown in Table C-4. Table C-4 shows the configuration constants that have been moved from OS_CFG.H to OS_CFG_APP.H. This is done because µC/OS-III is configurable at the application level instead of just at compile time as with µC/OS-II.

| µC/OS-II (OS_CFG.H) | µC/OS-III (OS_CFG_APP.H) | Note |
| :--- | :--- | :--- |
| | OS_CFG_MSG_POOL_SIZE | |
| | OS_CFG_ISR_STK_SIZE | |
| | OS_CFG_TASK_STK_LIMIT_PCT_EMPTY | |
| OS_TASK_IDLE_STK_SIZE | OS_CFG_IDLE_TASK_STK_SIZE | |
| | OS_CFG_INT_Q_SIZE | |
| | OS_CFG_INT_Q_TASK_STK_SIZE | |
| | OS_CFG_STAT_TASK_PRIO | |
| | OS_CFG_STAT_TASK_RATE_HZ | |
| OS_TASK_STAT_SIZE | OS_CFG_STAT_TASK_STK_SIZE | |
| OS_TICKS_PER_SEC | OS_CFG_TICK_RATE_HZ | (1) |
| | OS_CFG_TICK_TASK_PRIO | |
| | OS_CFG_TICK_TASK_STK_SIZE | |
| | OS_CFG_TICK_WHEEL_SIZE | |
| | OS_CFG_TMR_TASK_PRIO | |
| OS_TMR_CFG_TICKS_PER_SEC | OS_CFG_TMR_TASK_RATE_HZ | |
| OS_TASK_TMR_STK_SIZE | OS_CFG_TMR_TASK_STK_SIZE | |
| OS_TMR_CFG_WHEEL_SIZE | OS_CFG_TMR_WHEEL_SIZE | |

Table C-4 µC/OS-II issues “CFG” in configuration

TC-4(1) The very useful OS_TICKS_PER_SEC in µC/OS-II was renamed to OS_CFG_TICK_RATE_HZ in µC/OS-III. The “HZ” indicates that this #define represents Hertz (i.e., ticks per second).

Table C-5 shows additional configuration constants added to OS_CFG.H while several µC/OS-II constants were either removed or renamed.