

## OSFlagQuery()

```c
OS_FLAGS OSFlagQuery(OS_FLAG_GRP *pgrp, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 9 | OS_FLAG.C | 任务或 ISR | OS_FLAG_EN && OS_FLAG_QUERY_EN |

OSFlagQuery() 用于获取组中事件标志的当前值。此时，此函数 **不** 返回等待事件标志组的任务列表。

### 参数

- pgrp
  是指向事件标志组的指针。创建事件标志组时，此指针会返回给您的应用程序 [参见 OSFlagCreate()]。

- err
  是指向错误代码的指针，可以是：

  - OS_NO_ERR
    调用成功。

  - OS_FLAG_INVALID_PGRP
    您传递了一个 NULL 指针。

  - OS_ERR_EVENT_TYPE
    您没有指向事件标志组。

### 返回值

事件标志组中标志的状态。

### 注意/警告

- 1. 要查询的事件标志组必须已创建。
- 2. 您可以从 ISR 中调用此函数。

### 示例

```c
OS_FLAG_GRP *EngineStatusFlags;

void Task (void *pdata)
{
    OS_FLAGS flags;
    INT8U   err;

    pdata = pdata;
    for (;;) {
        .
        .
        .
        flags = OSFlagQuery(EngineStatusFlags, &err);
        .
        .
    }
}
```

## OSInit()

```c
void OSInit(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅启动代码 | N/A |

OSInit() 初始化 µC/OS-II，并且必须在调用 OSStart() 之前调用，OSStart() 实际启动多任务。

### 参数

无

### 返回值

无

### 注意/警告

- 1. OSInit() 必须在 OSStart() 之前调用。

### 示例

```c
void main (void)
{
.
.
.
OSInit(); /* Initialize uC/OS-II */
.
.
.
OSStart(); /* Start Multitasking */
}
```

## OSIntEnter()

```c
void OSIntEnter(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅 ISR | N/A |

OSIntEnter() 通知 µC/OS-II 正在处理 ISR，这使 µC/OS-II 能够跟踪中断嵌套。OSIntEnter() 与 OSIntExit() 配合使用。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 此函数不得由任务级代码调用。
- 2. 您可以直接在 ISR 中递增中断嵌套计数器 (OSIntNesting)，以避免函数调用/返回的开销。在 ISR 中递增 OSIntNesting 是安全的，因为假设在需要递增 OSIntNesting 时中断已被禁用。
- 3. 您可以将中断嵌套深度最多嵌套 255 级。

### 示例 1

(Intel 80x86, 实模式，大模型)

使用 OSIntEnter() 以与 µC/OS 保持向后兼容性。

```asm
ISRx PROC FAR
PUSHA ; Save interrupted task's context
PUSH ES
PUSH DS
;
CALL FAR PTR _OSIntEnter ; Notify µC/OS-II of start of ISR
.
.
POP DS ; Restore processor registers
POP ES
POPA
IRET ; Return from interrupt
ISRx ENDP
```

### 示例 2

(Intel 80x86, 实模式，大模型)

```asm
ISRx    PROC    FAR
            PUSHA                   ; Save interrupted task's context
            PUSH    ES
            PUSH    DS
;
            MOV     AX, SEG(_OSIntNesting)  ; Reload DS
            MOV     DS, AX
;
            INC     BYTE PTR _OSIntNesting  ; Notify uC/OS-II of start of ISR
            .
            .
            .
            POP     DS                ; Restore processor registers
            POP     ES
            POPA
            IRET                      ; Return from interrupt
    ISRx    ENDP
```

## OSIntExit()

```c
void OSIntExit(void);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 3 | OS_CORE.C | 仅 ISR | N/A |

OSIntExit() 通知 µC/OS-II ISR 已完成，这使 µC/OS-II 能够跟踪中断嵌套。OSIntExit() 与 OSIntEnter() 配合使用。当最后一个嵌套中断完成时，OSIntExit() 会确定是否有更高优先级的任务准备运行，在这种情况下，中断将返回到更高优先级的任务，而不是被中断的任务。

### 参数

无

### 返回值

无

### 注意/警告

- 1. 此函数不得由任务级代码调用。此外，如果您决定递增 OSIntNesting，仍然需要调用 OSIntExit()。

### 示例

(Intel 80x86, 实模式，大模型)

```asm
ISRx    PROC    FAR
            PUSHA              ; Save processor registers
            PUSH    ES
            PUSH    DS
            .
            .
            CALL    FAR PTR _OSIntExit ; Notify µC/OS-II of end of ISR
            POP     DS            ; Restore processor registers
            POP     ES
            POPA
            IRET                  ; Return to interrupted task
ISRx    ENDP
```

## OSMboxAccept()

```c
void *OSMboxAccept(OS_EVENT *pevent);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务或 ISR | OS_MBOX_EN && OS_MBOX_ACCEPT_EN |

OSMboxAccept() 允许您查看所需邮箱中是否有可用消息。与 OSMboxPend() 不同，如果没有可用消息，OSMboxAccept() 不会挂起调用任务。换句话说，OSMboxAccept() 是非阻塞的。如果有可用消息，则消息将返回给您的应用程序，并且邮箱内容将被清除。此调用通常由 ISR 使用，因为 ISR 不允许在邮箱处等待消息。

### 参数

- pevent 是接收消息的邮箱指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。

### 返回值

如果有可用消息，则返回指向消息的指针；如果邮箱不包含消息，则返回 NULL。

### 注意/警告

- 1. 使用邮箱前必须先创建它们。

### 示例

```c
OS_EVENT *CommMbox;

void Task (void *pdata)
{
    void *msg;

    pdata = pdata;
    for (;;) {
        msg = OSMboxAccept(CommMbox); /* Check mailbox for a message */
        if (msg != (void *)0) {
            .
            .
            /* Message received, process */
        } else {
            .
            .
            /* Message not received, do .. */
            /* .. something else */
        }
        .
        .
    }
}
```

## OSMboxCreate()

```c
OS_EVENT *OSMboxCreate(void *msg);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务或启动代码 | OS_MBOX_EN |

OSMboxCreate() 创建并初始化一个邮箱。邮箱允许任务或 ISR 将指针大小的变量（消息）发送给一个或多个任务。

### 参数

msg 用于初始化邮箱的内容。当 msg 为 NULL 指针时，邮箱为空。当 msg 非 NULL 时，邮箱最初包含一条消息。

### 返回值

指向分配给邮箱的事件控制块的指针。如果没有可用的事件控制块，OSMboxCreate() 返回一个 NULL 指针。

### 注意/警告

- 1. 使用邮箱前必须先创建它们。

### 示例

```c
OS_EVENT *CommMbox;

void main (void)
{
    .
    .
    .
    OSInit();                          /* Initialize uC/OS-II */
    .
    .
    .
    CommMbox = OSMboxCreate((void *)0); /* Create COMM mailbox */
    OSStart();                         /* Start Multitasking */
}
```

## OSMboxDel()

```c
OS_EVENT *OSMboxDel(OS_EVENT *pevent, INT8U opt, INT8U *err);
```

| 章节 | 文件 | 调用来源 | 代码启用条件 |
|---|---|---|---|
| 10 | OS_MBOX.C | 任务 | OS_MBOX_EN 和 OS_MBOX_DEL_EN |

OSMboxDel() 用于删除消息邮箱。此函数使用起来很危险，因为多个任务可能会尝试访问已删除的邮箱。您应始终非常小心地使用此函数。一般来说，在删除邮箱之前，必须先删除所有可以访问该邮箱的任务。

### 参数

- **pevent**: 是指向邮箱的指针。创建邮箱时，此指针会返回给您的应用程序 [参见 OSMboxCreate()]。
- **opt**: 指定您是否只希望在没有挂起任务时删除邮箱 (OS_DEL_NO_PEND)，或者是否无论任务是否挂起都始终删除邮箱 (OS_DEL_ALWAYS)。在这种情况下，所有挂起的任务都将就绪。
- **err**: 是指向用于保存错误代码的变量的指针。错误代码可以是以下之一：
  - OS_NO_ERR: 如果调用成功且邮箱已被删除。
  - OS_ERR_DEL_ISR: 如果您尝试从 ISR 删除邮箱。
  - OS_ERR_INVALID_OPT: 如果您未在 opt 参数中指定上述两个选项之一。
  - OS_ERR_TASK_WAITING: 有一个或多个任务正在等待邮箱。
  - OS_ERR_EVENT_TYPE: 如果 pevent 未指向邮箱。
  - OS_ERR_PEVENT_NULL: 如果没有更多可用的 OS_EVENT 结构。

### 返回值

如果邮箱被删除，则返回 NULL 指针；如果未删除邮箱，则返回 pevent。在后一种情况下，您需要检查错误代码以确定原因。

### 注意/警告

- 1. 您应谨慎使用此调用，因为其他任务可能期望邮箱存在。
- 2. 当挂起的任务被就绪时，中断被禁用，这意味着中断延迟取决于等待邮箱的任务数量。
- 3. OSMboxAccept() 的调用者不知道邮箱已被删除。

