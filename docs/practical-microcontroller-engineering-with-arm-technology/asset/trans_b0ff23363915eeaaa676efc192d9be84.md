

```c
// DRPWM.c - Main Application File for PWM - DC Motor
//-----------------------------------------------

#include <stdint.h>
#include <stdbool.h>
#include "inc/tm4c123gh6pm.h"
#include "driverlib/sysctl.h"
void Delay(uint32_t time);

int main(void)
{
    uint32_t pw, RCC;
    RCC = (SYSCTL_SYSDIV_5|SYSCTL_USE_PLL|SYSCTL_OSC_MAIN|SYSCTL_XTAL_16MHZ);
    SYSCTL_RCC_R = RCC; // 40 MHz system clock source
    SYSCTL_RCGCGPIO_R |= 0x02; // enable PWM1 with clock
    while((SYSCTL_PRGPIO_R & 0x02) == 0) {}; // enable Ports F & B with clocks
    while((SYSCTL_PRGPIO_R & 0x22) == 0) {}; // wait GPIO Ports F & B ready
    SYSCTL_RCGC_R |= SYSCTL_RCGC0_WEPWM0|SYSCTL_RCGC_PWM0; // 20 MHz clock
    SYSCTL_RCGCPWM_R |= SYSCTL_RCGCPWM0; // enable PWM0 again
    GPIO_PORTB_AFSEL_R |= 0x40; // enable PB6 alternate function
    GPIO_PORTB_LOCK_R = 0x4C4F434B; // enable PF0 to be committed
    GPIO_PORTB_LOCK_R = 0x00; // lock GPIOF commit register
// PWM1_2B - PF1 - M1PWM5 pin - Module 1 Generator 2 - pwm2B
PWM1_2_CTL_R = 0x00; // disable PWM1_2B on M1PWM5
PWM1_2_GENB_R = 0x00000080; // high on LOAD, low on CMPB down
PWM1_2_LOAD_R = 39999; // load = 4000 - 1
PWM1_2_CTL_R |= 0x01; // enable PWM1_2B on M1PWM5
PWM1_ENABLE_R |= 0x08; // enable PWM1
GPIO_PORTB_DIR_R |= 0x002; // enable PF1 output pin
GPIO_PORTB_DEN_R |= 0x002; // enable PF1 digital pin
GPIO_PORTF_AFSEL_R |= 0x02; // PF1 - Alternate Function: PWM1-2B
GPIO_PORTF_PCTL_R = GPIO_PCTL_PF1_M1PWM5; // 0x00000060
GPIO_PORTF_DIR_R |= 0x002; // enable PF1 output pin
GPIO_PORTF_DEN_R |= 0x002; // enable PF1, PB0 digital pins
GPIO_PORTB_DEN_R |= 0x003; // enable PB1, PB0 digital function pins
GPIO_PORTB_DATA_R |= 0x01; // enable PB0 (AIN-1) CW-rotation
while(1)
{
    for (pw = 100; pw < 39999; pw += 20) // increase duty cycle
    {
    PWM1_2_CMPB_R = pw; Delay(50000); // delay 15 ms
    }
    for (pw = 39999; pw > 100; pw -= 20) // decrease duty cycle
    {
    PWM1_2_CMPB_R = pw; Delay(50000); // delay 15 ms
    }
}
}
void Delay(uint32_t time) // delay subroutine
{
    uint32_t Loop;
    for (Loop = 0; Loop < time; Loop++) {} // 0.3 us at each loop for 40 MHz clock
}
```

图 7.49. 示例项目 DRPWM 的代码。

- 5. 第 14 行启用并提供时钟给 PWM 模块 1。

- 6. 第 15 行使用 PWM 外设就绪（PRPWM）寄存器配合 while() 循环，等待 PWM 完全启用并可访问。通常此步骤不是必需的，但出于安全考虑，我们使用该寄存器暂时挂起程序，直到 PWM 模块 1 完全启用。本节未讨论该寄存器，因为它在大多数项目中并非总是需要使用。

- 7. 第 16 行启用并提供时钟给 GPIO 端口 B 和 F。

- 8. 同样在第 17 行，使用 GPIO 外设就绪（PRGPIO）寄存器配合另一个 while() 循环来监控并等待 GPIO 端口 B 和 F 完全启用并可用。该寄存器的最低 6 位用于检查和确认每个 GPIO 端口是否就绪，其中位 0 对应端口 A，位 1 对应端口 B，位 5 对应端口 F。如果某位设置为 1，表示相应端口已就绪。使用掩码 0x22（00100010）与该寄存器进行 AND 操作，以检查端口 B 和 F 是否都已就绪。

- 9. 第 18 行初始化 RCC 寄存器，使用 SYSPWM DIV 和 PWM DIV 位字段将系统时钟（40 MHz）除以 2，以获得 20 MHz 时钟来驱动 PWM 模块。

- 10. 为了使项目更加健壮，第 19 行再次使用运行模式时钟门控控制寄存器 0（RCGC0）重新启用 PWM 模块 1。在该寄存器上设置位 20（PWM0）是为了启用 PWM 模块，因为两个 PWM 模块共享同一时钟源。

- 11. 第 20~22 行的代码用于配置和设置 GPIO 提交寄存器（GPIOCR），以确保对端口 F 的 GPIO 替代功能选择（GPIOAFSEL）寄存器和 GPIO 端口控制（GPIO PCTL）寄存器的所有修改都能及时提交。要设置 GPIO CR，必须先通过向 GPIOLOCK 寄存器赋值 0x4C4F434B 来解锁，因为通常 GPIO CR 被 GPIOLOCK 寄存器锁定，且在解锁前无法修改 GPIO CR 的内容。第 20 行的代码用于解锁 GPIO CR。然后，通过将位 2（PF1）设置为 1 来更新 GPIO CR，以便稍后对 GPIO AFSEL 和 GPIO PCTL 寄存器的相应位进行修改时能够提交。第 22 行，GPIO LOCK 寄存器再次锁定，以避免将来对 GPIO CR 进行任何其他修改。有关 GPIO CR 寄存器的更多信息，请参阅第 2 章第 2.6.3.3.4 节。

- 12. 第 24~28 行的代码用于配置 PWM 模块 1 发生器 2（M1PWM5）。首先在第 24 行通过向 M1PWM5 控制寄存器（PWM1_2_CTL_R）赋值 0 来禁用 PWM1 发生器 2，因为任何配置只能在相关 PWM 发生器禁用时执行。

- 13. 然后在第 25 行通过向 PWM1_2_GENB_R 赋值 0x0000008C 来配置 PWM1 发生器 2 输出引脚 pwm2B，使其（a）在计数器值等于 LOAD 值时输出高电平，（b）在计数器递减且计数器值匹配 CMPB 中的值时输出低电平。

- 14. 第 26 行将 LOAD 寄存器加载值为 4000 - 1 = 3999。由于输入到计数器的频率为 5 kHz，PWM 时钟为 20 MHz；因此每个周期有 20 MHz / 5 kHz = 4000 个时钟周期。将此数加载到 PWM1 发生器 2 LOAD 寄存器中。

- 15. 完成这些配置后，第 27 行启用 M1PWM5 控制寄存器以开始其功能。当该寄存器中的最低有效位（LSB，即 ENABLE 位）设置为 1 时，PWM1 发生器 2 被启用并开始工作。有关该寄存器的更多详细信息，请参阅第 7.6.3.1 节。

- 16. 第 28 行通过在 PWM1 使能寄存器（PWM1_ENABLE_R）中设置位 5 来启用 M1PWM5 输出，以便将 pwm2B 传递到 pwm2B 引脚。

- 17. 第 29~33 行的代码用于配置端口 F 的引脚 1（即 PF1）以作为替代功能引脚（PWM 输出引脚）工作。在第 29~30 行，PF1 被配置为输出和数字功能引脚。在第 31 行，通过将 GPIO AFSEL 寄存器中的位 2 设置为 1 来配置 PF1 作为替代功能引脚。在第 32 行，通过向该寄存器设置 0x00000050 来配置 GPIO PCTL 寄存器，以使 PF1 引脚能够作为 M1PWM5 输出引脚工作。由于第 11 步中已配置 GPIOICR 寄存器，因此对 GPIOAFSEL 和 GPIOCTL 寄存器的这些设置会立即提交。

- 18. 第 33 行禁用 PF1 作为模拟功能引脚工作。此配置很重要，因为如果没有此设置，项目可能会遇到一些错误。

- 19. 第 34 和 35 行的代码用于将 PB0 和 PB1 设置为输出和数字功能引脚，以向直流电机提供旋转方向信号。

- 20. 第 36 行将 PB0 设置为 1，以使电机顺时针（CW）方向旋转。

- 21. 第 37~48 行的代码用于向直流电机发送 PWM 输出信号。这些信号具有不同的占空比，因为存储在 CMPB 寄存器中的比较器值始终由 while() 循环中的代码更改，要么增加，要么减少。

- 22. 输入到计数器的频率为 5 kHz，周期为 200 μs。第 39~42 行的代码用于将 CMPB 寄存器中的值从 100（100 × 200 μs = 20 ms）增加到 3999（3999 × 200 μs = 799.8 ms ≈ 800 ms）。由于 PWM1 发生器 2 被配置为在计数器递减且计数器值匹配 CMPB 值时输出低电平，因此随着 CMPB 值的增加，高电平脉冲会越来越短（从 779.8 ms 缩短到 0.2 ms）。此增加的结果是使占空比变小，从而使电机旋转速度变慢。

- 23. 第 43~48 行的代码用于执行与第 39~42 行相反的操作。它们减小 CMPB 值，从而使高电平脉冲越来越长（从 0.2 ms 到 779.8 ms），进而使电机旋转速度越来越快。在这些递增和递减操作中插入了一些时间延迟。

- 24. 第 49~53 行的代码用于延迟一段时间，使程序能让电机以一定速度运行一段时间。

现在让我们先设置环境，以便构建此项目。

## 7.6.8.2 设置环境以构建和运行项目

执行以下操作以为此项目设置环境：

- 在“项目|目标 'Target 1' 选项”菜单项的 C/C++ 选项卡中包含系统头文件路径 C:\ti\TivaWare_C_Series-2.0.1.11577。由于本项目使用了两个系统头文件 inc\tm4c123gh6pm.h 和 driverlib\sysctl.h，因此需要包含这些头文件的路径。

- 在“项目|目标 'Target 1' 选项”菜单项的 Debug 选项卡中选择调试适配器 Stellaris ICDI。

现在通过“项目|构建目标”菜单项构建项目。如果一切正常，转到“Flash|下载”项将项目的镜像文件下载到闪存中。现在转到“Debug|启动/停止调试会话”和“Debug|运行”项来运行项目。

当项目运行时，您会发现直流电机先从高速旋转到低速，然后又从低速旋转到高速，这种旋转将无限循环下去。我们的项目成功了。

接下来让我们简要讨论一下 TivaWare™ 外设驱动程序库提供的 PWM API 函数。

