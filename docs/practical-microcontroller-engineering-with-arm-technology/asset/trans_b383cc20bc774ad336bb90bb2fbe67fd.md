

| API Function | Parameters | Description |
|---|---|---|
| void PWMDeadBandEnable( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Dead, uint32_t ui32Rising, uint32_t ui32Falling) | ui32Base 是 PWM 模块的基地址。ui32Gen 是要修改的 PWM 生成器。ui32Dead 是 PWM 死区发生器。ui32Rising 是死区下降沿上升沿的宽度。ui32Falling | 启用 PWM 死区输出并设置死区延迟。为指定的 PWM 生成器设置死区，其中死区延迟以 PWM 时钟滴答数指定。注意生成器的 OUTA 信号的上升沿或下降沿。注意此函数会导致 OutA 与 OutA 耦合。 |
| void PWMDeadBandDisable( uint32_t ui32Base, uint32_t ui32Gen) | ui32Base 是 PWM 模块的基地址。ui32Gen 是要修改的 PWM 生成器。ui32Gen 是要使用的 PWM 生成器。PWM_GEN_2 或 PWM_GEN_3。 | 禁用 PWM 死区输出。此函数禁用指定 PWM 生成器的死区模式。此函数解耦 OutA 和 OutB 信号。 |
| void PWMOutputInvert( uint32_t ui32Base, uint32_t ui32OutBits, bool bInvert) | ui32Base 是 PWM 模块的基地址。ui32OutBits 是要修改的 PWM 输出。该参数必须是 PWM_OUT_0_BIT、PWM_OUT_1_BIT、PWM_OUT_2_BIT、PWM_OUT_3_BIT、PWM_OUT_4_BIT、PWM_OUT_5_BIT、PWM_OUT_6_BIT 或 PWM_OUT_7_BIT 中任意值的逻辑 OR。bInvert 决定信号是反转还是直通。 | 选择 PWM 输出的反转模式。选择所选 PWM 输出的反转模式。ui32OutBits 参数是任何 PWM_OUT_n_BIT 值的逻辑 OR。如果 bInvert 为 true，则所选输出被反转。如果 bInvert 为 false，则指定的输出按原样直通。 |
| void PWMOutputState( uint32_t ui32Base, uint32_t ui32OutBits, bool bEnable) | ui32Base 是 PWM 模块的基地址。ui32OutBits 是要修改的 PWM 输出。该参数必须是 PWM_OUT_0_BIT、PWM_OUT_1_BIT、PWM_OUT_2_BIT、PWM_OUT_3_BIT、PWM_OUT_4_BIT、PWM_OUT_5_BIT、PWM_OUT_6_BIT 或 PWM_OUT_7_BIT 中任意值的逻辑 OR。bEnable 决定信号是启用还是禁用。 | 启用或禁用 PWM 输出。启用或禁用所选的 PWM 输出。通过在 ui32OutBits 参数中设置相应位来启用输出。如果 bEnable 为 true，则所选的 PWM 输出被启用，或置于活动状态。如果 bEnable 为 false，则所选输出被禁用，或置于非活动状态。 |
| void PWMOutputUpdateMode( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32PWMOutBits, uint32_t ui32Mode) | ui32Base 是 PWM 模块的基地址。ui32Gen 是要修改的 PWM 生成器。该参数必须是 PWM_OUT_0_BIT、PWM_OUT_1_BIT、PWM_OUT_2_BIT、PWM_OUT_3_BIT、PWM_OUT_4_BIT、PWM_OUT_5_BIT、PWM_OUT_6_BIT 或 PWM_OUT_7_BIT 中任意值的逻辑 OR。ui32Mode 指定在启用或禁用 PWM 输出时使用的启用更新模式。 | 设置三种可能的更新模式之一，以启用或禁用请求的 PWM 输出。ui32Mode 参数控制通过调用 PWMOutputState() 所做的更改何时生效。PWM_OUTPUT_MODE_NO_SYNC，使更改立即生效。PWM_OUTPUT_MODE_SYNC_LOCAL，导致更改在本地 PWM 生成器的计数下次达到 0 时生效。PWM_OUTPUT_MODE_SYNC_GLOBAL，导致更改在所有 PWM 生成器的计数下次达到 0 时生效。 |

- PWMGenIntTrigDisable(): 禁用所选 PWM 生成器的中断。
- PWMIntEnable(): 启用 PWM 模块的生成器和故障中断。
- PWMIntDisable(): 禁用 PWM 模块的生成器和故障中断。

表 7.38 显示了用于控制 PWM 中断和故障的 API 函数。

API 函数 PWMGenIntRegister() 用于为指定中断注册中断处理程序或中断服务例程 (ISR)，以使响应的中断能够传送到该处理程序进行处理。该函数的第三个参数 pfnIntHandler 是中断发生时要调用的处理程序的指针或入口地址。

要启用或取消屏蔽由 PWM 生成器创建或触发的中断，应使用 API 函数 PWMGenIntTrigEnable()，通过为所选生成器设置相关位来启用相关 PWM 生成器中断的生成。

要启用与 PWM 生成器相关的任何中断以发生或被触发，必须执行 API 函数 PWMIntEnable()，以首先启用 PWM 生成器所属的相关 PWM 模块。

在相关处理程序响应并处理中断或故障后，必须执行 API 函数 PWMIntClear()，通过向中断状态寄存器的相应位写入 1 来清除已处理的中断，以便将来能够生成其他中断。

通常，与 PWM 相关的中断生成和处理过程包括以下内容：

1. 调用 PWMGenIntRegister() 函数来注册相关的中断处理程序。
2. 调用 PWMGenIntTrigEnable() 函数来启用或取消屏蔽要触发或发生的与 PWM 相关的中断。
3. 调用 PWMIntEnable() 函数来启用包含将生成中断的相关 PWM 生成器的 PWM 模块。
4. 将响应的中断传送到相关处理程序进行处理。
5. 调用 PWMIntClear() 函数来清除已处理的中断。

在上述 5 个步骤中，步骤 4 由微控制器执行。

使用 TivaWare™ 外设驱动库提供的 API 函数，通过 PWM 模块 1 生成器 2 驱动直流电机的示例项目作为实验项目 Lab7_4 保留给用户。

## 7.8 章节摘要

本章主要集中于 ARM® Cortex®-M4 并行 I/O 互连编程。本章包含三个并行 I/O 端口编程项目，它们是：

- 板载键盘接口编程项目
- 模数转换器编程项目
- PWM 控制的直流和步进电机编程项目

所有这些并行 I/O 端口编程都与 GPIO 端口密切相关，因为大多数 GPIO 端口提供多种功能来连接不同的外围设备，在

### 表 7.38. 用于控制 PWM 中断和故障的 API 函数。

| API Function | Parameters | Description |
|---|---|---|
| void PWMGenIntRegister( uint32_t ui32Base, uint32_t ui32Gen, void (*pfnHandler)(void) ) | ui32Base 是 PWM 模块的基地址。ui32Gen 是要为其注册中断处理程序的 PWM 生成器。该参数必须是 PWM_GEN_0、PWM_GEN_1、PWM_GEN_2 或 PWM_GEN_3 之一。pfnHandler 是指向 PWM 生成器中断发生时要调用的函数的指针。 | 为指定的 PWM 生成器块注册中断处理程序。当检测到指定 PWM 生成器的中断时，将调用处理程序 pfnHandler。中断控制器中的 PWM 生成器中断中断源。单个中断源和中断源可以通过 PWMIntEnable() 和 PWMGenIntTrigEnable() 启用。 |
| void PWMGenIntClear( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Ints ) | ui32Base 是 PWM 模块的基地址。ui32Gen 是要查询的 PWM 生成器。该参数必须是 PWM_GEN_0、PWM_GEN_1、PWM_GEN_2 或 PWM_GEN_3 之一。ui32Ints 指定要清除的中断。 | 清除指定 PWM 生成器块的指定中断。PWM 生成器块的指定中断已被清除。指定 PWM 生成器的中断状态寄存器。PWM_INT_CNT_ZERO、PWM_INT_CNT_LOAD、PWM_INT_TRN_CNT_AD、PWM_INT_CNT_AU、PWM_INT_CNT_BD 或 PWM_TR_CNT_0。 |
| void PWMGenIntTrigEnable( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Trig ) | ui32Base 是 PWM 模块的基地址。ui32Gen 是要启用中断和触发的 PWM 生成器。该参数必须是 PWM_GEN_0、PWM_GEN_1、PWM_GEN_2 或 PWM_GEN_3 之一。ui32Trig 指定要启用的中断和触发。 | 取消屏蔽指定 PWM 生成器块的中断和触发。PWM 生成器的指定中断和触发。ui32Trig 参数是 PWM_INT_CNT_ZERO、PWM_INT_CNT_LOAD、PWM_INT_TRN_CNT_AD、PWM_INT_CNT_AU、PWM_INT_CNT_BD、PWM_TR_CNT_0、PWM_TR_CNT_AU、PWM_TR_CNT_AD、PWM_TR_CNT_BU 或 PWM_TR_CNT_BD 的逻辑 OR。 |
| void PWMGenIntTrigDisable( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Trig ) | ui32Base 是 PWM 模块的基地址。ui32Gen 是要禁用中断和触发的 PWM 生成器。该参数必须是 PWM_GEN_0、PWM_GEN_1、PWM_GEN_2 或 PWM_GEN_3 之一。ui32Trig 指定要禁用的中断和触发。 | 禁用指定 PWM 生成器块的中断。PWM 生成器块的指定中断和触发已被禁用。ui32Trig 参数是 PWM_INT_CNT_ZERO、PWM_INT_CNT_LOAD、PWM_INT_TRN_CNT_AD、PWM_INT_CNT_AU、PWM_INT_CNT_BD、PWM_TR_CNT_0、PWM_TR_CNT_AU、PWM_TR_CNT_AD、PWM_TR_CNT_BU 或 PWM_TR_CNT_BD 的逻辑 OR。 |
| void PWMIntEnable( uint32_t ui32Base, uint32_t ui32GenFaults ) | ui32Base 是 PWM 模块的基地址。ui32GenFaults 包含要启用的中断。该参数必须是 PWM_INT_GEN_0、PWM_INT_GEN_1、PWM_INT_GEN_2、PWM_INT_GEN_3、PWM_INT_FAULT0、PWM_INT_FAULT1、PWM_INT_FAULT2 或 PWM_INT_FAULT3 中任意值的逻辑 OR。 | 启用 PWM 模块的生成器和故障中断。此函数通过为所选 PWM 模块的中断使能寄存器设置指定位来取消屏蔽指定的中断。 |
| void PWMIntDisable( uint32_t ui32Base, uint32_t ui32GenFaults ) | ui32Base 是 PWM 模块的基地址。ui32GenFaults 包含要禁用的中断。该参数必须是 PWM_INT_GEN_0、PWM_INT_GEN_1、PWM_INT_GEN_2、PWM_INT_GEN_3、PWM_INT_FAULT0、PWM_INT_FAULT1、PWM_INT_FAULT2 或 PWM_INT_FAULT3 中任意值的逻辑 OR。 | 禁用 PWM 模块的生成器和故障中断。此函数通过清除所选 PWM 模块的中断使能寄存器的指定位来屏蔽指定的中断。 |

