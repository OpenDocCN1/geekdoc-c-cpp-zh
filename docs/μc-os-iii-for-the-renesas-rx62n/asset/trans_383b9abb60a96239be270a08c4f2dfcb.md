

- OS_ERR_TMR_INVALID: 当 p_tmr 参数传递 NULL 指针时。
- OS_ERR_TMR_INVALID_OPT: 如果用户未指定有效选项。
- OS_ERR_TMR_INVALID_STATE: 定时器处于无效状态。
- OS_ERR_TMR_ISR: 如果从 ISR 中调用此函数。
- OS_ERR_TMR_NO_CALLBACK: 如果定时器缺少回调函数。应在创建定时器时指定。
- OS_ERR_TMR_STOPPED: 如果定时器当前已停止。

### RETURNED VALUES

- DEF_TRUE: 如果定时器已停止（即使它已经处于停止状态）。
- DEF_FALSE: 如果发生错误。

### NOTES/WARNINGS

- 检查返回的错误代码，以确保此函数的结果有效。
- 不要从 ISR 中调用此函数。
- 如果定时器已经停止，则不会调用回调函数。

### EXAMPLE

```
OS_TMR  CloseDoorTmr;

void Task (void *p_arg)
{
    OS_ERR  err;

    (void)&p_arg;

    while (DEF_ON) {
        OSTmrStop(&CloseDoorTmr,
                 OS_OPT_OPT_CALLBACK,
                 (void *)0,
                 &err);
        /* Check "err" */
    }
}
```

## A-93 OSVersion()

```
CPU_INT16U OSVersion (OS_ERR *p_err);
```

| 文件 | 调用来源 | 代码启用者 |
|---|---|---|
| os_core.c | 任务或 ISR | N/A |

OSVersion() 获取 µC/OS-III 的当前版本。

### ARGUMENTS

p_err 是指向包含此函数返回的错误代码的变量的指针。
目前，OSVersion() 始终返回：

OS_ERR_NONE

### RETURNED VALUE

版本以 x.yy 乘以 10000 返回。例如，v3.00.00 将作为 30000 返回。

### NOTES/WARNINGS

无

### EXAMPLE

```
void TaskX(void *p_arg)
{
    CPU_INT16U os_version;
    OS_ERR err;

    while (DEF_ON) {
        ;
        os_version = OSVersion(&err); /* Obtain uC/OS-III's version */
        /* Check "err" */
        ;
    }
}
```

## Appendix A

图 B-1 中突出显示的三个 (3) 个文件用于配置 µC/OS-III：OS_CFG.H、OS_TYPE.H 和 OS_CFG_APP.H。

表 B-1 显示了这些文件通常在您的计算机上的位置。

| 文件 | 目录 |
| :--- | :--- |
| OS_CFG.H | \Micrium\Software\uCOS-III\Cfg\Template |
| OS_CFG_APP.H | \Micrium\Software\uCOS-III\Cfg\Template |
| OS_TYPE.H | \Micrium\Software\uCOS-III\Source |

表 B-1 配置文件和目录

- µC/OS-III 配置
  - (1) OS_CFG.H
  - (3) OS_CFG_APP.H

- 应用程序代码
  - APP.C
  - APP.H

- µC/OS-III
  - CPU 无关
  - (2) OS_CFG_APP.C
  - OS_TYPE.H
  - OS_CFG.C
  - OS_DBG.C
  - OS_FLAGS.C
  - OS_MEM.C
  - OS_MUTEX.C
  - OS_MSG.C
  - OS_MUTEX.C
  - OS_PEND_MULTI.C
  - OS_PRIO.C
  - OS_Q.C
  - OS_SEM.C
  - OS_STAT.C
  - OS_TASK.C
  - OS_TICK.C
  - OS_TIME.C
  - OS_TMR.C
  - OS.H

- µC/LIB
  - 库
  - LIB_ASCII.C
  - LIB_ASCII.H
  - LIB_DEF.H
  - LIB_MATH.C
  - LIB_MATH.H
  - LIB_MEM_A.ASM
  - LIB_MEM.C
  - LIB_MEMA.H
  - LIB_STR.C
  - LIB_STR.H

- µC/OS-III
  - CPU 特定
  - OS_CPU.H
  - OS_CPU_A.ASM
  - OS_CPU_C.C

- µC/CPU
  - CPU 特定
  - CPU.H
  - CPU_A.ASM
  - CPU_CORE.C

- BSP
  - 板级支持包
  - BSP.C
  - BSP.H

- CPU
  - *.C
  - *.H

软件/固件

硬件

### CPU

### 定时器

### 中断控制器

### FB-1(1) µC/OS-III 功能 (OS_CFG.H):

OS_CFG.H 用于确定应用程序（即产品）所需的 µC/OS-III 功能。具体来说，此文件允许用户确定是否要包含信号量、互斥量、事件标志、运行时参数检查等。如果以可链接目标文件形式提供 µC/OS-III，则可用功能预先确定。

如果使用预编译的 µC/OS-III 库，请确保使用构建该库时所用的相同 OS_CFG.H 文件，以便所有数据类型正确匹配。

### FB-1(2) µC/OS-III 数据类型 (OS_TYPE.H):

OS_TYPE.H 建立构建应用程序时使用的 µC/OS-III 特定数据类型。它指定用于表示任务优先级的变量大小、信号量计数的大小等。此文件包含 µC/OS-III 的推荐数据类型，但可以更改这些类型以更好地利用 CPU 的原生字大小。例如，在某些 32 位 CPU 上，为性能考虑，将布尔变量声明为 32 位值更好，尽管 8 位数量更节省空间（假设性能比占用空间更重要）。

移植开发人员通常做出这些决策，因为更改文件内容需要深入了解 CPU，最重要的是，数据大小如何影响 µC/OS-III。

如果使用预编译的 µC/OS-III 库，请确保使用构建该库时所用的相同 OS_TYPE.H 文件，以便所有数据类型正确匹配。

### FB-1(3) µC/OS-III 堆栈、池和其他数据大小 (OS_CFG_APP.H):

即使以可链接目标文件形式提供 µC/OS-III，也可以通过 OS_CFG_APP.H 中的 #define 常量在应用程序级别配置 µC/OS-III。这些 #define 允许用户指定所有 µC/OS-III 内部任务的堆栈大小：空闲任务、统计任务、时钟任务、定时器任务和 ISR 处理程序任务。

OS_CFG_APP.H 还允许用户指定任务优先级（空闲任务除外，因为它始终是最低优先级）、时钟速率、时钟轮大小、定时器轮大小等。

您可以简单地将 OS_CFG_APP.H 复制到项目目录并修改此文件的内容以适应应用程序。修改后，只需重新编译 OS_CFG_APP.C，并将编译器生成的目标文件与其余 µC/OS-III 应用程序链接即可。OS_CFG_APP.C 将 OS_CFG_APP.H 中定义的 #define 常量“映射”到 µC/OS-III 在初始化时使用的变量（放置在代码空间，即 ROM）中。此过程是允许以可链接目标文件形式使用 µC/OS-III 所必需的。µC/OS-III 许可证持有者将拥有 µC/OS-III 的完整源代码。

三个配置文件的内容将在以下部分中描述。

## B-1 µC/OS-III 功能 (OS_CFG.H)

编译时配置允许用户确定要启用哪些功能以及哪些功能不需要。这假设用户拥有 µC/OS-III 源代码。通过编译时配置，可以通过仅启用所需功能来减少 µC/OS-III（即其占用空间）的代码和数据大小。

编译时配置通过在应用程序预期提供的名为 OS_CFG.H 的文件中设置若干 #define 常量来实现。拥有 µC/OS-III 完整源代码时，只需将 OS_CFG.H 复制到应用程序目录并更改复制的文件以满足应用程序的要求即可。这样，OS_CFG.H 无需从头开始重新创建。

编译时配置 #define 如下按字母顺序列出，并且不一定按此顺序出现在 OS_CFG.H 中。

### OS_CFG_APP_HOOKS_EN

当设置为 1 时，此 #define 指定可以从 µC/OS-III 的钩子中调用应用程序定义的钩子。这允许应用程序代码扩展 µC/OS-III 的功能。具体来说：

| µC/OS-III 钩子 ... | 通过...调用应用程序定义的钩子 |
|---|---|
| OSIdleTaskHook() | OS_AppIdleTaskHookPtr |
| OSInitHook() | 无 |
| OSStatTaskHook() | OS_AppStatTaskHookPtr |
| OSTaskCreateHook() | OS_AppTaskCreateHookPtr |
| OSTaskDelHook() | OS_AppTaskDelHookPtr |
| OSTaskReturnHook() | OS_AppTaskReturnHookPtr |
| OSTaskSwHook() | OS_AppTaskSwHookPtr |
| OSTimeTickHook() | OS_AppTimeTickHookPtr |

应用程序钩子函数可以如下面的代码所示声明。

```
void App_OS_TaskCreateHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_TaskDelHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_TaskReturnHook (OS_CB *p_tcb)
{
    /* Your code here */
}

void App_OS_IdleTaskHook (void)
{
    /* Your code here */
}

void App_OS_StatTaskHook (void)
{
    /* Your code here */
}

void App_OS_TaskSwHook (void)
{
    /* Your code here */
}

void App_OS_TimeTickHook (void)
{
    /* Your code here */
}
```

用户还需要设置指针的值，使其指向适当的函数，如下所示。指针不必在 main() 中设置，但在调用 OSInit() 后设置它们。

