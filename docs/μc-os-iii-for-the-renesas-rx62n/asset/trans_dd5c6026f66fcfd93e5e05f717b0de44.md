

## 19-4 OS_DBG.C - 静态

OS_DBG.C 在 µC/OS-III 中提供，因为某些调试器无法读取 #define 常量的值。具体来说，OS_DBG.C 包含初始化为 #define 常量的 ROM 变量，以便用户可以使用任何调试器读取它们。

以下是 OS_DBG.C 中提供的 ROM 变量列表及其描述。这些变量大约占用 100 字节的代码空间。

应用程序代码可以检查这些变量，且无需在临界区中访问它们，因为它们位于代码空间中，因此不可更改。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_DbgEn | CPU_INT08U | OS_CFG_DBG_EN |

当为 1 时，此变量表示 OS_DBG.C 中的 ROM 变量将被编译。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_ArgChkEn | CPU_INT08U | OS_CFG_ARGS_CHK_EN |

当为 1 时，此变量表示已启用运行时参数检查。这意味着 µC/OS-III 将检查传递给函数的参数值的有效性。该功能在 OS_CFG.H 中启用。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_AppHooksEn | CPU_INT08U | OS_CFG_DBG_EN |

当为 1 时，该变量指示应用程序挂钩是否可供应用程序程序员使用，并且下面列出的指针已声明。此值在 OS_CFG.H 中设置。

```
OS_AppTaskCreateHookPtr;
OS_AppTaskDelHookPtr;
OS_AppTaskReturnHookPtr;
OS_AppIdleTaskHookPtr;
OS_AppStatTaskHookPtr;
OS_AppTaskSwHookPtr;
OS_AppTimeTickHookPtr;
```

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_EndiannessTest | CPU_INT32U | 0x12345678 |

此变量允许内核感知调试器或 µC/Probe 确定 CPU 的字节序。这可以通过查看保存该变量的内存中最低地址来轻松完成。如果值为 0x78，则 CPU 是小端机器。如果为 0x12，则是大端机器。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_CalledFromISRChkEn | CPU_INT08U | OS_CFG_CALLED_FROM_ISR_CHK_EN |

当为 1 时，此变量表示 µC/OS-III 将执行运行时检查，以查看不应从 ISR 调用的函数是否从 ISR 中被调用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagEn | CPU_INT08U | OS_CFG_FLAG_EN |

当为 1 时，此变量表示 µC/OS-III 的事件标志服务可供应用程序程序员使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagDelEn | CPU_INT08U | OS_CFG_FLAG_DEL_EN |

当为 1 时，此变量表示 OSFlagDel() 函数可供应用程序程序员使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagModeClrEn | CPU_INT08U | OS_CFG_FLAG_MODE_CLR_EN |

当为 1 时，此变量表示在发布和挂起事件标志时，可以使用清除的标志代替设置的标志。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagPendAbortEn | CPU_INT08U | OS_CFG_FLAG_PEND_ABORT_EN |

当为 1 时，此变量表示 OSFlagPendAbort() 函数可供应用程序程序员使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagGrpSize | CPU_INT16U | sizeof(OS_FLAG_GRP) |

此变量表示事件标志组的内存占用（以字节为单位，在 RAM 中）。该数据类型在 OS.H 中声明。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_FlagWidth | CPU_INT16U | sizeof(OS_FLAGS) |

此变量表示事件标志的字宽（以字节为单位）。如果事件标志声明为 CPU_INT08U，则此变量为 1；如果声明为 CPU_INT16U，则此变量为 2，以此类推。该数据类型在 OS_TYPE.H 中声明。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_IntQSize | CPU_INT16U | sizeof(OS_INT_Q) |

此变量表示 OS_INT_Q 数据类型的大小，该类型用于排队延迟发布。如果 OS_CFG.H 中的 OS_CFG_ISR_POST_DEFERRED_EN 为 0，则此变量的值为零。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_ISRPostDeferredEn | CPU_INT08U | OS_CFG_ISR_POST_DEFERRED_EN |

当为 1 时，此变量表示 ISR 将把发布操作推迟到任务级代码。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MemEn | CPU_INT08U | OS_CFG_MEM_EN |

当为 1 时，此变量表示 µC/OS-III 的内存管理服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MemSize | CPU_INT16U | sizeof(OS_MEM) |

此变量表示内存分区控制块的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgEn | CPU_INT08U | OS_CFG_MSG_EN |

当为 1 时，此变量表示应用程序已启用消息队列、任务消息队列或两者皆启用。此值在 OS_CFG.H 中通过 OS_CFG_Q_EN 和 OS_CFG_TASK_Q_EN 的值进行 OR 运算设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgSize | CPU_INT16U | sizeof(OS_MSG) |

此变量表示 OS_MSG 数据结构的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgPoolSize | CPU_INT16U | sizeof(OS_MSG_POOL) |

此变量表示 OS_MSG_POOL 数据结构的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MsgQSize | CPU_INT16U | sizeof(OS_MSG_Q) |

此变量表示 OS_MSG_Q 数据类型的 RAM 占用（以字节数为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexEn | CPU_INT08U | OS_CFG_MUTEX_EN |

当为 1 时，此变量表示 µC/OS-III 的互斥信号量管理服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexDelEn | CPU_INT08U | OS_CFG_MUTEX_DEL_EN |

当为 1 时，此变量表示 OSMutexDel() 函数可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexPendAbortEn | CPU_INT08U | OS_CFG_MUTEX_PEND_ABORT_EN |

当为 1 时，该变量表示 OSMutexPendAbort() 函数可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_MutexSize | CPU_INT16U | sizeof(OS_MUTEX) |

此变量表示 OS_MUTEX 数据类型的 RAM 占用（以字节数为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_ObjTypeChkEn | CPU_INT08U | OS_CFG_OBJ_TYPE_CHK_EN |

当为 1 时，此变量表示 µC/OS-III 将在运行时检查有效的对象类型。µC/OS-III 将确保在调用 OSSem???() 函数时应用程序访问的是信号量，在调用 OSQ???() 函数时访问的是消息队列，等等。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendMultiEn | CPU_INT08U | OS_CFG_PEND_MULTI_EN |

当为 1 时，此变量表示 µC/OS-III 的对多个对象（信号量或消息队列）进行挂起的服务可供应用程序使用。此值在 OS_CFG.H 中设置。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendDataSize | CPU_INT16U | sizeof(OS_PEND_DATA) |

此变量表示 OS_PEND_DATA 数据类型的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendListSize | CPU_INT16U | sizeof(OS_PEND_LIST) |

此变量表示 OS_PEND_LIST 数据类型的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PendObjSize | CPU_INT16U | sizeof(OS_PEND_OBJ) |

此变量表示 OS_PEND_OBJ 数据类型的 RAM 占用（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PrioMax | CPU_INT16U | OS_CFG_PRIO_MAX |

此变量表示应用程序将支持的最大优先级数量。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_PtrSize | CPU_INT16U | sizeof(void *) |

此变量表示指针的大小（以字节为单位）。

| ROM 变量 | 数据类型 | 值 |
| --- | --- | --- |
| OSDbg_QEn | CPU_INT08U | OS_CFG_Q_EN |

当为 1 时，此变量表示 µC/OS-III 的消息队列服务可供应用程序使用。此值在 OS_CFG.H 中设置。

