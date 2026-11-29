# 19-2 PER-TASK STATISTICS – RUN-TIME

µC/OS-III maintains statistics for each task at run-time. This information is saved in the task’s OS_TCB.

# .CPUUsage

This variable keeps track of CPU usage of the task as a percentage of the total CPU usage. For example if the task’s .CPUUsage is 20%, and the total CPU usages from OSTaskStatCPUUsage is 10%, this variable represents 2% of total CPU usage.

The variable is only declared when OS_CFG_TASK_PROFILE_EN is set to 1 in OS_CFG.H.

# .CtxSwCtr

This variable keeps track of the number of times a task is context switched to. This variable should increment. If it does not increment, the task is not running. At a minimum, the counter should at least have a value of one since a task is always created ready to run.

This variable is only declared when OS_CFG_TASK_PROFILE_EN is set to 1 in OS_CFG.H.

# .IntDisTimeMax

This variable keeps track of the maximum interrupt disable time of a task (in CPU_TS units). This variable shows how each task affects interrupt latency.

The variable is only declared when OS_CFG_TASK_PROFILE_EN is set to 1 in OS_CFG.H and defines CPU_CFG_INT_DIS_MEAS_EN in CPU_CFG.H.

# .MsgQ.NbrEntries

This variable indicates the number of entries currently waiting in the message queue of a task. This variable is only declared when OS_CFG_TASK_Q_EN is set to 1 in OS_CFG.H.

# .MsgQ.NbrEntriesMax

This variable indicates the maximum number of entries placed in the message queue of a task. This variable is only declared when OS_CFG_TASK_Q_EN is set to 1 in OS_CFG.H.

# .MsgQ.NbrEntriesSize

This variable indicates the maximum number of entries that a task message queue is able to accept before it is full.

This variable is only declared when OS_CFG_TASK_Q_EN is set to 1 in OS_CFG.H.