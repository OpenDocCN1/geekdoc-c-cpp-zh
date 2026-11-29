

### \Micrium
包含 Micrium 提供的所有软件组件和项目。

### \Software
此子目录包含所有软件组件和项目。

### \uC-LIB
这是 uC/LIB 的主目录。

### \Cfg\Template
此目录包含一个配置模板文件（LIB_CFG.H），需要将其复制到应用程序目录，以根据应用程序要求配置 uC/LIB 模块。

LIB_CFG.H 决定是否启用汇编语言优化（假设处理器有汇编语言文件，即 LIB_MEM_A.ASM）以及一些其他 #define。

## 2-8 摘要

以下是基于 uC/OS-III 的项目中涉及的所有目录和文件的摘要。最右侧的 "<Cfg>" 表示这些文件通常会被复制到应用程序（即项目）目录，并根据项目要求进行编辑。

- \Micrium
- \Software
  - \EvalBoards
    - \<manufacturer>
      - \<board name>
        - \<compiler>
          - \<project name>
            - \APP.C
            - \APP.H
            - \other
- \CPU
  - \<manufacturer>
    - \<architecture>
      - \*.*

```
\uCOS-III
\Cfg\Template
    \OS_APP_HOOKS.C
    \OS_CFG.H         <-Cfg
    \OS_CFG_APP.H     <-Cfg
\Source
    \OS_CFG_APP.C
    \OS_CORE.C
    \OS_DBG.C
    \OS_FLAG.C
    \OS_INT.C
    \OS_MEM.C
    \OS_MSG.C
    \OS_MUTEX.C
    \OS_PEND_MULTI.C
    \OS_PRIO.C
    \OS_Q.C
    \OS_SEM.C
    \OS_STAT.C
    \OS_TASK.C
    \OS_TICK.C
    \OS_TIME.C
    \OS_TMR.C
    \OS_VAR.C
    \OS.H
    \OS_TYPE.H        <-Cfg
\Ports
    <\architecture>
        <\compiler>
            \OS_CPU.H
            \OS_CPU_A.ASM
            \OS_CPU.C
\uC-CPU
    \CPU_CORE.C
    \CPU_CORE.H
    \CPU_DEF.H
\Cfg\Template
    \CPU_CFG.H        <-Cfg
\architecture
\compiler
    \CPU.H
    \CPU_A.ASM
    \CPU_C.C
\uC-LIB
\LIB_ASCII.C
\LIB_ASCII.H
\LIB_DEF.H
\LIB_MATH.C
\LIB_MATH.H
\LIB_MEM.C
\LIB_MEM.H
\LIB_MEM.H
\LIB_STR.C
\LIB_STR.H
\Cfg\Template
    \LIB_CFG.H        <-Cfg
\Ports
\architecture
\compiler
    \LIB_MEM_A.ASM
```

## 使用 µC/OS-III 入门

µC/OS-III 以一组执行特定操作的函数形式为应用程序代码提供服务。µC/OS-III 提供用于管理任务、信号量、消息队列、互斥信号量等的服务。就应用程序而言，它调用 µC/OS-III 函数，就像调用任何其他函数一样。换句话说，应用程序现在可以访问一个包含约 70 个新函数的库。

在本章中，读者将体会到开始使用 µC/OS-III 是多么容易。有关本章中介绍的几种 µC/OS-III 服务的完整描述，请参阅第 383 页的附录 A，“µC/OS-III API 参考”。

假设项目设置（文件和目录）如上一章所述，并且正在使用的目标处理器存在 C 编译器。但是，本章不对所使用的工具或处理器做任何假设。

### 3-1 单任务应用程序

清单 3-1 显示了名为 APP.C 的简单应用程序文件的上半部分。

```
/*
 *********************************************************************************************************
 *                                                INCLUDE FILES
 *********************************************************************************************************
 */

/*
#include <app_cfg.h>                                        (1)
#include <bsp.h>
#include <os.h>
*/

/*
 *********************************************************************************************************
 *                                               LOCAL GLOBAL VARIABLES
 *********************************************************************************************************
 */
/*
static  OS_TCB      AppTaskStartTCB;                        (2)
static  CPU_STK     AppTaskStartStk[APP_TASK_START_STK_SIZE]; (3)
*/

/*
 *********************************************************************************************************
 *                                               FUNCTION PROTOTYPES
 *********************************************************************************************************
 */
/*
static  void  AppTaskStart (void *p_arg);                   (4)
```

清单 3-1 APP.C（第 1 部分）

L3-1(1) 与任何 C 程序一样，包含构建应用程序所需的头文件。

APP_CFG.H 是一个用于配置应用程序的头文件。在我们的示例中，APP_CFG.H 包含用于建立任务优先级、堆栈大小和其他应用程序特定内容的 #define 常量。

BSP.H 是板级支持包（BSP）的头文件，它定义了 #define 和函数原型，例如 BSP_Init()、BSP_LED_On()、OS_TS_GET() 等。

OS.H 是 µC/OS-III 的主头文件，包含以下头文件：

- OS_CFG.H
- CPU.H
- CPU_CFG.H
- CPU_CORE.H
- OS_TYPE.H
- OS_CPU.H

L3-1(2) 我们将创建一个应用程序任务，并有必要为此任务分配任务控制块（OS_TCB）。

L3-1(3) 每个创建的任务都需要自己的堆栈。必须使用 CPU_STK 数据类型声明堆栈。堆栈可以像这里所示那样静态分配，也可以使用 malloc() 从堆中动态分配。不需要释放堆栈空间，因为任务永远不应该停止，并且堆栈将始终被使用。

L3-1(4) 这是我们将创建的任务的函数原型。

大多数 C 应用程序从 main() 开始，如清单 3-2 所示。

```
```c
void main (void)
{
    OS_ERR  err;

    BSP_IntDisAll();                                                (1)

    OSInit(&err);                                                 (2)
    if (err == OS_ERR_NONE) {                                     (3)
        /* Something didn't get initialized correctly ... */
        /* ... check OS.h for the meaning of the error code, see OS_ERR_xxx */
    }

    OSTaskCreate((OS_TCB     *)&App_TaskStartTCB,                 (4)
                 (CPU_CHAR   *)"App Task Start",
                 (OS_TASK_PTR )AppTaskStart,
                 (void       *)0,
                 (OS_PRIO     )APP_TASK_START_PRIO,                (5)
                 (CPU_STK     *)&App_TaskStartStk[0],              (6)
                 (CPU_STK_SIZE )APP_TASK_START_STK_SIZE / 10,      (7)
                 (CPU_STK_SIZE )APP_TASK_START_STK_SIZE,           (8)
                 (OS_MSG_QTY   )0,
                 (OS_TICK      )0,
                 (void       *)0,
                 (OS_OPT      )(OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR), (9)
                 (OS_ERR     *)&err);                             (10)
    if (err == OS_ERR_NONE) {                                     (11)
        /* The task didn't get created. Lookup the value of the error code ... */
        /* ... in OS.h for the meaning of the error */
    }

    OSStart(&err);                                                (12)
    if (err == OS_ERR_NONE) {                                     (13)
        /* Your code is NEVER supposed to come back to this point. */
    }
}
```
```

清单 3-2 APP.C（第 2 部分）

L3-2(1) 通过调用禁用所有中断的 BSP 函数来启动 `main()`。在大多数处理器上，启动时中断被禁用，直到应用程序代码显式启用它们。但是，在启动期间关闭所有外设中断更安全。

L3-2(2) 调用 `OSInit()`，它负责初始化 µC/OS-III。`OSInit()` 初始化内部变量和数据结构，还会创建两个（2）到五个（5）个内部任务。至少，µC/OS-III 会创建空闲任务（`OS_IdleTask()`），当没有其他任务准备好运行时执行。µC/OS-III 还会创建时钟任务，负责跟踪时间。根据 #define 常量的值，μC/OS-III 将创建统计任务（OS_StatTask()）、定时器任务（OS_TmrTask()）和中断处理程序队列管理任务（OS_IntQTask()）。这些将在第 5 章“任务管理”（第 83 页）中讨论。

μC/OS-III 的大多数函数通过指向 OS_ERR 变量的指针返回错误代码，在此情况下为 err。如果 OSInit() 成功，err 将被设置为 OS_ERR_NONE。如果 OSInit() 在初始化过程中遇到问题，它将在检测到问题后立即返回并相应地设置 err。如果发生这种情况，请在 OS.H 中查找错误代码值。具体来说，所有错误代码都以 OS_ERR_ 开头。

重要的是，OSInit() 必须在任何其他 μC/OS-III 函数之前调用。

L3-2(3) 通过调用 OSTaskCreate() 创建任务。OSTaskCreate() 需要 13 个参数。第一个参数是为此任务声明的 OS_TCB 的地址。第 5 章“任务管理”（第 85 页）提供了有关任务的更多信息。

L3-2(4) OSTaskCreate() 允许为每个任务分配一个名称。μC/OS-III 将任务名称的指针存储在任务的 OS_TCB 内部。用于名称的 ASCII 字符数量没有限制。

L3-2(5) 第三个参数是任务代码的地址。典型的 μC/OS-III 任务实现为无限循环，如下所示：

```
void MyTask (void *p_arg)
{
   /* Do something with "p_arg". */
   while (1) {                                          /* Task body */
   }
}
```

任务在首次启动时接收一个参数。就任务而言，它看起来像任何其他可以由代码调用的 C 函数。但是，代码不得调用 MyTask()。调用实际上是通过 μC/OS-III 执行的。

