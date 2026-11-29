

**opt** 决定执行的 POST 类型。最后两个选项可以添加到 `OS_OPT_POST_FIFO` 或 `OS_OPT_POST_LIFO` 中，以创建不同的组合：

**OS_OPT_POST_FIFO** 将消息 POST 到队列末尾（FIFO），或向单个等待任务发送消息。

**OS_OPT_POST_LIFO** 将消息 POST 到队列前端（LIFO），或向单个等待任务发送消息。

**OS_OPT_POST_ALL** 将消息 POST 到正在等待队列的所有任务。此选项可以添加到 `OS_OPT_POST_FIFO` 或 `OS_OPT_POST_LIFO`。

**OS_OPT_POST_NO_SCHED** POST 后不调用调度器，因此即使消息已发送到优先级高于调用方的任务所在的消息队列，调用方也会恢复执行。如果任务（或 ISR）调用 `OSPost()` 将执行更多 POST 操作，用户不希望在完成前重新调度，且多个 POST 需要同时生效，请使用此选项。

**p_err** 是指向变量的指针，该变量将包含此函数返回的错误代码。

**OS_ERR_NONE** 如果队列上没有任务在等待。在这种情况下，返回值也为 0。

**OS_ERR_MSG_POOL_EMPTY** 如果没有更多的 `OS_MSG` 结构可用于存储消息。

**OS_ERR_OBJ_PTR_NULL** 如果 `p_q` 是 `NULL` 指针。

**OS_ERR_OBJ_TYPE** 如果 `p_q` 不指向消息队列。

**OS_ERR_Q_MAX** 如果队列已满，因此无法接受更多消息。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

- Queues must be created before they are used.
- 队列在使用前必须创建。
- Possible combinations of options are:
- 选项的可能组合如下：
  - OS_OPT_POST_FIFO
  - OS_OPT_POST_LIFO
  - OS_OPT_POST_FIFO + OS_OPT_POST_ALL
  - OS_OPT_POST_LIFO + OS_OPT_POST_ALL
  - OS_OPT_POST_FIFO + OS_OPT_POST_NO_SCHED
  - OS_OPT_POST_LIFO + OS_OPT_POST_NO_SCHED
  - OS_OPT_POST_FIFO + OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED
  - OS_OPT_POST_LIFO + OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED
- Although the example below shows calling OSQPost() from a task, it can also be called from an ISR.
- 尽管下面的示例显示从任务中调用 OSQPost()，但也可以从 ISR 中调用。

### EXAMPLE

### 示例

```
OS_Q			CommQ;
CPU_INT08U	CommRxBuf[100];

void CommTaskRx (void *p_arg)
{
    OS_ERR err;

    (void)p_arg;
    while (DEF_ON) {
        :
        OSQPost(&CommQ,
                &CommRxBuf[0],
                sizeof(CommRxBuf),
                OS_OPT_POST_FIFO + OS_OPT_POST_ALL + OS_OPT_POST_NO_SCHED,
                &err);
        /* Check "err" */
        :
    }
}
```

## A-40 OSSafetyCriticalStart()

```
void OSSafetyCriticalStart (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_core.c | 仅任务 | OS_SAFETY_CRITICAL_EN 165108 |

OSSafetyCriticalStart() 允许您的代码通知 µC/OS-III，您已完成所有内核对象的初始化和创建。调用 OSSafetyCriticalStart() 后，您的应用程序代码将不再被允许创建内核对象。

### ARGUMENTS

### 参数

None

无

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无

### EXAMPLE

### 示例

```
void AppStartTask (void *p_arg)
{
    (void)p_arg;
    /* Create tasks and other kernel objects */
    OSSafetyCriticalStart();
    /* Your code is no longer allowed to create kernel objects */
    while (DEF_ON) {
        ;
    }
}
```

## A-41 OSSched()

```
void OSSched (void)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_core.c | 仅任务 | 不适用 |

OSSched() 允许任务调用调度器。如果创建一系列“POST”操作，并将 OS_OPT_POST_NO_SCHED 指定为 POST 选项，请使用此函数。

OSSched() 只能由任务级代码调用。此外，如果调度器已锁定（即之前已调用 OSSchedLock()），则 OSSched() 将无效。

如果比调用任务优先级更高的任务准备就绪，OSSched() 将上下文切换到该任务。

### ARGUMENTS

### 参数

None

无

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无

### EXAMPLE

### 示例

```
void TaskX (void *p_arg)
{
    (void)p_arg;

    while (DEF_ON) {
        ;
        OSQPost();       /* Posts with OS_OPT_POST_NO_SCHED option     */
        /* Check "err"                                 */
        OSQPost();
        /* Check "err"                                 */
        OSQPost();
        /* Check "err"                                 */
        ;
        OSSched();    /* Run the scheduler             */
        ;
    }
}
```

## A-42 OSSchedLock()

```
void OSSchedLock ( OS_ERR *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅任务 | 不适用 |

OSSchedLock() 会阻止任务重新调度，直到调用其对应函数 OSSchedUnlock() 为止。调用 OSSchedLock() 的任务保留对 CPU 的控制权，即使其他优先级更高的任务准备就绪也是如此。但是，中断仍然被识别和服务（假设中断已启用）。OSSchedLock() 和 OSSchedUnlock() 必须成对使用。

µC/OS-III 允许 OSSchedLock() 嵌套多达 250 层。当进行相同次数的 OSSchedUnlock() 调用时，调度将被启用。

### ARGUMENTS

### 参数

p_err 是指向变量的指针，该变量将包含此函数返回的错误代码。

- OS_ERR_NONE 调度器已锁定。
- OS_ERR_LOCK_NESTING_OVF 如果用户调用此函数次数过多。
- OS_ERR_OS_NOT_RUNNING 如果在调用 OSStart() 之前调用此函数。
- OS_ERR_SCHED_LOCK_ISR 尝试从 ISR 调用。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

调用 OSSchedLock() 后，应用程序不得进行会挂起当前任务执行的系统调用；也就是说，应用程序不能调用 OSTimeDly()、OSTimeDlyHMSM()、OSFlagPend()、OSSemPend()、OSMutexPend() 或 OSQPend()。由于调度器被锁定，不允许其他任务运行，系统将死锁。

### EXAMPLE

### 示例

```
void TaskX( void *p_arg )
{
    OS_ERR  err;


    (void)p_arg;
    while (DEF_ON) {
        ;
        OSSchedLock(&err);    /* Prevent other tasks to run   */
        /* Check "err"         */
        ;                       /* Code protected from context switch */
        OSSchedUnlock(&err);   /* Enable other tasks to run   */
        /* Check "err"         */
        ;
    }
}
```

## A-43 OSSchedRoundRobinCfg()

```
void  OSSchedRoundRobinCfg( CPU_BOOLEAN  en,
                            OS_TICK       dflt_time_quanta,
                            OS_ERR       *p_err)
```

| 文件 | 调用来源 | 代码启用条件 |
| :--- | :--- | :--- |
| os_core.c | 任务或启动代码 | OS_CFG_SCHED_ROUND_ROBIN_EN |

OSSchedRoundRobinCfg() 用于启用或禁用轮询调度。

### ARGUMENTS

### 参数

en 设置为 DEF_ENABLED 时启用轮询调度，设置为 DEF_DISABLED 时禁用轮询调度。

dflt_time_quanta 是分配给任务的默认时间片。当任务创建时指定的时间片值为 0 时，将使用此值。换句话说，如果用户未为任务的时间片指定非零值，则将使用此值。如果为该参数传递 0，µC/OS-III 将假设时间片为 tick 频率的 1/10。例如，如果 tick 频率为 1000 Hz 且 dflt_time_quanta 指定为 0，µC/OS-III 将把时间片设置为 10 毫秒。

p_err 是指向用于保存错误代码的变量的指针：

OS_ERR_NONE 如果调用成功。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无

### EXAMPLE

### 示例

```
void main (void)
{
    OS_ERR err;

    ;
    OSInit(&err);    /* Initialize uC/OS-III */
    ;
    ;
    OSSchedRoundRobinCfg(DEF_ENABLED,
                         10,
                         &err);

    /* Check "err" */
    ;
    ;
    OSStart(&err);    /* Start Multitasking */
}
```

## A-44 OSSchedRoundRobinYield()

```
void OSSchedRoundRobinYield (OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用条件 |
|---|---|---|
| os_core.c | 仅任务 | OS_CFG_SCHED_ROUND_ROBIN_EN |

OSSchedRoundRobinYield() 用于自愿放弃任务的时间片，假设有其他任务以相同优先级运行。

### ARGUMENTS

### 参数

- **p_err** 是指向用于保存错误代码的变量的指针：
  - **OS_ERR_NONE**: 如果调用成功。
  - **OS_ERR_ROUND_ROBIN_1**: 如果当前优先级别中只有一个任务准备就绪。
  - **OS_ERR_ROUND_ROBIN_DISABLED**: 如果未启用轮询调度。请参阅 OSSchedRoundRobinCfg() 以启用或禁用。
  - **OS_ERR_SCHED_LOCKED**: 如果调度器已锁定且 µC/OS-III 无法切换任务。
  - **OS_ERR_YIELD_ISR**: 如果从 ISR 中调用此函数。

### RETURNED VALUE

### 返回值

None

无

### NOTES/WARNINGS

### 注意/警告

None

无

