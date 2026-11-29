

**OS_CFG_APP.C** 根据 **OS_CFG_APP.H** 中的值声明变量和数组。

**OS_CORE.C** 包含 µC/OS-III 的核心功能，例如 **OSInit()** 用于初始化 µC/OS-III，**OSSched()** 用于任务级调度器，**OSIntEnter()** 用于中断级调度器，pend 列表（或等待列表）管理（参见第 10 章，“Pend 列表（或等待列表）”，第 185 页），就绪列表管理（参见第 6 章，“就绪列表”，第 131 页），等等。

**OS_DBG.C** 包含内核感知调试器或 µC/Probe 使用的常量变量声明。

**OS_FLAG.C** 包含事件标志管理的代码。有关事件标志的详细信息，请参见第 14 章，“同步”，第 259 页。

**OS_INT.C** 包含中断处理程序任务的代码，当 **OS_CFG_ISR_POST_DEFERRED_EN**（参见 **OS_CFG.H**）设置为 1 时使用。有关中断处理程序任务的详细信息，请参见第 9 章，“中断管理”，第 165 页。

**OS_MEM.C** 包含 µC/OS-III 固定大小内存管理器的代码，请参见第 17 章，“内存管理”，第 331 页。

**OS_MSG.C** 包含处理消息的代码。µC/OS-III 提供消息队列和任务特定消息队列。**OS_MSG.C** 为这两项服务提供通用代码。有关详细信息，请参见第 15 章，“消息传递”，第 297 页。

**OS_MUTEX.C** 包含管理互斥信号量的代码，请参见第 13 章，“资源管理”，第 217 页。

**OS_PEND_MULTI.C** 包含允许代码在多个信号量或消息队列上 pend 的代码。这在第 16 章，“对多个对象进行 Pend”，第 321 页中有描述。

**OS_PRIO.C** 包含管理位图表的代码，用于跟踪哪些任务准备运行，请参见第 6 章，“就绪列表”，第 131 页。如果所使用的 CPU 提供位设置、清除和测试指令以及计数前导零指令，则可以用汇编语言等效文件替换此文件以提高性能。

OS_Q.C 包含管理消息队列的代码。请参见第 15 章，“消息传递”，第 297 页。

OS_SEM.C 包含管理用于资源管理和/或同步的信号量的代码。请参见第 13 章，“资源管理”，第 217 页和第 14 章，“同步”，第 259 页。

OS_STAT.C 包含统计任务的代码，用于计算全局 CPU 使用率和每个任务的 CPU 使用率。请参见第 5 章，“任务管理”，第 83 页。

OS_TASK.C 包含使用 OSTaskCreate()、OSTaskDel()、OSTaskChangePrio() 等管理任务的代码。请参见第 5 章，“任务管理”，第 83 页。

OS_TICK.C 包含管理已自行延迟或在带超时的内核对象上 pend 的任务的代码。请参见第 5 章，“任务管理”，第 83 页。

OS_TIME.C 包含允许任务延迟自身直到某个时间到期的代码。请参见第 11 章，“时间管理”，第 191 页。

OS_TMR.C 包含管理软件定时器的代码。请参见第 12 章，“定时器管理”，第 201 页。

OS_VAR.C 包含 µC/OS-III 全局变量。这些变量由 µC/OS-III 管理，不应由应用程序代码访问。

OS.H 包含主 µC/OS-III 头文件，声明常量、宏、µC/OS-III 全局变量（仅供 µC/OS-III 使用）、函数原型等。

OS_TYPE.H 包含 µC/OS-III 数据类型的声明，这些数据类型可由为更好地利用 CPU 架构而设计的移植进行更改。在这种情况下，该文件通常会被复制到移植目录并进行修改。以可链接对象库格式提供的 µC/OS-III 提供此文件，以便用户知道每个数据类型映射到什么。请参见附录 B，“µC/OS-III 配置手册”，第 599 页。

## 2-5 µC/OS-III，CPU 特定源代码

µC/OS-III 移植开发人员提供这些文件。另请参见第 18 章，“移植 µC/OS-III”，第 343 页。

```
\Micrium
    \Software
        \uCOS-III
            \Ports
                \<architecture>
                    \<compiler>
                        \OS_CPU.H
                        \OS_CPU_A.ASM
                        \OS_CPU.C
```

- **\Micrium** 包含 Micrium 提供的所有软件组件和项目。
- **\Software** 此子目录包含所有软件组件和项目。
- **\uCOS-III** 主 µC/OS-III 目录。
- **\Ports** 将要使用的 CPU 架构的移植文件位置。
- **\<architecture>** 这是 µC/OS-III 移植到的 CPU 架构的名称。“<” 和 “>” 不是实际名称的一部分。
- **\<compiler>** 用于为移植构建代码的编译器或编译器制造商的名称。“<” 和 “>” 不是实际名称的一部分。

此目录中的文件包含 µC/OS-III 移植，有关这些文件内容的详细信息，请参见第 18 章，“移植 µC/OS-III”，第 343 页。

OS_CPU.H 包含 OS_TASK_SW() 的宏声明，以及至少以下函数的函数原型：OSCtxSw()、OSIntCtxSw() 和 OSStartHighRdy()。

OS_CPU_A.ASM 包含用于实现至少以下函数的汇编语言函数：OSCtxSw()、OSIntCtxSw() 和 OSStartHighRdy()。

OS_CPU.C 包含移植特定钩子函数的 C 代码，以及在创建任务时初始化任务堆栈帧的代码。

## 2-6 µC/CPU，CPU 特定源代码

µC/CPU 由封装常见 CPU 特定功能以及 CPU 和编译器特定数据类型的文件组成。请参见第 18 章，“移植 µC/OS-III”，第 343 页。

```
\Micrium
\Software
\uC-CPU
\CPU_CORE.C
\CPU_CORE.H
\CPU_DEF.H
\cfg\Template
\CPU_CFG.H
\<architecture>
\<compiler>
\CPU.H
\CPU_A.ASM
\CPU_C.C
```

- **\Micrium** 包含 Micrium 提供的所有软件组件和项目。
- **\Software** 此子目录包含所有软件组件和项目。

### \uC-CPU

这是主 µC/CPU 目录。

**CPU_CORE.C** 包含所有 CPU 架构通用的 C 代码。具体而言，此文件包含用于测量 CPU_CRITICAL_ENTER() 和 CPU_CRITICAL_EXIT() 宏的中断禁用时间的函数、一个模拟计数前导零指令的函数以及一些其他函数。

**CPU_CORE.H** 包含 CPU_CORE.C 中提供的函数的函数原型，以及模块用于测量中断禁用时间的变量分配。

**CPU_DEF.H** 包含 µC/CPU 模块使用的各种 #define 常量。

### \Cfg\Template

此目录包含一个配置模板文件 (CPU_CFG.H)，必须将其复制到应用程序目录以根据应用程序要求配置 µC/CPU 模块。

**CPU_CFG.H** 确定是否启用中断禁用时间测量、CPU 是否在汇编语言中实现计数前导零指令或是否将在 C 中模拟它，等等。

### <architecture>

µC/CPU 移植到的 CPU 架构的名称。“<” 和 “>” 不是实际名称的一部分。

### <compiler>

用于为 µC/CPU 移植构建代码的编译器或编译器制造商的名称。“<” 和 “>” 不是实际名称的一部分。

此目录中的文件包含 µC/CPU 移植，有关这些文件内容的详细信息，请参见第 18 章，“移植 µC/OS-III”，第 343 页。

**CPU.H** 包含类型定义，用于使 µC/OS-III 和其他模块独立于 CPU 和编译器字长。具体而言，可以找到 CPU_INT16U、CPU_INT32U、CPU_FP32 以及许多其他数据类型的声明。此文件还指定 CPU 是大端还是小端机器，定义 µC/OS-III 使用的 CPU_STK 数据类型，定义宏 OS_CRITICAL_ENTER() 和 OS_CRITICAL_EXIT()，并包含特定于 CPU 架构的函数的函数原型，等等。

CPU_A.ASM 包含用于实现禁用和启用 CPU 中断、计数前导零（如果 CPU 支持该指令）以及其他只能用汇编语言编写的 CPU 特定函数的汇编语言函数。此文件还可能包含启用缓存、设置 MPU 和 MMU 等代码。此文件中提供的函数可从 C 访问。

CPU_C.C 包含基于特定 CPU 架构但为可移植性而用 C 编写的函数的 C 代码。一般来说，如果一个函数可以用 C 编写，则应该用 C 编写，除非用汇编语言编写可以带来显著的性能优势。

## 2-7 µC/LIB，可移植库函数

µC/LIB 由旨在高度可移植且不绑定到任何特定编译器的库函数组成。这有助于 Micrium 产品的第三方认证。µC/OS-III 不使用任何 µC/LIB 函数，但是 µC/CPU 假设存在 LIB_DEF.H 以用于 DEF_YES、DEF_NO、DEF_TRUE、DEF_FALSE、DEF_ON、DEF_OFF 等定义。

```
\Micrium
\Software
\uC-LIB
\LIB_ASCII.C
\LIB_ASCII.H
\LIB_DEF.H
\LIB_MATH.C
\LIB_MATH.H
\LIB_MEM.C
\LIB_MEM.H
\LIB_STR.C
\LIB_STR.H
\Cfg\Template
\LIB_CFG.H
\Ports
\<architecture>
\<compiler>
\LIB_MEM_A.ASM
```

