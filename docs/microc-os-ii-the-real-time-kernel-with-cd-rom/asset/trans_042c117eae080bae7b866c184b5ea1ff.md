

## Arguments

**task** 是任务代码的指针。

**pdata** 是指向可选数据区域的指针，用于在创建任务时向任务传递参数。就任务而言，它认为自己被调用并传递了参数 `pdata`。`pdata` 可用于向创建的任务传递参数。例如，你可以创建一个处理异步串行端口的通用任务。`pdata` 可用于向此任务传递其需要管理的串行端口的信息：端口地址、波特率、位数、奇偶校验等。

**ptos** 是指向任务栈顶的指针。栈用于在中断期间存储局部变量、函数参数、返回地址和 CPU 寄存器。栈的大小由任务的要求和预期的中断嵌套决定。确定栈的大小需要知道任务本身及所有嵌套函数的局部变量存储需要多少字节，以及中断的要求（考虑嵌套）。如果配置常量 `OS_STK_GROWTH` 设置为 1，则假设栈向下增长（即，从高内存到低内存）。因此 `ptos` 需要指向栈上最高 *有效* 内存位置。如果 `OS_STK_GROWTH` 设置为 0，则假设栈向相反方向增长（即，从低内存到高内存）。

**prio** 是任务优先级。每个任务必须分配一个唯一的优先级编号，编号越低，优先级越高（即，任务重要性）。

## Returned Value

`OSTaskCreate()` 返回以下错误代码之一：

| 代码 | 描述 |
|---|---|
| `OS_NO_ERR` | 函数执行成功。 |
| `OS_PRIO_EXIST` | 请求的优先级已存在。 |
| `OS_PRIO_INVALID` | `prio` 高于 `OS_LOWEST_PRIO`。 |
| `OS_NO_MORE_TCB` | µC/OS-II 没有更多可分配的 `OS_TCB`。 |

## Notes/Warnings

- 1. 任务的栈必须使用 `OS_STK` 类型声明。
- 2. 任务必须始终调用 µC/OS-II 提供的服务之一，以等待时间到期、挂起任务或等待事件发生（等待邮箱、队列或信号量）。这允许其他任务获得 CPU 控制权。
- 3. 不应使用任务优先级 0、1、2、3、`OS_LOWEST_PRIO` - 3、`OS_LOWEST_PRIO` - 2、`OS_LOWEST_PRIO` - 1 和 `OS_LOWEST_PRIO`，因为它们保留供 µC/OS-II 使用。这样最多可留给应用程序 56 个任务。

## Example 1

此示例表明 `Task1()` 接收到的参数未被使用，因此指针 `pdata` 设置为 `NULL`。请注意，我假设栈从高内存向低内存增长，因为我传递了栈 `Task1Stk[]` 的最高有效内存位置的地址。如果你使用的处理器中栈向相反方向增长，请将 `&Task1Stk[0]` 作为任务的栈顶传递。

将 `pdata` 赋值给其自身用于防止编译器发出关于 `pdata` 未被使用的警告。换句话说，如果我没有添加这一行，某些编译器会抱怨 'WARNING - variable `pdata` not used.'

```
OS_STK  Task1Stk[1024];

void main (void)
{
    INT8U err;

    .
    OSInit();                    /* Initialize µC/OS-II         */
    .
    OSTaskCreate(Task1,
                 (void *)0,
                 &Task1Stk[1023],
                 25);
    .
    OSStart();                   /* Start Multitasking          */
}

void Task1 (void *pdata)
{
    pdata = pdata;               /* Prevent compiler warning    */
    for (;;) {
        .                        /* Task code                   */
        .
    }
}
```

## Example 2

你可以创建一个可多次实例化的通用任务。例如，处理串行端口的任务可以传递一个描述特定端口（即端口地址和波特率）的数据结构的地址。请注意，每个任务都有自己的栈空间和自己的（不同）优先级。在此示例中，我任意决定 COM1 是两个端口中最重要的一个。

```
OS_STK *Comm1Stk[1024];
COMM_DATA Comm1Data;       /* Data structure containing COMM port */
                           /* Specific data for channel 1 */

OS_STK *Comm2Stk[1024];
COMM_DATA Comm2Data;       /* Data structure containing COMM port */
                           /* Specific data for channel 2 */

void main (void)
{
    INT8U err;

    .

    OSInit();              /* Initialize µC/OS-II */

    .

    /* Create task to manage COM1 */
    OSTaskCreate(CommTask,
                 (void *)&Comm1Data,
                 &Comm1Stk[1023],
                 25);

    /* Create task to manage COM2 */
    OSTaskCreate(CommTask,
                 (void *)&Comm2Data,
                 &Comm2Stk[1023],
                 26);

    .

    OSStart();             /* Start Multitasking */
}

void CommTask (void *pdata) /* Generic communication task */
{
    for (;;) {
        .                  /* Task code */
        .
    }
}
```

## OSTaskCreateExt()

```
INT8U OSTaskCreateExt(void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT8U prio,
INT16U id,
OS_STK *pbos,
INT32U stk_size,
void *pext,
INT16U opt);
```

| 章节 | 文件 | 调用来源 | 由代码启用 |
| :--- | :--- | :--- | :--- |
| 4 | OS_TASK.C | 任务或启动代码 | N/A |

OSTaskCreateExt() 创建一个由 µC/OS-II 管理的任务。此函数的用途与 OSTaskCreate() 相同，但它允许你向 µC/OS-II 指定关于任务的附加信息。任务可以在多任务开始之前或由正在运行的任务创建。任务不能由 ISR 创建。任务必须编写为无限循环，如下所示，且不能返回。取决于堆栈帧的构建方式，你的任务中断可能处于启用或禁用状态。你需要查阅处理器特定代码以获取详细信息。请注意，前四个参数与 OSTaskCreate() 的参数完全相同。这样做是为了简化迁移到这个新的、更强大的函数。强烈建议你使用 OSTaskCreateExt() 而不是较旧的 OSTaskCreate() 函数，因为它灵活得多。

```
void Task (void *pdata)
{
    .
    /* Do something with 'pdata' */
    for (;;) { /* Task body, always an infinite loop. */
        .
        .
        /* Must call one of the following services: */
        /* OSMboxPend() */
        /* OSFlagPend() */
        /* OSMutexPend() */
        /* OSQPend() */
        /* OSSemPend() */
        /* OSTimeDly() */
        /* OSTimeDlyHMSM() */
        /* OSTaskSuspend() (Suspend self) */
        /* OSTaskDel() (Delete self) */
        .
        .
    }
}
```

## Arguments

- **task** 是任务代码的指针。

- **pdata** 是指向可选数据区域的指针，用于在创建任务时向任务传递参数。就任务而言，它认为自己被调用并传递了参数 `pdata`。`pdata` 可用于向创建的任务传递参数。例如，你可以创建一个处理异步串行端口的通用任务。`pdata` 可用于向此任务传递其需要管理的串行端口的信息：端口地址、波特率、位数、奇偶校验等。

- **ptos** 是指向任务栈顶的指针。栈用于在中断期间存储局部变量、函数参数、返回地址和 CPU 寄存器。此栈的大小由任务的要求和预期的中断嵌套决定。确定栈的大小需要知道任务本身及所有嵌套函数的局部变量存储需要多少字节，以及中断的要求（考虑嵌套）。如果配置常量 `OS_STK_GROWTH` 设置为 1，则假设栈向下增长（即，从高内存到低内存）。因此 `ptos` 需要指向栈上最高有效内存位置。如果 `OS_STK_GROWTH` 设置为 0，则假设栈向相反方向增长（即，从低内存到高内存）。

- **prio** 是任务优先级。每个任务必须分配一个唯一的优先级编号：编号越低，任务的优先级（即重要性）越高。

- **id** 是任务的 ID 编号。目前，ID 未在任何其他函数中使用，仅添加到 `OSTaskCreateExt()` 中以供将来扩展。你应将 `id` 设置为与任务优先级相同的值。

- **pbos** 是指向任务栈底的指针。如果配置常量 `OS_STK_GROWTH` 设置为 1，则假设栈向下增长（即，从高内存到低内存）；因此，`pbos` 必须指向最低的有效栈位置。如果 `OS_STK_GROWTH` 设置为 0，则假设栈向相反方向增长（即，从低内存到高内存）；因此，`pbos` 必须指向最高的有效栈位置。`pbos` 由栈检查函数 `OSTaskStkChk()` 使用。

- **stk_size** 指定任务栈的大小（以元素数量为单位）。如果 `OS_STK` 设置为 `INT8U`，则 `stk_size` 对应栈上可用的字节数。如果 `OS_STK` 设置为 `INT16U`，则 `stk_size` 包含栈上可用的 16 位条目数。最后，如果 `OS_STK` 设置为 `INT32U`，则 `stk_size` 包含栈上可用的 32 位条目数。

- **pext** 是指向用户提供的内存位置（通常是数据结构）的指针，用作 TCB 扩展。例如，此用户内存可在上下文切换期间保存浮点寄存器的内容、每个任务的执行时间、任务被切换进的次数等等。

