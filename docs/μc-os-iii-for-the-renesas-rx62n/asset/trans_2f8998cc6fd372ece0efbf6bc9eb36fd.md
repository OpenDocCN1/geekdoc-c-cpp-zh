

## 返回值

如果没有任务在事件标志组上等待，或发生错误，则返回 0。

> 如果有一个或多个任务在事件标志组上等待，现已就绪并被通知，则返回 0

## 注意/警告

谨慎使用此调用，因为其他任务可能期望事件标志组的存在。

## 示例

```c
OS_FLAG_GRP EngineStatusFlags;

void Task (void *p_arg)
{
    OS_ERR      err;
    OS_OBJ_QTY  qty;
    (void)&p_arg;
    while (DEF_ON) {
        :
        qty = OSFlagPend(&EngineStatusFlags,
                         OS_OPT_DEL_ALWAYS,
                         0,
                         &err);
        /* Check "err" */
        :
        :
    }
}
```

## A-15 OSFlagPend()

```c
OS_FLAGS OSFlagPend (OS_FLAG_GRP *p_grp,
                     OS_FLAGS     flags,
                     OS_TICK      timeout,
                     OS_OPT       opt,
                     CPU_TS      *p_ts,
                     OS_ERR      *p_err)
```

| 文件 | 调用来源 | 由代码启用 |
| :--- | :--- | :--- |
| OS_FLAG.C | 仅任务 | OS_CFG_FLAG_EN |

OSFlagPend() 允许任务等待事件标志组中一组条件（即，事件或位）被置位（或清除）。应用程序可以等待任意条件被置位或清除，或等待所有条件被置位或清除。如果调用任务所需的事件不可用，则调用任务将被阻塞（可选），直到所需条件满足、指定的超时过期、事件标志被删除，或 pend 被另一个任务中止。

### 参数

- **p_grp** 是指向事件标志组的指针。
- **flags** 是一个位模式，指示要检查哪个位（即，标志）。通过在 flags 中设置相应的位来指定所需的位。如果应用程序希望等待位 0 和 1 被置位，请指定 0x03。
- **timeout** 允许任务在指定的时钟滴答数内未从事件标志组接收到所需标志时恢复执行。超时值为 0 表示任务希望永久等待标志。超时值与时钟滴答不同步。超时计数将在下一个时钟滴答时开始递减，这可能会立即发生。
- **opt** 指定是要设置/清除所有位，还是要设置/清除任意位。请指定以下参数：
- **OS_OPT_PEND_FLAG_CLR_ALL** 检查 flags 中的所有位是否为清除（0）
- **OS_OPT_PEND_FLAG_CLR_ANY** 检查 flags 中的任意位是否为清除（0）
- **OS_OPT_PEND_FLAG_SET_ALL** 检查 flags 中的所有位是否为置位（1）
- **OS_OPT_PEND_FLAG_SET_ANY** 检查 flags 中的任意位是否为置位（1）

用户还可以通过将 OS_OPT_PEND_FLAG_CONSUME "添加" 到 opt 参数来指定是否消耗标志。例如，要等待组中任意标志，然后清除满足条件的标志，请将 opt 设置为：

```c
OS_OPT_PEND_FLAG_SET_ANY + OS_OPT_PEND_FLAG_CONSUME
```

最后，您可以指定用户是否希望在标志可用或不可用时阻塞。用户必须"添加"以下选项：

```c
OS_OPT_PEND_BLOCKING
OS_OPT_PEND_NON_BLOCKING
```

请注意，在指定 OS_OPT_PEND_NON_BLOCKING 时，应将 timeout 参数设置为 0，因为使用此选项时超时值无关紧要。

p_ts 是指向时间戳的指针，指示标志何时被发布、pend 何时被中止，或事件标志组何时被删除。如果传递 NULL 指针（即，(CPU_TS *)0），用户将不会获得时间戳。传递 NULL 指针是有效的，并表示用户不需要时间戳。

当任务想要知道事件标志组何时被发布，或任务在事件标志组发布后花了多长时间恢复时，时间戳很有用。在后一种情况下，用户必须调用 OS_TS_GET() 并计算时间戳当前值与 *p_ts 之间的差值，如下所示：

```c
delta = OS_TS_GET() - *p_ts;
```

p_err 是指向错误代码的指针，可以是：

- **OS_ERR_NONE**：无错误。
- **OS_ERR_OBJ_PTR_NULL**：如果 p_grp 是 NULL 指针。
- **OS_ERR_OBJ_TYPE**：p_grp 不指向事件标志组。
- **OS_ERR_OPT_INVALID**：用户指定了无效选项。

| 代码 | 描述 |
| :--- | :--- |
| OS_ERR_PEND_ABORT | 对标志的等待被调用 OSFlagPendAbort() 的另一个任务中止。 |
| OS_ERR_PEND_ISR | 尝试从 ISR 中调用 OSFlagPend，这是不允许的。 |
| OS_ERR_SCHED_LOCKED | 在调度器被锁定时调用此函数。 |
| OS_ERR_PEND_WOULD_BLOCK | 如果指定了非阻塞但标志不可用，并且如果用户指定了 OS_OPT_PEND_BLOCKING，则调用将阻塞。 |
| OS_ERR_TIMEOUT | 标志在指定的时间内不可用。 |

### 返回值

导致任务就绪的标志，如果没有标志就绪，或指示发生错误，则返回 0。

### 注意/警告

必须在使用事件标志组之前创建它。

### 示例

```c
#define ENGINE_OIL_PRES_OK 0x01
#define ENGINE_OIL_TEMP_OK 0x02
#define ENGINE_START 0x04

OS_FLAG_GRP EngineStatus;

void Task (void *p_arg)
{
    OS_ERR err;
    OS_FLAGS value;
    CPU_TS ts;

    (void)&p_arg;
    while (DEF_ON) {
        value = OSFlagPend(&EngineStatus,
                           ENGINE_OIL_PRES_OK + ENGINE_OIL_TEMP_OK,
                           OS_FLAG_WAIT_SET_ALL + OS_FLAG_CONSUME,
                           10,
                           OS_OPT_PEND_BLOCKING,
                           &err);
        /* Check "err" */
        :
        :
    }
}
```

## A-16 OSFlagPendAbort()

```c
OS_OBJ_QTY OSFlagPendAbort( OS_FLAG_GRP *p_grp,
                            OS_OPT opt,
                            OS_ERR *p_err)
```

| 文件 | 调用来源 | 由代码启用 |
| :--- | :--- | :--- |
| OS_FLAG.C | 仅任务 | OS_CFG_FLAG_EN 和 OS_CFG_FLAG_PEND_ABORT_EN |

OSFlagPendAbort() 中止并就绪当前正在等待事件标志组的任何任务。此函数应由另一个任务用于故障中止对事件标志组的等待，而不是通过 OSFlagPost() 正常发送事件标志组信号。

### 参数

**p_grp** 是指向必须中止 pend 的事件标志组的指针。

**opt** 确定要执行的中止类型。

- **OS_OPT_PEND_ABORT_1**：仅中止等待事件标志组的最高优先级任务的 pend。
- **OS_OPT_PEND_ABORT_ALL**：中止等待事件标志组的所有任务的 pend。
- **OS_OPT_POST_NO_SCHED**：指定即使中止了更高优先级任务的 pend，也不应调用调度器。调度将需要从另一个函数中进行。如果调用 OSFlagPendAbort() 的任务将执行其他 pend 中止，则在完成时会重新调度，并且当多个 pend 中止要同时生效时，请使用此选项。

**p_err** 是指向保存错误代码的变量的指针。OSFlagPendAbort() 将 *p_err 设置为以下值之一：

| 代码 | 描述 |
| :--- | :--- |
| OS_ERR_NONE | 至少有一个等待事件标志组的任务已就绪，并被告知等待已中止。检查返回值，了解事件标志组等待被中止的任务数量。 |
| OS_ERR_OBJ_PTR_NULL | 如果 p_grp 是 NULL 指针。 |
| OS_ERR_OBJ_TYPE | 如果 p_grp 不指向事件标志组。 |
| OS_ERR_OPT_INVALID | 如果指定了无效选项。 |
| OS_ERR_PEND_ABORT_ISR | 此函数不能从 ISR 中调用。 |
| OS_ERR_PEND_ABORT_NONE | 没有任务被中止，因为没有任务在等待。 |

### 返回值

OSFlagPendAbort() 返回由此函数使其准备好运行的任务数量。零表示没有任务在事件标志组上处于等待状态，因此此函数无效。

### 注意/警告

必须在使用事件标志组之前创建它们。

### 示例

```c
OS_FLAG_GRP EngineStatus;

void Task (void *p_arg)
{
    OS_ERR  err;
    OS_OBJ_QTY nbr_tasks;

    (void)&p_arg;
    while (DEF_ON) {
        ;
        nbr_tasks = OSFlagPendAbort(&EngineStatus,
                                    OS_OPT_PEND_ABORT_ALL,
                                    &err);
        /* Check "err" */
        ;
    }
}

