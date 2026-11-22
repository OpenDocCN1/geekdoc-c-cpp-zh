

### 表 4.27. 常用外设及其参数名称.

| 外设设备 | ui32Peripheral 参数 |
| :--- | :--- |
| 模数转换器0 (ADC0) | SYSCTL_PERIPH_ADC0 |
| 模数转换器1 (ADC1) | SYSCTL_PERIPH_ADC1 |
| 控制器局域网0 (CAN0) | SYSCTL_PERIPH_CAN0 |
| 控制器局域网1 (CAN1) | SYSCTL_PERIPH_CAN1 |
| 控制器局域网2 (CAN2) | SYSCTL_PERIPH_CAN2 |
| 模拟比较器0 (COMP0) | SYSCTL_PERIPH_COMP0 |
| 模拟比较器1 (COMP1) | SYSCTL_PERIPH_COMP1 |
| 模拟比较器2 (COMP2) | SYSCTL_PERIPH_COMP2 |
| 风扇控制器0 (FAN0) | SYSCTL_PERIPH_FAN0 |
| 风扇控制器1 (FAN1) | SYSCTL_PERIPH_FAN1 |
| 通用输入输出端口A (GPIOA) | SYSCTL_PERIPH_GPIOA |
| 通用输入输出端口B (GPIOB) | SYSCTL_PERIPH_GPIOB |
| 通用输入输出端口C (GPIOC) | SYSCTL_PERIPH_GPIOC |
| 通用输入输出端口D (GPIOD) | SYSCTL_PERIPH_GPIOD |
| 通用输入输出端口E (GPIOE) | SYSCTL_PERIPH_GPIOE |
| 通用输入输出端口F (GPIOF) | SYSCTL_PERIPH_GPIOF |
| I²C 控制器0 (I2C0) | SYSCTL_PERIPH_I2C0 |
| I²C 控制器1 (I2C1) | SYSCTL_PERIPH_I2C1 |
| I²C 控制器2 (I2C2) | SYSCTL_PERIPH_I2C2 |
| I²C 控制器3 (I2C3) | SYSCTL_PERIPH_I2C3 |
| I²C 控制器4 (I2C4) | SYSCTL_PERIPH_I2C4 |
| I²C 控制器5 (I2C5) | SYSCTL_PERIPH_I2C5 |
| 脉冲宽度调制器0 (PWM0) | SYSCTL_PERIPH_PWM0 |
| 脉冲宽度调制器1 (PWM1) | SYSCTL_PERIPH_PWM1 |
| 正交编码器接口0 (QEI0) | SYSCTL_PERIPH_QEI0 |
| 正交编码器接口1 (QEI1) | SYSCTL_PERIPH_QEI1 |
| 同步串行接口0 (SSI0) | SYSCTL_PERIPH_SSI0 |
| 同步串行接口1 (SSI1) | SYSCTL_PERIPH_SSI1 |
| 系统定时器0 (TIMER0) | SYSCTL_PERIPH_TIMER0 |
| 通用异步接收器/发送器0 (UART0) | SYSCTL_PERIPH_UART0 |
| 通用串行总线0 (USB0) | SYSCTL_PERIPH_USB0 |
| 看门狗定时器0 (WDT0) | SYSCTL_PERIPH_WDOG0 |
| 宽定时器0 (WTIMER0) | SYSCTL_PERIPH_WTIMER0 |

此函数的原型是

```
void SysCtlPeripheralEnable(uint32_t ui32Peripheral);
```

参数 ui32Peripheral 是要启用的外设。表 4.27 列出了一些常用外设及其可用作参数 ui32Peripheral 的符号定义或宏。

例如，要启用 GPIO PORTA，可以使用以下函数：

```
SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOA);
```

使用此函数时需要注意的一点是，在执行此函数启用外设后，大约需要五个时钟周期该外设才会被实际启用。在此期间，尝试访问该外设会导致总线故障。因此，建议在用户程序中插入一个时间延迟子程序，以等待此启用函数完成，并确保外设设备稳定并准备好被访问。

### 4.5.7.3.1.3 SysCtlPeripheralReady() API 函数

此函数用于确定特定外设是否准备好被访问。如果外设未启用、正处于复位状态，或在启用或退出复位后正在变为就绪状态，则该外设可能处于禁用状态。

```
bool SysCtlPeripheralReady(uint32_t ui32Peripheral);
```

参数 ui32Peripheral 是要测试的选定外设设备，该参数的符号定义或宏可从表 4.27 中查找。此函数返回一个布尔值。True 表示被测外设已准备好被访问，False 表示设备未就绪。

### 4.5.7.3.1.4 SysCtlDelay() API 函数

此函数用于提供一个小的时间延迟，每个循环延迟时间为 3 个时钟周期。此函数的原型是

```
void SysCtlDelay(uint32_t ui32Count);
```

参数 ui32Count 是要执行的延迟循环迭代次数。例如，如果使用 40-MHz 系统时钟（一个周期 = 0.025 µs）来延迟 500 µs，则此 ui32Count 为 500/0.025 = 20,000。使用以下行可使用此参数延迟 500 µs：

```
SysCtlDelay(20000);
```

此函数仅执行时间延迟，不返回任何值。

现在我们已经完成了关于系统控制 API 函数的讨论，并准备深入了解 GPIO API 函数。

## 4.5.7.3.2 GPIO API 函数

此库中的大多数 GPIO API 函数可以一次操作多个引脚。这些函数中的参数 ucPins 用于指定受影响的引脚；仅受影响的是该参数中相关已置位位对应的引脚。每个位与每个端口上的相应引脚之间存在一对一关系，其中位 0 是引脚 0，位 1 是引脚 1，依此类推。例如，如果 ucPins 为 0x09 (00001001B)，则仅引脚 0 和 3 受该函数影响。

此操作模式对 GPIOPinRead() 和 GPIOPinWrite() 函数最为有用。GPIOPinRead() 仅返回由掩码位或 ucPins 参数指示的请求引脚的值，其他引脚值被屏蔽，而 GPIOPinWrite() 仅同时影响请求的引脚。GPIO 引脚状态的这种数据掩码在硬件中发生。

有些函数只能操作单个引脚。对于具有参数 ucPin 的函数，执行函数仅影响单个引脚。在这种情况下，ucPin 的值指定引脚编号，范围为 0 到 7。

![](img/29c1e26d256d271a32813b5132218e81_266_0.png)

图 4.34. 使用掩码字节进行数据读写的示例。（经德州仪器公司许可转载。）

GPIO 库提供了大约 49 个 API 函数，这些函数用于控制 TM4C123GH6PM MCU 系统中所有与 GPIO 相关的外设。我们将选择一些函数作为示例，说明如何通过这些函数创建示例应用程序以访问 GPIO 端口 F 并控制一个 LED。

### 4.5.7.3.2.1 GPIOPinRead() 和 GPIOPinWrite() 函数

为了使用 GPIOPinRead() 和 GPIOPinWrite() 函数对任何端口的 GPIO 数据寄存器执行读取或写入操作，必须为此读取或写入函数提供一个掩码字节。掩码中源自地址总线位 [9:2] 的相应位必须置位，以使选定位能够被读出或写入。否则，写入时位值保持不变，或读取时返回的位值为零。图 4.34 显示了使用此掩码字节执行读取和写入操作及其结果的示例。

图 4.34a 显示了写入操作，图 4.34b 显示了读取操作。

在写入操作（图 4.34a）中，掩码字节为 0x098 = 000010011000B。但是，掩码必须是一个字节（8 位）；因此，仅使用此 12 位掩码数据上的位 2~9 来生成掩码字节 001001101B = 0x26。将此掩码应用于向数据寄存器写入 0xEB 时，仅掩码字节中置位为 1 的位 1、2 和 5 在写入数据 0xEB 中被选中并写入数据寄存器。数据寄存器中的所有其他位保持不变，并用字母 u 表示。

在读取操作（图 4.34b）中，数据寄存器中的数据值为 101111101B = 0xBE，该值应被读出并返回。但是，应用于此读取的掩码数据为 0x0C4，但在转换为掩码字节后，它变为 00110001B = 0x31，因为我们只需要此掩码数据的位 2~9（或地址位 2~9）。因此，仅读出数据寄存器内容 0xBE 中的位 0、4 和 5，因为这些位在掩码字节中被置位为 1。所有其他位都读出为 0。

```
void GPIOPinWrite(uint32_t ui32Port, uint8_t ui8Pins, uint8_t ui8Val);
```

此函数使用三个参数，这些参数的含义如下：

- 1. 第一个参数 ui32Port 是 GPIO 端口的基地址。
- 2. 第二个参数 ui8Pins 是用于选择要写入位的掩码字节。
- 3. 第三个参数 ui8Val 是要写入此端口的数据值。

