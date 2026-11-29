

| µC/OS-II (OS_CFG.H) | µC/OS-III (OS_CFG.H) | 备注 |
|---|---|---|
| OS_MBOX_DEL_EN | | |
| OS_MBOX_PEND_ABORT_EN | | |
| OS_MBOX_POST_EN | | |
| OS_MBOX_POST_OPT_EN | | |
| OS_MBOX_QUERY_EN | | (5) |
| OS_MEM_EN | OS_CFG_MEM_EN | |
| OS_MEM_NAME_EN | | (2) |
| OS_MEM_QUERY_EN | | (5) |
| OS_MUTEX_EN | OS_CFG_MUTEX_EN | |
| OS_MUTEX_ACCEPT_EN | | (6) |
| OS_MUTEX_DEL_EN | OS_CFG_MUTEX_DEL_EN | |
| | OS_CFG_MUTEX_PEND_ABORT_EN | |
| OS_MUTEX_QUERY_EN | | (5) |
| OS_Q_EN | OS_CFG_Q_EN | |
| OS_Q_ACCEPT_EN | | (6) |
| OS_Q_DEL_EN | OS_CFG_Q_DEL_EN | |
| OS_Q_FLUSH_EN | OS_CFG_Q_FLUSH_EN | |
| | OS_CFG_Q_PEND_ABORT_EN | |
| OS_Q_POST_EN | | (7) |
| OS_Q_POST_FRONT_EN | | (7) |
| OS_Q_POST_OPT_EN | | (7) |
| OS_Q_QUERY_EN | | (5) |
| OS_SCHED_LOCK_EN | | |
| OS_SEM_EN | OS_CFG_SEM_EN | |
| OS_SEM_ACCEPT_EN | | (6) |
| OS_SEM_DEL_EN | OS_CFG_SEM_DEL_EN | |
| OS_SEM_PEND_ABORT_EN | OS_CFG_SEM_PEND_ABORT_EN | |
| OS_SEM_QUERY_EN | | (5) |
| OS_SEM_SET_EN | OS_CFG_SEM_SET_EN | |
| OS_TASK_STAT_EN | OS_CFG_STAT_TASK_EN | |
| OS_TASK_STK_CHK_EN | OS_CFG_STAT_TASK_STK_CHK_EN | |
| OS_TASK_CHANGE_PRIO_EN | OS_CFG_TASK_CHANGE_PRIO_EN | |
| OS_TASK_CREATE_EN | | |
| OS_TASK_CREATE_EXT_EN | | |
| OS_TASK_DEL_EN | OS_CFG_TASK_DEL_EN | |
| OS_TASK_NAME_EN | | (2) |
| | OS_CFG_TASK_Q_EN | |
| | OS_CFG_TASK_Q_PEND_ABORT_EN | |
| OS_TASK_QUERY_EN | | (5) |
| OS_TASK_PROFILE_EN | OS_CFG_TASK_PROFILE_EN | |
| | OS_CFG_TASK_REG_TBL_SIZE | |
| | OS_CFG_TASK_SUSPEND_ABORT_EN | |
| OS_TASK_SUSPEND_EN | OS_CFG_TASK_SUSPEND_EN | |
| OS_TASK_SW_HOOK_EN | | |
| OS_TICK_STEP_EN | | (8) |
| OS_TIME_DLY_HMSM_EN | OS_CFG_TIME_DLY_HMSM_EN | |
| OS_TIME_DLY_RESUME_EN | OS_CFG_TIME_DLY_RESUME_EN | |
| OS_TIME_GET_SET_EN | | |
| OS_TIME_TICK_HOOK_EN | | |
| OS_TMR_EN | OS_CFG_TMR_EN | |
| OS_TMR_CFG_NAME_EN | | (2) |
| OS_TMR_DEL_EN | OS_CFG_TMR_DEL_EN | |

- **TC-5(1)** DEBUG 被 DBG 替换。

- **TC-5(2)** 在 µC/OS-II 中，所有内核对象在创建后都具有 ASCII 名称。在 µC/OS-III 中，ASCII 名称在创建对象时分配。

- **TC-5(3)** 在 µC/OS-II 中，必须在编译时声明内核对象的最大数量（任务数量、事件标志组数量、消息队列数量等）。在 µC/OS-III 中，所有内核对象在运行时分配，因此不再需要指定这些对象的最大数量。此功能节省了宝贵的 RAM，因为不再需要过度分配对象。

- **TC-5(4)** 在 µC/OS-II 中，事件标志宽度必须通过 `OS_FLAG_NBITS` 在编译时声明。在 µC/OS-III 中，这是通过在 `OS_TYPE.H` 中使用数据类型 `OS_FLAG` 定义宽度（即位数）来实现的。默认值通常为 32 位。

- **TC-5(5)** µC/OS-III 不向应用程序提供查询服务。

- **TC-5(6)** µC/OS-III 不像 µC/OS-II 那样直接提供“accept”函数调用。相反，OS???Pend() 函数提供一个模拟“accept”功能的选项。

- **TC-5(7)** 在 µC/OS-II 中，有多个“post”函数。现在提供的功能已整合到 µC/OS-III 的 OS???Post() 函数中。

- **TC-5(8)** µC/OS-View 功能 `OS_TICK_STEP_EN` 在 µC/OS-III 中不存在，因为 µC/OS-View 是已过时的产品。

## C-3 变量名称更改

µC/OS-II 中的一些变量名称已在 µC/OS-III 中更改，以使其与编码惯例更加一致。重要变量在表 C-6 中显示。

| µC/OS-II (µCOS_II.H) | µC/OS-III (OS.H) | 备注 |
|---|---|---|
| OSTaskCtr | OSTaskCtr | |
| OSCPUUsage | OSStatTaskCPUUsage | (1) |
| OSIdleCtr | OSIdleTaskCtr | |
| OSIdleCtrMax | OSIdleTaskCtrMax | |
| OSIntNesting | OSIntNestingCtr | (2) |
| OSPrioCur | OSPrioCur | |
| OSPrioHighRdy | OSPrioHighRdy | |
| OSRunning | OSRunning | |
| OSSchedNesting | OSSchedLockNestingCtr | (3) |
| | OSSchedLockTimeMax | |
| OSTaskCtr | OSTaskQty | |
| OSTCBCur | OSTCBCurPtr | (4) |
| OSTCBHighRdy | OSTCBHighRdyPtr | (4) |
| OSTime | OSTickCtr | (5) |
| OSTmrTime | OSTmrTickCtr | |

表 C-6 变量命名更改

- TC-6(1) 在 µC/OS-II 中，OSCPUUsage 以百分比格式包含总 CPU 利用率。如果 CPU 有 12% 的时间处于忙碌状态，OSCPUUsage 的值为 12。在 µC/OS-III 中，相同信息由 OSStatTaskCPUUsage 提供。

- TC-6(2) 在 µC/OS-II 中，OSIntNesting 跟踪中断嵌套的数量。µC/OS-III 使用 OSIntNestingCtr。添加了“Ctr”以指示该变量是一个计数器。

- TC-6(3) OSSchedNesting 表示 OSSchedLock() 被调用的次数。µC/OS-III 将此变量重命名为 OSSchedLockNestingCtr，以更好地表示变量的含义。

- TC-6(4) 在 µC/OS-II 中，OSTCBCur 和 OSTCBHighRdy 是指向当前任务的 OS_TCB 以及指向最高优先级且准备运行的任务的 OS_TCB 的指针。在 µC/OS-III 中，通过添加“Ptr”对这些变量重命名，以指示它们是指针。

- TC-6(5) 自上电以来或自上次通过 OSTimeSet() 更改该变量以来的滴答数内部计数器已被重命名，以更好地反映其功能。

## C-4 API 更改

从 µC/OS-II 到 µC/OS-III 最显著的变化发生在 API 中。为了将基于 µC/OS-II 的应用程序移植到 µC/OS-III，有必要更改服务的调用方式。

表 C-7 显示了 µC/OS-III 中处理临界区方式的变化。具体来说，µC/OS-II 定义用于禁用中断的宏，并且它们已移至 µC/CPU，因为它们是 CPU 特定函数。

| µC/OS-II (os_cpu.h) | µC/CPU (cpu.h) | 备注 |
|---|---|---|
| OS_ENTER_CRITICAL() | CPU_CRITICAL_ENTER() | |
| OS_EXIT_CRITICAL() | CPU_CRITICAL_EXIT() | |

表 C-7 变量命名更改

µC/OS-III API 中最大的变化之一是其一致性。事实上，根据所执行的功能，可以推测需要哪些参数以及参数顺序。例如，“*p_err”是指向错误返回变量的指针。当存在时，“*p_err”始终是函数的最后一个参数。在 µC/OS-II 中，错误返回值有时作为“*p_err”返回，有时作为函数的返回值。

### C-4-1 事件标志

表 C-8 显示事件标志管理的 API。

| µC/OS-II (os_flag.c) | µC/OS-III (os_flag.c) | 备注 |
|---|---|---|
| OS_FLAGS OSFlagAccept( OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT8U wait_type, INT8U *perr ); | | (1) |
| OS_FLAG_GRP * OSFlagCreate( OS_FLAGS flags, INT8U *perr ); | void OSFlagCreate( OS_FLAG_GRP *p_grp, CPU_CHAR *p_name, OS_FLAGS flags, OS_ERR *p_err ); | (2) |
| OS_FLAG_GRP * OSFlagDel( OS_FLAG_GRP *pgrp, INT8U opt, INT8U *perr ); | OS_OBJ_QTY OSFlagDel( OS_FLAG_GRP *p_grp, OS_OPT opt, OS_ERR *p_err ); | |
| INT8U OSFlagNameGet( OS_FLAG_GRP *pgrp, INT8U *pname, INT8U *perr ); | | |
| void OSFlagNameSet( OS_FLAG_GRP *pgrp, INT8U *pname, INT8U *perr ); | | (3) |
| OS_FLAGS OSFlagPend( OS_FLAG_GRP *pgrp, OS_FLAGS flags, INT16U wait_type, INT32U timeout, INT8U *perr ); | OS_FLAGS OSFlagPend( OS_FLAG_GRP *p_grp, OS_FLAGS flags, OS_OPT opt, OS_TICK *p_tso, OS_ERR *p_err ); | |
| OS_FLAGS OSFlagPendGetFlagsRdy( void); | OS_FLAGS OSFlagPendGetFlagsRdy( OS_ERR *p_err); | |
| OS_FLAGS OSFlagPost( OS_FLAG_GRP *pGrp, OS_FLAGS flags, INT8U opt, INT8U *perr); | OS_FLAGS OSFlagPost( OS_FLAG_GRP *pGrp, OS_FLAGS flags, OS_OPT opt, OS_ERR *p_err); | |
| OS_FLAGS OSFlagQuery( OS_FLAG_GRP *pGrp, INT8U *perr); | | (4) |

- **TC-8(1)** 在 µC/OS-III 中，没有“accept”API。此功能实际上通过指定 OS_OPT_PEND_NON_BLOCKING 选项内置于 OSFlagPend() 中。

- **TC-8(2)** 在 µC/OS-II 中，OSFlagCreate() 返回 OS_FLAG_GRP 的地址，该地址用作事件标志组的“句柄”。在 µC/OS-III 中，应用程序必须为 OS_FLAG_GRP 分配存储空间，其作用与 OS_EVENT 相同。µC/OS-III 的好处是不需要在编译时预先确定事件标志的数量。

- **TC-8(3)** 在 µC/OS-II 中，用户可以在创建事件标志组后为其分配名称。此功能在 µC/OS-III 中已内置于 OSFlagCreate() 中。

- **TC-8(4)** µC/OS-III 不提供查询服务，因为它们通常很少使用。

