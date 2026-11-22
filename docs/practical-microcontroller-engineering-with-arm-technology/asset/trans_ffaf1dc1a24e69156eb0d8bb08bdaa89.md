

```c
//------------------------------------------------------------------------------
// SDPWMpulse.c - Main Application File - PWM Pulse Measurement (TIMER3A - T3CCP0)
//------------------------------------------------------------------------------
#include "SDPWMpulse_sc.h"
int main(void)
{
    uint32_t RCC_Period[1];
    RCC = (SYSCTL_RCC_XTAL_16MHZ|SYSCTL_RCC_PWRDN|SYSCTL_RCC_BYPASS|SYSCTL_SYSDIV_1);
    SysCtlClockSet(RCC);
    SysCtlPeripheralEnable(SYSCTL_PERIPH_TIMER3);    // enable clock to Timer3
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOB);     // enable clock to GPIOB & GPIOCF
    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOF);
    GPIOPinTypeGPIOOutput(GPIO_PORTF_BASE, GPIO_PIN_2 |GPIO_PIN_3); // PF2 and PF3 as output pins
    GPIOPinTypeTimer(GPIO_PORTB_BASE, GPIO_PIN_0);   // set PB0 as alternation to Timer3A
    GPIOPinConfigure(GPIO_PB0_T3CCP0);
    TimerConfigure(TIMER3_BASE, (TIMER_CFG_SPLIT_PAIR|TIMER_CFG_A_CAP_TIME));
    TimerControlEvent(TIMER3_BASE, TIMER_A, TIMER_EVENT_BOTH_EDGES);
    TimerLoadSet(TIMER3_BASE, TIMER_A, 65535);
    TimerPrescaleSet(TIMER3_BASE, TIMER_A, 255);
    TimerRegisterInterrupt(TIMER3_BASE, TIMER_A, TIMER3A_Handler);
    IntEnable(INT_TIMER3A);
    TimerIntEnable(TIMER3_BASE, TIMER_CAPA_EVENT);
    TimerEnable(TIMER3_BASE, TIMER_A);
    while(!IntFlag);    // wait for the period to be collected
    Period[0] = period & 0xFFFFF;    // collect pulse value (24-bit)
    while(1);
}
void TIMER3A_Handler(void)
{
    TimerIntClear(TIMER3_BASE, TIMER_CAPA_EVENT);    // clear Timer3A capture mode interrupt
    GPIOPinWrite(GPIO_PORTF_BASE, GPIO_PIN_2 | 0x4);    // turn on PF2 LED for each detected edge
    GPIOPinWrite(GPIO_PORTF_BASE, GPIO_PIN_2, 0x4);
    if(count == 1)
    {
        edgeCount = TimerValueGet(TIMER3_BASE, TIMER_A);    // 1st edge detected, save the 1st count
    }
    else
    {
        period = edgeCount - TimerValueGet(TIMER3_BASE, TIMER_A);    // 2nd edge detected, get period
        period &= 0xFFFFFF;    // 24 bit, no 25.6 us resolution (1s)
        GPIOPinWrite(GPIO_PORTF_BASE, GPIO_PIN_2, 0x4);    // set PF2 LED indicates the program is done
        IntFlag = false;    // release the while() loop in the main() program
    }
}
```

图 9.19. 项目 SDPWMpulse 的完整代码。

当看门狗定时器开始其监控工作时，其递减计数功能和中断机制被启用。看门狗模块在其递减计数期间监控和检查处理器的工作状态。如果在整个递减计数期间未采取任何 CPU 操作且计数器保持为 0，则可以生成看门狗超时中断（普通中断或 NMI），以警告 MCU 系统恢复正常操作。但是，如果在第一个超时中断被清除之前第二个超时到来，则将执行复位功能，以从任何可能的错误重新启动 MCU 的操作。

TC4C123GH6PM MCU 系统提供了两个看门狗定时器模块：看门狗定时器 0 (WDT0) 和看门狗定时器 1 (WDT1)。这两个模块完全相同，仅驱动这两个模块所使用的时钟源不同。WDT0 由系统时钟驱动，而 WDT1 由 PIOSC 驱动。

每个看门狗定时器模块由一个 32 位递减计数器、一个可编程加载寄存器、中断生成逻辑和一个锁定寄存器组成。一旦看门狗定时器配置完成，可以写入锁定寄存器以防止定时器配置被意外更改。

## 9.3.1 看门狗定时器架构和功能框图

图 9.20 显示了看门狗定时器模块的功能框图。每个模块具有相同的架构和功能框图。

如前所述，看门狗定时器的核心是一个 32 位递减计数器，可以通过 WDTLOAD 寄存器加载一个起始值。在工作过程中，计数器从该起始值开始执行递减计数，直到达到 0。当发生超时时，根据由 WDTIM1S 寄存器确定的看门狗定时器中断机制设置，可以通过设置 WDTIRIS 寄存器生成标准中断或 NMI。处理和处理完该中断后，可以通过向 WDTICR 寄存器写入 1 来清除中断。所有配置和操作均由 WDTCTL 寄存器控制，看门狗计数器的当前值可以从 WDTVALUE 寄存器读取。

![](img/29c1e26d256d271a32813b5132218e81_767_0.png)

| WDTPCellID0 | WDTPeriphID0 | WDTPeriphID4 |
|---|---|---|
| WDTPCellID1 | WDTPeriphID1 | WDTPeriphID5 |
| WDTPCellID2 | WDTPeriphID2 | WDTPeriphID6 |
| WDTPCellID3 | WDTPeriphID3 | WDTPeriphID7 |
| WDTPCellID4 | WDTPeriphID4 | |

图 9.20. 看门狗模块的功能框图。（经德州仪器公司授权转载。）

## 9.3.2 看门狗定时器操作序列和定时访问

每个看门狗模块按以下顺序执行监控操作：

1. 将 WDTCTL 寄存器中的 INTEN 位置位，以启用看门狗、启用中断并锁定控制寄存器。
2. 将所需的起始值或要监控处理器的时间段加载到 WDTLOAD 寄存器中。
3. 由于 WDT1 模块使用独立时钟源，其寄存器在访问之间必须插入定时间隔进行写入。软件必须保证在 WDT1 寄存器之间连续写入或写入后紧接着读取时插入此延迟。WDT1 的 WDTCTL 寄存器中的 WRC 指示所需的定时间隔是否已过去。该位在写入操作时清零，并在写入完成后置位为 1，指示软件可以开始另一次写入或读取。软件在访问另一个寄存器之前应检查 WDTCTL 中的 WRC = 1。请注意，WDT0 没有此限制，因为它运行在系统时钟上。
4. 可以通过向 WDTLOCK 寄存器写入任意值来完全锁定看门狗定时器模块。要解锁看门狗定时器，请向该寄存器写入值 0x1ACCE551。
5. 如果第一次发生超时且 WDTCTL 寄存器中的 INTTYPE 位清零为 0，则会发生标准看门狗超时中断。但是，如果 WDTCTL 寄存器中的 INTTYPE 位置位为 1，则会发生 NMI。NMI 中断仍被视为标准中断，但必须在 NMI 处理程序中清除。
6. 第一次超时后，看门狗重新加载起始值并继续下一个计数周期。在递减计数过程中，可以将新的起始值加载到 WDTLOAD 寄存器中，计数器将立即基于该新值开始计数。
7. 如果第一次超时发生后，超时中断（无论是标准中断还是 NMI）未被清除，则第二次超时再次到来。如果 WDTCTL 寄存器中的 RESEN 位置位为 1，则会生成复位功能，整个 MCU 系统将被复位以重新启动其操作。

与其他外围设备不同，看门狗定时器模块没有将 GPIO 端口和引脚用作备用功能。

## 9.3.3 看门狗定时器寄存器

由于简单性，每个看门狗定时器模块使用的寄存器可分为两组：控制和内容寄存器组以及中断处理组。首先让我们来看看控制和内容组寄存器。

### 9.3.3.1 看门狗模块控制和内容寄存器

此组包含五个寄存器：

- 看门狗定时器控制寄存器 (WDTCTL)
- 看门狗定时器加载寄存器 (WDTLOAD)
- 看门狗定时器值寄存器 (WDTVALUE)

![](img/29c1e26d256d271a32813b5132218e81_769_0.png)

图 9.21. WDTCTL 寄存器的位配置。

- 看门狗定时器锁定寄存器 (WDLOCK)
- 看门狗定时器测试寄存器 (WDTEST)

让我们逐个详细了解这些寄存器。

### 9.3.3.1.1 看门狗定时器控制寄存器 (WDTCTL)

该寄存器的位配置如图 9.21 所示。该寄存器的位字段和功能如表 9.12 所示。

需要注意的是，WRC 位是只读位，向该位写入任何值都不会影响该位的值。该位专门为 WDT1 模块设计。在访问该模块之前，必须检查该位的值，确保其值为 1，这意味着前一次写入/读取操作已完成，现在可以进行下一次访问。

### 9.3.3.1.2 看门狗定时器加载寄存器 (WDTLOAD)

这是一个 32 位寄存器，用于存储看门狗定时器计数器的起始值。写入该寄存器时，该值会立即加载，计数器将从该值重新开始递减计数。如果该寄存器加载为 0x00000000，则会立即生成相关中断（标准中断或 NMI）。

### 9.3.3.1.3 看门狗定时器值寄存器 (WDTVALUE)

这是一个 32 位寄存器，用于存储看门狗定时器计数器的当前计数值。这是一个只读寄存器，没有任何写入功能。

### 9.3.3.1.4 看门狗定时器锁定寄存器 (WDTLOCK)

这是一个 32 位寄存器，用于锁定除 WDTEST 寄存器外的所有看门狗寄存器。

表 9.12. WDTCTL 寄存器的位值及其功能。

| Bit | Name | Reset | Function |
|---|---|---|---|
| 31 | WRC (只读) | 0x1 | 写入完成：<br>0: WDT1 的写入访问尚未完成。<br>1: WDT1 的写入访问已完成，WDT1 寄存器可以读取或写入。 |
| 30:3 | 保留 | 0x000 | 保留。 |
| 2 | INTTYPE (R/W) | 0x0 | 看门狗中断类型：<br>0: 标准中断；1: 不可屏蔽中断 (NMI) |
| 1 | RESEN (R/W) | 0x0 | 看门狗复位使能：<br>0: 复位禁用；1: 复位使能。 |
| 0 | INTEN (R/W) | 0x0 | 看门狗中断使能：<br>0: 中断禁用。如果设置了该位，只能通过硬件复位或通过在看门狗定时器软件复位 (SWDR) 寄存器中设置相应位来发起的软件复位来清除。<br>1: 中断事件使能。一旦使能，所有写入均被忽略。设置该位还会启用看门狗定时器。 |

