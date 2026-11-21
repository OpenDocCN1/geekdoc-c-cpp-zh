

### 注意/警告

- 1. 信号量必须在使用前创建。

### 示例

```
OS_EVENT *DispSem;

void DispTask (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        OSSemPend(DispSem, 0, &err);
        .      /* The only way this task continues is if ... */
        .      /* ... the semaphore is signaled! */
    }
}
```

## OSSemPost()

```
INT8U OSSemPost(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 任务或中断服务程序 | OS_SEM_EN |

调用 OSSemPost() 可对信号量发出信号。如果信号量值为 0 或更大，则将其递增，并且 OSSemPost() 返回到其调用者。如果有任务正在等待信号量发出信号，OSSemPost() 将从等待列表中移除挂起的最高优先级任务，并使该任务处于可运行状态。然后调用调度程序来确定被唤醒的任务是否现在是最高优先级的可运行任务。

### 参数

pevent 是指向信号量的指针。创建信号量时，此指针将返回给您的应用程序 [参见 OSSemCreate()]。

### 返回值

OSSemPost() 返回以下错误代码之一：

- OS_NO_ERR：信号量成功发出信号。
- OS_SEM_OVF：信号量计数溢出。
- OS_ERR_EVENT_TYPE：pevent 不指向信号量。
- OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。

### 注意/警告

- 1. 信号量必须在使用前创建。

### 示例

```
OS_EVENT *DispSem;

void TaskX (void *pdata)
{
    INT8U err;

    pdata = pdata;
    for (;;) {
        .
        .
        err = OSSemPost(DispSem);
        switch (err) {
            case OS_NO_ERR:
                /* Semaphore signaled */
                break;

            case OS_SEM_OVF:
                /* Semaphore has overflowed */
                break;
            .
            .
            .
        }
    }
}
```

## OSSemQuery()

INT8U OSSemQuery(OS_EVENT *pevent, OS_SEM_DATA *pdata);

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 7 | OS_SEM.C | 任务或中断服务程序 | OS_SEM_EN && OS_SEM_QUERY_EN |

OSSemQuery() 获取有关信号量的信息。您的应用程序必须分配一个 OS_SEM_DATA 数据结构，用于从信号量的事件控制块接收数据。OSSemQuery() 允许您确定是否有任务正在等待信号量以及等待的任务数量（通过计算 OSEventTbl[] 字段中 1 的个数），并获取信号量计数。请注意，OSEventTbl[] 的大小由 #define 常量 OS_EVENT_TBL_SIZE 建立（参见 uCOS_II.H）。

### 参数

pevent 是指向信号量的指针。创建信号量时，此指针将返回给您的应用程序 [参见 OSSemCreate()]。

pdata 是指向类型为 OS_SEM_DATA 的数据结构的指针，该结构包含以下字段

```
INT16U OSCnt;
INT8U OSEventTbl[OS_EVENT_TBL_SIZE];
INT8U OSEventGrp;
```

### 返回值

OSSemQuery() 返回以下错误代码之一：

- OS_NO_ERR：调用成功。
- OS_ERR_EVENT_TYPE：您未传递指向信号量的指针。
- OS_ERR_PEVENT_NULL：pevent 为 NULL 指针。

### 注意/警告

- 1. 信号量必须在使用前创建。

### 示例

在此示例中，检查信号量的内容以确定在函数调用时正在等待的最高优先级任务。

```
OS_EVENT *DispSem;

void Task (void *pdata)
{
    OS_SEM_DATA sem_data;
    INT8U       err;
    INT8U       highest; /* Highest priority task waiting on sem. */
    INT8U       x;
    INT8U       y;


    pdata = pdata;
    for (;;) {
        .
        .
        .
        err = OSSemQuery(DispSem, &sem_data);
        if (err == OS_NO_ERR) {
            if (sem_data.OSEventGrp != 0x00) {
                y       = OSUnMapTbl[sem_data.OSEventGrp];
                x       = OSUnMapTbl[sem_data.OSEventTbl[y]];
                highest = (y << 3) + x;
                .
                .
            }
        }
        .
        .
    }
}
```

## OSStart()

```
void OSStart(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅启动代码 | N/A |

OSStart() 在 µC/OS-II 下启动多任务。此函数通常从启动代码中调用，但在调用 OSInit() 之后。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 调用 OSStart() 之前必须先调用 OSInit()。OSStart() 应仅由您的应用程序代码调用一次。如果多次调用 OSStart()，第二次及后续调用不会执行任何操作。

### 示例

```
void main (void)
{
    .       /* User Code       */
    .
    OSInit();       /* Initialize uC/OS-II   */
    .       /* User Code       */
    .
    OSStart();      /* Start Multitasking    */
    /* Any code here should NEVER be executed! */
}
```

## OSStatInit()

void OSStatInit(void);

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅启动代码 | OS_TASK_STAT_EN && OS_TASK_CREATE_EXT_EN |

OSStatInit() 确定在没有其他任务执行时 32 位计数器可以达到的最大值。当您的应用程序中仅创建了一个任务且多任务已启动时，必须调用此函数；也就是说，此函数必须从创建的第一个且唯一的任务中调用。

### 参数

无

### 返回值

无

### 注意/警告

无

### 示例

```
/* void FirstAndOnlyTask (void *pdata)
{
    .
    .
    .
    OSStatInit();      /* Compute CPU capacity with no task running */
    .
    OSTaskCreate(...); /* Create the other tasks */
    OSTaskCreate(...);
    .
    for (;;) {
        .
        .
    }
}
```

## OSTaskChangePrio()

```
INT8U OSTaskChangePrio(INT8U oldprio, INT8U newprio);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 4 | OS_TASK.C | 仅任务 | OS_TASK_CHANGE_PRIO_EN |

OSTaskChangePrio() 更改任务的优先级。

### 参数

- oldprio 是要更改的任务的优先级编号。
- newprio 是新任务的优先级。

### 返回值

OSTaskChangePrio() 返回以下错误代码之一：

- OS_NO_ERR：任务优先级已更改。
- OS_PRIO_INVALID：旧优先级或新优先级等于或超过 OS_LOWEST_PRIO。
- OS_PRIO_EXIST：newprio 已存在。
- OS_PRIO_ERR：不存在具有指定旧优先级的任务（即，oldprio 指定的任务不存在）。

### 注意/警告

- 1. 所需的优先级不得已被分配；否则，将返回错误代码。此外，OSTaskChangePrio() 会验证要更改的任务是否存在。

### 示例

```
void TaskX (void *data)
{
    INT8U err;

    for (;;) {
        .
        .
        .
        err = OSTaskChangePrio(10, 15);
        .
        .
        .
    }
}
```

## OSTaskCreate()

```
INT8U OSTaskCreate(void (*task)(void *pd),
void *pdata,
OS_STK *ptos,
INT8U prio);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 4 | OS_TASK.C | 任务或启动代码 | OS_TASK_CREATE_EN |

OSTaskCreate() 创建一个任务，以便 µC/OS-II 可以对其进行管理。任务可以在多任务启动之前创建，也可以由运行中的任务创建。任务不能由 ISR 创建。任务必须编写为无限循环，如下所示，并且不得返回。

OSTaskCreate() 用于与 µC/OS 保持向后兼容，以及在不需要 OSTaskCreateExt() 的附加功能时使用。

取决于堆栈帧的构建方式，您的任务中断可能处于启用或禁用状态。有关详细信息，请查看特定于处理器的代码。

```
void Task (void *pdata)
{
    .
    .       /* Do something with 'pdata'    */
    for (;;) {       /* Task body, always an infinite loop. */
        .
        .
        /* Must call one of the following services: */
        /*    OSMboxPend()                            */
        /*    OSFlagPend()                            */
        /*    OSMutexPend()                           */
        /*    OSQPend()                               */
        /*    OSSemPend()                             */
        /*    OSTimeDly()                             */
        /*    OSTimeDlyHMSM()                         */
        /*    OSTaskSuspend()   (Suspend self)        */
        /*    OSTaskDel()       (Delete self)         */
        .
        .
    }
}
```

