

## OSFlagDel()

```
OS_FLAG_GRP *OSFlagDel(OS_FLAG_GRP *pgrp, INT8U opt, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务 | OS_FLAG_EN 和 OS_FLAG_DEL_EN |

OSFlagDel() 用于删除事件标志组。使用此函数很危险，因为多个任务可能依赖于事件标志组的存在。你应始终非常小心地使用此函数。一般来说，在删除事件标志组之前，必须先删除所有访问该事件标志组的任务。

### 参数

- **pgrp**: 指向事件标志组的指针。创建事件标志组时，此指针会返回给你的应用程序 [参见 OSFlagCreate()]。
- **opt**: 指定是仅在没有挂起任务时才删除事件标志组 (OS_DEL_NO_PEND)，还是无论任务是否挂起始终删除事件标志组 (OS_DEL_ALWAYS)。在此情况下，所有挂起的任务都会被就绪。
- **err**: 指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
  - OS_NO_ERR: 调用成功且事件标志组已被删除。
  - OS_ERR_DEL_ISR: 如果你尝试从 ISR 中删除事件标志组。
  - OS_FLAG_INVALID_PGRP: 如果在 pgrp 中传递 NULL 指针。
  - OS_ERR_EVENT_TYPE: 如果 pgrp 不指向事件标志组。
  - OS_ERR_INVALID_OPT: 如果你未在 opt 参数中指定上述两个选项之一。
  - OS_ERR_TASK_WAITING: 如果有一个或多个任务正在等待事件标志组，且你指定了 OS_DEL_NO_PEND。

### 返回值

如果事件标志组被删除，则返回 NULL 指针；如果事件标志组未被删除，则返回 pgrp。在后一种情况下，你需要检查错误代码以确定错误原因。

### 注意/警告

- 你应谨慎使用此调用，因为其他任务可能期望事件标志组存在。
- 此调用可能会长时间禁用中断。中断禁用时间与等待事件标志组的任务数量成正比。

### Example

```
OS_FLAG_GRP *EngineStatusFlags;

void Task (void *pdata)
{
    INT8U   err;
    OS_FLAG_GRP *pgrp;

    pdata = pdata;
    while (1) {
        .
        .
        .
        pgrp = OSFlagDel(EngineStatusFlags, OS_DEL_ALWAYS, &err);
        if (pgrp == (OS_FLAG_GRP *)0) {
            /* The event flag group was deleted */
        }
        .
        .
        .
    }
}
```

## OSFlagPend()

```
OS_FLAGS OSFlagPend(OS_FLAG_GRP *pgrp,
    OS_FLAGS flags,
    INT8U wait_type,
    INT16U timeout,
    INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 仅任务 | OS_FLAG_EN |

OSFlagPend() 用于让任务等待事件标志组中一组条件（即事件或位）被设置（或清除）。你的应用程序可以等待**任意**条件被设置或清除，或等待**所有**条件被设置或清除。如果调用任务所需的事件不可用，则调用任务将被阻塞，直到所需条件满足或指定的超时时间到期。

### 参数

- **pgrp**: 指向事件标志组的指针。创建事件标志组时，此指针会返回给你的应用程序 [参见 OSFlagCreate()]。
- **flags**: 是一个位模式，指示你希望检查哪些位（即标志）。你想要的位通过在 flags 中设置相应位来指定。
- **wait_type**: 指定你希望**所有**位被设置/清除，还是**任意**位被设置/清除。你可以指定以下参数：
  - OS_FLAG_WAIT_CLR_ALL: 检查 `flags` 中**所有**位是否为清除 (0)
  - OS_FLAG_WAIT_CLR_ANY: 检查 `flags` 中**任意**位是否为清除 (0)
  - OS_FLAG_WAIT_SET_ALL: 检查 `flags` 中**所有**位是否为设置 (1)
  - OS_FLAG_WAIT_SET_ANY: 检查 `flags` 中**任意**位是否为设置 (1)
  - 你还可以通过向 `wait_type` 添加 `OS_FLAG_CONSUME` 来指定是否消耗标志。例如，要等待组中**任意**标志，然后**清除**满足条件的标志，请将 `wait_type` 设置为 `OS_FLAG_WAIT_SET_ANY + OS_FLAG_CONSUME`
- **err**: 是指向错误代码的指针，可以是：
  - OS_NO_ERR: 无错误。
  - OS_ERR_PEND_ISR: 你尝试从 ISR 调用 OSFlagPend，这是不允许的。
  - OS_FLAG_INVALID_PGRP: 你传递了 NULL 指针而不是事件标志句柄。
  - OS_ERR_EVENT_TYPE: 你没有指向事件标志组。
  - OS_TIMEOUT: 标志在指定的时间内不可用。
  - OS_FLAG_ERR_WAIT_TYPE: 你没有指定正确的 `wait_type` 参数。

### 返回值

事件标志组中标志的值（在被消耗后，如果指定了 OS_FLAG_CONSUME），或 OSFlagPend() 返回前标志的状态。如果发生超时，OSFlagPend() 返回 0。

### 注意/警告

- 事件标志组必须在使用前创建。

### Example

```
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP *EngineStatus;

void Task (void *pdata)
{
    INT8U err;
    OS_FLAGS value;

    pdata = pdata;
    for (;;) {
        value = OSFlagPend(EngineStatus,
                           ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                           OS_FLAG_WAIT_SET_ALL + OS_FLAG_CONSUME,
                           10,
                           &err);
        switch (err) {
            case OS_NO_ERR:
            /* Desired flags are available */
            break;

            case OS_TIMEOUT:
            /* The desired flags were NOT available before 10 ticks occurred */
            break;
        }
    }
}
```

## OSFlagPost()

```
OS_FLAGS OSFlagPost(OS_FLAG_GRP *pgrp,
OS_FLAGS flags,
INT8U opt,
INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务或 ISR | OS_FLAG_EN |

通过调用 OSFlagPost() 来设置或清除事件标志位。要设置或清除的位在位掩码中指定。OSFlagPost() 会就绪每个其所需位由此调用满足的任务。你可以设置或清除已经设置或清除的位。

### 参数

- **pgrp**: 指向事件标志组的指针。创建事件标志组时，此指针会返回给你的应用程序 [参见 OSFlagCreate()]。
- **flags**: 指定你希望设置或清除哪些位。如果 opt 为 OS_FLAG_SET，则 flags 中每个设置的位都会设置事件标志组中的相应位。例如，要设置位 0、4 和 5，请将 flags 设置为 0x31（注意，位 0 是最低有效位）。如果 opt 为 OS_FLAG_CLR，则 flags 中每个设置的位都会清除事件标志组中的相应位。例如，要清除位 0、4 和 5，请将 flags 指定为 0x31（注意，位 0 是最低有效位）。
- **opt**: 指示标志是设置 (OS_FLAG_SET) 还是清除 (OS_FLAG_CLR)。
- **err**: 是指向错误代码的指针，可以是：
  - OS_NO_ERR: 调用成功。
  - OS_FLAG_INVALID_PGRP: 你传递了 NULL 指针。
  - OS_ERR_EVENT_TYPE: 你没有指向事件标志组。
  - OS_FLAG_INVALID_OPT: 你指定了无效选项。

### 返回值

事件标志的新值。

### 注意/警告

- 事件标志组必须在使用前创建。
- 此函数的执行时间取决于等待事件标志组的任务数量。但是，执行时间是确定性的。
- 中断禁用的时间量也取决于等待事件标志组的任务数量。

### Example

```
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP *EngineStatusFlags;

void TaskX (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSFlagPost(EngineStatusFlags, ENGINE_START, OS_FLAG_SET, &err);
        .
        .
    }
}
```

