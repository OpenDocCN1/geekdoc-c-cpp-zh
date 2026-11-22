

| 向量地址 | 异常编号 | IRQ 编号 | Startup_TM4C123x 中的 ISR 名称 | 优先级寄存器的 NVIC 宏 | 优先级位 |
|---|---|---|---|---|---|
| 0x00000008 | 14 | -2 | PendSV_Handler | NVIC_SYS_PRI3_R | 23-21 |
| 0x0000000C | 15 | -1 | SysTick_Handler | NVIC_SYS_PRI3_R | 31-29 |
| 0x00000040 | 16 | 0 | GPIOA_Handler | NVIC_PRI0_R | 7-5 |
| 0x00000044 | 17 | 1 | GPIOB_Handler | NVIC_PRI0_R | 15-13 |
| 0x00000048 | 18 | 2 | GPIOC_Handler | NVIC_PRI0_R | 23-21 |
| 0x0000004C | 19 | 3 | GPIOD_Handler | NVIC_PRI0_R | 31-29 |
| 0x00000050 | 20 | 4 | GPIOE_Handler | NVIC_PRI1_R | 7-5 |
| 0x00000054 | 21 | 5 | UART0_Handler | NVIC_PRI1_R | 15-13 |
| 0x00000058 | 22 | 6 | UART1_Handler | NVIC_PRI1_R | 23-21 |
| 0x0000005C | 23 | 7 | SSI0_Handler | NVIC_PRI1_R | 31-29 |
| 0x00000060 | 24 | 8 | I2C0_Handler | NVIC_PRI2_R | 7-5 |
| 0x00000064 | 25 | 9 | PWM0_Fault_Handler | NVIC_PRI2_R | 15-13 |
| 0x00000068 | 26 | 10 | PWM0_0_Handler | NVIC_PRI2_R | 23-21 |
| 0x0000006C | 27 | 11 | PWM0_1_Handler | NVIC_PRI2_R | 31-29 |
| 0x00000070 | 28 | 12 | PWM0_2_Handler | NVIC_PRI3_R | 7-5 |
| 0x00000074 | 29 | 13 | QEI0_Handler | NVIC_PRI3_R | 15-13 |
| 0x00000078 | 30 | 14 | ADC0Seq0_Handler | NVIC_PRI3_R | 23-21 |
| 0x0000007C | 31 | 15 | ADC0Seq1_Handler | NVIC_PRI3_R | 31-29 |
| 0x00000080 | 32 | 16 | ADC0Seq2_Handler | NVIC_PRI4_R | 7-5 |
| 0x00000084 | 33 | 17 | ADC0Seq3_Handler | NVIC_PRI4_R | 15-13 |
| 0x00000088 | 34 | 18 | WDT0_Handler | NVIC_PRI4_R | 23-21 |
| 0x0000008C | 35 | 19 | TIMER0A_Handler | NVIC_PRI4_R | 31-29 |
| 0x00000090 | 36 | 20 | TIMER0B_Handler | NVIC_PRI5_R | 7-5 |
| 0x00000094 | 37 | 21 | TIMER1A_Handler | NVIC_PRI5_R | 15-13 |
| 0x00000098 | 38 | 22 | TIMER1B_Handler | NVIC_PRI5_R | 23-21 |
| 0x0000009C | 39 | 23 | TIMER2A_Handler | NVIC_PRI5_R | 31-29 |
| 0x000000A0 | 40 | 24 | TIMER2B_Handler | NVIC_PRI6_R | 7-5 |
| 0x000000A4 | 41 | 25 | COMP0_Handler | NVIC_PRI6_R | 15-13 |
| 0x000000A8 | 42 | 26 | COMP1_Handler | NVIC_PRI6_R | 23-21 |
| 0x000000AC | 43 | 27 | COMP2_Handler | NVIC_PRI6_R | 31-29 |
| 0x000000B0 | 44 | 28 | SYSCTL_Handler | NVIC_PRI7_R | 7-5 |
| 0x000000B4 | 45 | 29 | FLASH_Handler | NVIC_PRI7_R | 15-13 |
| 0x000000B8 | 46 | 30 | GPIOF_Handler | NVIC_PRI7_R | 23-21 |
| 0x000000BC | 47 | 31 | GPIOG_Handler | NVIC_PRI7_R | 31-29 |
| 0x000000C0 | 48 | 32 | GPIOH_Handler | NVIC_PRI8_R | 7-5 |
| 0x000000C4 | 49 | 33 | UART2_Handler | NVIC_PRI8_R | 15-13 |
| 0x000000C8 | 50 | 34 | SSI1_Handler | NVIC_PRI8_R | 23-21 |
| 0x000000CC | 51 | 35 | TIMER3A_Handler | NVIC_PRI8_R | 31-29 |
| 0x000000D0 | 52 | 36 | TIMER3B_Handler | NVIC_PRI9_R | 7-5 |
| 0x000000D4 | 53 | 37 | I2C1_Handler | NVIC_PRI9_R | 15-13 |
| 0x000000D8 | 54 | 38 | QEI1_Handler | NVIC_PRI9_R | 23-21 |
| 0x000000DC | 55 | 39 | CAN0_Handler | NVIC_PRI9_R | 31-29 |
| 0x000000E0 | 56 | 40 | CAN1_Handler | NVIC_PRI10_R | 7-5 |
| 0x000000E4 | 57 | 41 | CAN2_Handler | NVIC_PRI10_R | 15-13 |
| 0x000000E8 | 58 | 42 | 0 (Reserved) | NVIC_PRI10_R | 23-21 |
| 0x000000EC | 59 | 43 | HIB_Handler | NVIC_PRI10_R | 31-29 |
| 0x000000F0 | 60 | 44 | USB0_Handler | NVIC_PRI11_R | 7-5 |
| 0x000000F4 | 61 | 45 | PWM0_3_Handler | NVIC_PRI11_R | 15-13 |
| 0x000000F8 | 62 | 46 | UDMA_Handler | NVIC_PRI11_R | 23-21 |
| 0x000000FC | 63 | 47 | UDMAERR_Handler | NVIC_PRI11_R | 31-29 |

## 表 5.11. 优先级位域及相关中断优先级分组。

| PRI 寄存器位域 | 中断源 | 优先级寄存器宏 |
| :--- | :--- | :--- |
| 位 31:29 | Interrupt[IRQ] = Interrupt[4n + 3] | |
| 位 23:21 | Interrupt[IRQ] = Interrupt[4n + 2] | NVIC_PRI0n_R |
| 位 15:13 | Interrupt[IRQ] = Interrupt[4n + 1] | NVIC_IP[4n] ~ NVIC_IP[4n + 3] |
| 位 7:5 | Interrupt[IRQ] = Interrupt[4n] | |

TivaWare™ 软件系统，但 NVIC->IP[] 由 CMSIS Core 系统定义。图 5.11 显示了 TM4C123GH6PM MCU 系统中每个不同外设使用的一些最常用的 NVIC 优先级寄存器和位域。

实际上，表 5.10、5.11 和 5.12 可以共同使用，以清晰了解外设设备、其中断名称、其中断向量、其中断处理程序以及相关的优先级寄存器和位域。

例如，ADC2_Handler 对应表 5.10 中的模数转换器 2 外设，该外设的 IRQ 编号为 16。从表 5.11 可以发现，为了使等式 Interrupt[4n] = 16 成立，优先级寄存器的组号 n 等于 4。因此相应的优先级寄存器应为 NVIC_PRI4_R，它可以配置 4n ~ 4n + 3 个外设的优先级，这些外设的 IRQ 编号范围为 4 × 4 ~ 4 × 4 + 3 = 16 ~ 19。从表 5.10 可以发现，IRQ 编号为 16~19 的外设分别是：ADC2_Handler、ADC3_Handler、WDT0_Handler 和 TIMER0A_Handler。查看表 5.12，位于第 5 行的优先级寄存器 NVIC_PRI4_R 可以精确处理这四个外设在 4 个段中的优先级：位 7~5、位 15~13、位 23~21 和 位 31~29。

## 表 5.12. TM4C123GH6PM NVIC 中最常用的优先级寄存器。

| 优先级寄存器 | 优先级位 | | | | 地址 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| | 31~29 | 23~21 | 15~13 | 7~5 | |
| NVIC_PRI0_R | GPIO 端口 D | GPIO 端口 C | GPIO 端口 A | | 0xE000E400 |
| NVIC_PRI1_R | SSI0, RX/TX | UART0, 端口 TX | UART0 端口 B | GPIO 端口 E | 0xE000E404 |
| NVIC_PRI2_R | PWM 发生器 0 | PWM 发生器 0 | PWM 故障 | I2C0 | 0xE000E408 |
| NVIC_PRI3_R | ADC 序列 0 | ADC 序列 0 | 正交编码器 | PWM 发生器 2 | 0xE000E40C |
| NVIC_PRI4_R | 定时器 0A | 看门狗 | ADC 序列 3 | ADC 序列 2 | 0xE000E410 |
| NVIC_PRI5_R | 定时器 2A | 定时器 1B | 定时器 1A | 定时器 0B | 0xE000E414 |
| NVIC_PRI6_R | 比较器 2 | 比较器 1 | 比较器 0 | 定时器 2B | 0xE000E418 |
| NVIC_PRI7_R | GPIO 端口 G | GPIO 端口 F | 闪存控制 | 系统控制 | 0xE000E41C |
| NVIC_PRI8_R | 定时器 3A | SSI1, RX/TX | UART2, RX/TX | GPIO 端口 H | 0xE000E420 |
| NVIC_PRI9_R | CAN0 | 正交编码器 1 | I2C1 | 定时器 3B | 0xE000E424 |
| NVIC_PRI10_R | 休眠 | 以太网 | CAN0 | CAN1 | 0xE000E428 |
| NVIC_PRI11_R | uDMA 错误 | uDMA 软件传输 | PWM 发生器 3 | USB0 | 0xE000E42C |
| NVIC_SYS_PRI3_R | SysTick | PendSV | — | 调试 | 0xE000ED20 |

由于每个段仅使用高 3 位，组 0 优先级寄存器 NVIC_PRI0_R 的可用优先级为：

- 0x00, 0x20, 0x40, 0x60, 0x80, 0xA0, 0xC0 和 0xE0 用于段 1（GPIO 端口 A）。
- 0x00000, 0x20000, 0x40000, 0x60000, 0x80000, 0xA0000, 0xC0000 和 0xE0000 用于段 2（GPIO 端口 B）。
- 0x0000000, 0x200000, 0x400000, 0x600000, 0x800000, 0xA00000, 0xC00000 和 0xE00000 用于段 3（GPIO 端口 C）。
- 0x00000000, 0x20000000, 0x40000000, 0x60000000, 0x80000000, 0xA0000000, 0xC0000000 和 0xE0000000 用于段 4（GPIO 端口 D）。

在编程过程中，用户可以直接在程序中使用为所有优先级寄存器 NVIC_PRI0_R~NVIC_PRI34_R 定义的各种宏来访问它们，以对选定的外设执行优先级配置。

## 5.3.2.2 NVIC 中断使能寄存器

所有 NVIC 寄存器都可以从特权模式下完全访问，但可以通过启用配置和控制 (CFGCTRL) 寄存器，在未特权模式下挂起中断。任何其他未特权模式访问可能会导致总线故障。

在 TM4C123GH6PM MCU 系统中，NVIC 提供五个中断使能寄存器，EN0~EN4。这些寄存器的符号定义或宏为 NVIC_EN0_R~NVIC_EN4_R。

这五个使能寄存器均为 32 位寄存器。除了 EN4 外，所有其他使能寄存器均使用全长 32 位来启用相关外设。这些寄存器 EN0~EN4 使用单个位或逐位来启用相关外设，其功能如下：

- NVIC_EN0_R: 为 IRQ 编号为 0~31 的 32 个外设提供 32 位逐位使能控制能力（有关 IRQ 编号，请参见表 5.10）。这意味着位 0 控制 IRQ 编号为 0 的外设（GPIO 端口 A），位 1 控制 IRQ 编号为 1 的外设（GPIO 端口 B），位 31 控制 IRQ 编号为 31 的外设（GPIO 端口 G）。
- NVIC_EN1_R: 为 IRQ 编号为 32~63 的 32 个外设提供 32 位逐位使能控制能力。
- NVIC_EN2_R: 为 IRQ 编号为 64~95 的 32 个外设提供 32 位逐位使能控制能力。
- NVIC_EN3_R: 为 IRQ 编号为 96~127 的 32 个外设提供 32 位逐位使能控制能力。
- NVIC_EN4_R: 为 IRQ 编号为 128~138 的 10 个外设提供 11 位逐位使能控制能力。

这些寄存器仅用于通过向相关位写入 1 来设置相关外设的使能。向任何位写入 0 均无效。要禁用任何外设，需要使用 NVIC 清除使能寄存器 NVIC_DIS0_R 至 NVIC_DIS4_R 中的相应位。

使能寄存器上的每个位用于启用一个外设，位号等于要启用的外设的 IRQ 编号。例如，要启用

