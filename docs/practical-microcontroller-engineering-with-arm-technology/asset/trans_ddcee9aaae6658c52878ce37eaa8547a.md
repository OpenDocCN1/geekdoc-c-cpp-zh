

虽然四个模拟输入通道 AIN1~AIN3 和 AIN8 通过 GPIO 端口 E 连接到 EduBASE ARM® Trainer，但只有三个通道连接了模拟外设，AIN3 未连接任何外设，并可用于其他模拟源。

接下来，我们将使用直接寄存器访问方法创建一个与 ADC 模块相关的项目 DRAADCPoll。该项目包含以下功能：

- 本项目使用 ADC 模块 0（或 ADC0）及采样排序器 1（SS1）通过三个通道 AIN2、AIN1 和 AIN8 采集来自电位器 VR2、光敏传感器 Q1 和温度传感器 LM45 的三个模拟信号。
- 将使用轮询驱动方法来监控和检查 ADC 转换状态。
- AIN1 采集电位器 VR2 的输出电压。AIN2 获取光敏传感器 Q1 的模拟电压，AIN8 采样 LM45 温度传感器的输出电压。
- 通道 AIN1 的转换结果通过 TM4C123GXL EVB 上的 GPIO 端口 F 在三色 LED 上显示。AIN2 的转换结果在 EduBASE ARM® Trainer 上的四个 LED PB0~PB3 中显示，AIN8 的转换结果通过 EduBASE ARM® Trainer 上的 GPIO 端口 C 发送到扬声器。

现在让我们创建我们的 ADC 项目 DRAADCPoll。

## 7.5.6.2 创建 ADC 编程项目（轮询驱动）

执行以下操作以创建新项目 DRAADCPoll：

- 1. 打开 Windows 资源管理器窗口，在 C:\ARM Class Projects\Chapter 7 文件夹下创建一个名为 DRAADCPoll 的新文件夹。
- 2. 打开 Keil® ARM-MDK μVision5，转到 Project|New μVision Project 菜单项以创建新的 μVision 项目。在打开的向导中，浏览到上面步骤 1 中创建的新文件夹 DRAADCPoll。在文件名框中输入 DRAADCPoll，然后单击保存按钮创建此项目。
- 3. 在下一个向导中，您需要为此项目选择设备（MCU）。展开三个图标：Texas Instruments、Tiva C Series 和 TM4C123x Series，然后通过单击从列表中选择目标设备 TM4C123GH6PM。单击 OK 关闭此向导。
- 4. 接下来将打开软件组件向导，您需要使用此向导为项目设置软件开发环境。展开两个图标 CMSIS 和 Device，在 Sel. 列中勾选 CORE 和 Startup 复选框，然后单击 OK 按钮，因为我们需要这两个组件来构建项目。

由于此项目相对简单，仅一个 C 源文件即可。

## 7.5.6.3 创建源文件 DRAADCPoll.c

执行以下操作以创建新 C 源文件 DRAADCPoll.c：

- 1. 在项目窗格中，展开 Target 文件夹，右键单击 Source Group 1 文件夹，然后选择 Add New Item to Group 'Source Group 1'。
- 2. 选择 C File (.c)，在 Name: 框中输入 DRAADCPoll，然后单击 Add 按钮将此源文件添加到项目中。
- 3. 将图 7.29 所示的代码输入到此源文件中。

```
///////////////////////////////////////////
// DRADC01.c - Main Application File for ADC Module ADC0
///////////////////////////////////////////
#include <stdint.h>
#include <stdbool.h>
#include "tm4c123gh6pm.h"
void Delay(int32_t time);
int main(void)
{
    int pSensor, pMeter, pTemp;
    // initialize ADC0 related GPIO Ports, B, C, E & F and ADC0 clock.
    SYSCTL_RCGC2_R |= SYSCTL_RCGC2_GPIOB|SYSCTL_RCGC2_GPIOC|SYSCTL_RCGC2_GPIOE|SYSCTL_RCGC2_GPIOF;
    SYSCTL_RCGC2_R |= 0x01;
    GPIO_PORTB_AFSEL_R = 0x1f;    // enable clock to drive ADC module
    GPIO_PORTB_PCTL_R = 0x03f;    // enable PE0 - PE5 work as alternate function
    GPIO_PORTB_DEN_R = 0x3F;    // define PE0 - PE5 as input pins
    GPIO_PORTB_AMSEL_R = 0x3F;    // disable PB0 - PB5 analog function
    GPIO_PORTE_DIR_R = 0x00;    // disable PE0 - PE5 as digital output pins
    GPIO_PORTE_AFSEL_R = 0x0F;    // configure PF3 - PF0 as output pins
    GPIO_PORTE_DEN_R = 0x10;    // set PC4 as output pin
    GPIO_PORTE_AMSEL_R = 0x00;    // enable PF3 - PF0 as digital function pins
    GPIO_PORTF_DIR_R = 0x0F;    // enable PF3 - PF0 as digital function pins
    GPIO_PORTF_DEN_R = 0x0F;    // configure PF3 - PF0 as output pins
    // initialize ADC module 0 - ADC0
    GPIO_PORTE_ADCCTL_R = 0x0;    // use default trigger source - processor
    // initialize ADC0 Sample Sequencer 1 - SS1
    ADC0_ACTSS_R &= ~ADC_ACTSS_ASEN1;    // disable ADC0 SS1
    ADC0_EMUX_R = ADC_EMUX_EM1_PROCESSOR;    // select the default trigger source
    ADC0_SSMUX1_R |= 0x0821;    // 1st sample AIN1, 2nd sample-AIN2, 3rd sample-AIN8
    ADC0_SSCTL1_R |= 0x0600;    // end at 3rd sample with interrupt
    ADC0_ACTSS_R |= ADC_ACTSS_ASEN1;    // enable ADC0 SS1
    while(1)
    {
    ADC0_PSSI_R = ADC_PSSI_SS1;    // initiate SS1
    while((ADC0_RIS_R & 0x2) == 0);    // poll the bit for wait ADC conversion done
    pSensor = ADC0_SSFIFO1_R;    // read the 1st sample from AIN1
    pMeter = ADC0_SSFIFO1_R;    // read the 2nd sample from AIN2
    pTemp = ADC0_SSFIFO1_R;    // read the 3rd sample from AIN8
    GPIO_PORTF_DATA_R = pSensor >> 4;    // send 4 MSBs to LEDs PF3 - PF1
    GPIO_PORTE_DATA_R = pMeter >> 8;    // send 4 MSBs to LEDs PE3 - PE0
    GPIO_PORTD_DATA_R = pTemp << 2;    // send 3rd sample to speaker
    Delay(50000);
    }
    void Delay(int32_t time)
    {
    uint32_t Loop;
    for(Loop = 0; Loop < time; Loop++) {}
    }
}
```

### 图 7.29. DRAADCPoll.c 的源代码。

让我们仔细查看此源文件以了解其工作原理。

- 1. 首先在本源文件的第 4–6 行中包含三个系统头文件 stdint.h、stdbool.h 和 tm4c123gh6pm.h，因为我们需要在本项目中使用它们。事实上，我们需要使用为 GPIO 端口和 ADC 控制定义的所有宏，以便通过不同的 GPIO 引脚访问本项目中的相关寄存器和组件。所有这些寄存器和引脚均在头文件 tm4c123gh6pm.h 中定义。

- 2. 此处声明了用户定义的函数 `Delay()`，用于在项目运行期间延迟一段时间。

- 3. 在 `main()` 程序开头声明了三个局部变量 `pSensor`、`pMeter` 和 `pTemp`。这些变量在第 10 行用于接收和保存三个外设（电位器、光敏传感器和温度传感器）的 ADC 转换结果。

- 4. 第 12 行启用了四个 GPIO 端口（B、C、E 和 F）的各个时钟。端口 B、C 和 F 用于驱动相关输出设备以显示转换结果。端口 B 驱动 EduBASE Trainer 上的四个 LED PB3~PB0，端口 C 驱动扬声器，端口 F 通过 PF3~PF1 驱动三色 LED。端口 E 用于与 ADC0 模块接口，为 ADC0 提供输入路径或通道。

- 5. 第 14 行通过 RCGCADC 寄存器启用时钟以驱动 ADC 模块 0（ADC0）。回顾第 7.5.3.3.1 节，该寄存器中的位 0（R0）用于控制 ADC0。该位为 1 将启用 ADC0。

- 6. 第 15~17 行的代码用于配置 GPIO 端口 E 及相关引脚以作为替代功能（ADC 功能）工作。这些配置包括启用 PE0~PE4 作为模拟输入引脚，并禁用这些引脚的模拟隔离电路。

- 7. 第 18~23 行的代码用于配置三个 GPIO 端口（B、C 和 F），使其能够作为输出端口和引脚工作，分别驱动安装在 EduBASE Trainer 和 TM4C123GXL EVB 上的相关 LED 和扬声器。

- 8. 第 25 行为 ADC0 模块选择默认触发源（处理器）。回顾第 7.5.3.3.2 节，GPIOADCTL 寄存器中的半字节 EM1（位 7~4）用于选择采样排序器 1（SS1）的触发源。默认值为 0x0，相关触发源为处理器。

- 9. 第 27~31 行的代码用于配置 ADC0 采样排序器 1（SS1）。首先通过在 ADCACTSS 寄存器中复位 ASEN1 位来禁用 SS1。回顾第 7.5.3.2.3 节，该寄存器中的位 ASEN1（位 1）用于启用（置位）或禁用（清零）采样排序器 1。宏 ADC_ACTSS_ASEN1 在系统头文件 `tm4c123gh6pm.h` 中定义为 0x2。使用反向运算符 ~ 将此值反转为 0x0。

- 10. 然后在第 28 行将宏 ADC_EMUX_EM1_PROCESSOR (0x0) 赋值给 ADCEMUX 寄存器，为 SS1 选择默认触发源（处理器）。回顾第 7.5.3.3.1 节，该寄存器中的半字节 EM1（位 7~4）用于选择采样排序器 1（SS1）的触发事件。

- 11. 第 29 行配置 ADCSSMUX1 寄存器，通过向该寄存器赋予三个半字节 0x0821，使 SS1 能够从 AIN1（PE2）通道（引脚）采集第一个样本，从 AIN2（PE1）采集第二个样本，从 AIN8（PE5）采集第三个样本。回顾第 7.5.3.2.1 节，三个半字节 MUX2 ~ MUX0 用于确定三个相关样本的输入源。对于每个样本，我们有 0001 (1) -> AIN1，0010 (2) -> AIN2，1000 (8) -> AIN8。因此 0x0821 表示值为 0000、1000、0010 和 0001 的四个半字节。这些半字节映射为：第 4 个样本不选择（0000），第 3 个样本选择 AIN8（1000），第 2 个样本选择 AIN2（0010），第 1 个样本选择 AIN1（0001）。

- 12. 配置 ADCSSCTL1 寄存器，以便在第 30 行使 SS1 在第 3 个样本处停止并产生原始中断。回顾第 7.5.3.2.2 节，该寄存器的低 16 位被分为四个半字节，由于 SS1 只能采集四个样本，每个半字节定义了每个样本的控制功能。每个半字节有四位，TSn、IEn、ENDn 和 Dn，每位可用于控制相关样本的一个功能。当第三个半字节 TS3-IE3-END3-D3 等于 0110 (6) 时，这意味着第 3

