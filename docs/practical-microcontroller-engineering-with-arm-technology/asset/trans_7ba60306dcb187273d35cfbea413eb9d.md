

![](img/29c1e26d256d271a32813b5132218e81_912_0.png)

![](img/29c1e26d256d271a32813b5132218e81_912_1.png)

![](img/29c1e26d256d271a32813b5132218e81_912_2.png)

![](img/29c1e26d256d271a32813b5132218e81_912_3.png)

图 10.43. 已识别的模型响应。(经 MathWorks, Inc. 授权转载)

应用于我们电机闭环控制系统的实用 PID 控制器。MATLAB® Control System Toolbox™ 的旧版本，例如 MATLAB® R2010b，提供类似的功能。

打开 MATLAB® R2015a 的命令窗口，输入图 10.44 中所示的以下命令，为前一节中识别的直流电机植体设置拉普拉斯变量 s 和传递函数 sys，以打开 PID 调谐向导。

打开的 PID 调谐器如图 10.45 所示。

从位于此调谐器顶部的 Type 组合框中选择 PID 以开始此调谐。创建的阶跃响应可用作此调谐过程的起点。通过移动此调谐器顶部 Response time 条上的箭头标记来调谐此阶跃响应，以获得最优阶跃响应。

所谓的最优阶跃响应满足以下条件：

- 短的上升时间和建立时间
- 小的超调量 (%)
- 大的相位裕度
- 稳定的控制系统

![](img/29c1e26d256d271a32813b5132218e81_913_0.png)

图 10.44. 用于设置直流电机传递函数并启动 PID 调谐器的命令。(经 MathWorks, Inc. 授权转载)

如图 10.45 所示，通过移动 Response Time 条上的箭头标记，我们获得了具有 0.5s 响应时间、0.35s 上升时间、1.36s 建立时间、15% 超调量和 60° 相位裕度的最优阶跃响应，且系统是稳定的。

单击此调谐器右上角的 Show Parameters 图标，即可找到所有这些调谐后的参数。

![](img/29c1e26d256d271a32813b5132218e81_913_1.png)

图 10.45. 打开的 PID 调谐器及调谐结果。(经 MathWorks, Inc. 授权转载)

调谐后的最优 PID 控制参数为

- 比例增益 Kp=0.5834
- 积分增益 Ki=2.0484
- 微分增益 Kd=0

现在可以通过单击此调谐器上的 Close 按钮关闭此 PID 调谐器。接下来，让我们使用 MATLAB® SIMULINK® 进行一些仿真技术，以通过此仿真过程获得最优 PID 参数。

## 10.4.3 使用 MATLAB® SIMULINK® 模拟 PID 控制系统

在 MATLAB® 命令窗口的光标 >> 后输入 simulink 打开 MATLAB® SIMULINK®，打开的 SIMULINK® 窗口如图 10.46 所示。

通过 New Model 图标创建新的 SIMULINK® 模型以打开 SIMULINK® 工作区。执行以下操作以构建此 SIMULINK 功能块：

- 1. 在左侧 Libraries 面板中，单击 Sources 项以打开 Sources 库。将 Step 块拖放到 SIMULINK 工作区。
- 2. 单击 Sinks 项以打开 Sinks 库。将 Scope 块拖放到 SIMULINK® 工作区。

![](img/29c1e26d256d271a32813b5132218e81_914_0.png)

图 10.46. 打开的 SIMULINK 窗口。(经 MathWorks, Inc. 授权转载)

- 3. 单击 Commonly Used Blocks 项以打开此库。将 Sum 和 Gain 块拖放到 SIMULINK® 工作区。通过 Format|Flip|Block 菜单项将 Gain 块旋转 180 度。双击 Sum 块以打开其属性向导。然后在 List of signs 框中将第二个 + 号替换为减号 –。单击 OK 按钮关闭此向导。

- 4. 单击 Continuous 项以打开 Continuous 库。将 PID Controller 和 Transfer Fcn 块拖放到 SIMULINK® 工作区。

- 5. 现在通过将每个块的输出端子拖到下一个块的输入端子，逐个建立各块之间的连接。需要注意的是，在 Transfer Fcn 的输出端子与 Scope 和 Gain 块的输入端子之间连接时，请务必先连接 Transfer Fcn 与 Gain 块。然后将 Scope 块的输入端子拖回到 Transfer Fcn 块以完成此连接。

您完成的 SIMULINK® 块功能连接应与图 10.47 中所示一致。通过 File|Save 菜单项将此 SIMULINK® 模型另存为 DCmotor.mdl 到主机计算机上的所需位置。

现在让我们修改每个块的参数以满足我们实际系统的要求。

- 1. 双击 Step 块，分别在 Step time 和 Sample time 文本框中输入 0 和 0.005。
- 2. 双击 PID Controller 块，将上一节中调谐的 PID 参数输入到 Kp、Ki 和 Kd 的对应框中，即 Kp = 0.5834、Ki = 2.0484 和 Kd = 0。
- 3. 双击 Transfer Fcn 块，输入我们为直流电机识别的动态模型参数，分子为 [6 .74]，分母为 [1 1 .79]。

现在双击 Scope 块以打开此示波器来监控我们的仿真结果。可以调谐 PID 参数以尝试获得此电机控制系统的最优阶跃响应。调谐 PID 参数后，最优 PID 参数为

![](img/29c1e26d256d271a32813b5132218e81_915_0.png)

图 10.47. 完成的 SIMULINK 块连接。(经 MathWorks, Inc. 授权转载)

![](img/29c1e26d256d271a32813b5132218e81_916_0.png)

图 10.48. 模拟的阶跃响应结果。(经 MathWorks, Inc. 授权转载)

- \( K_p = 0.7500 \)
- \( K_i = 2.0484 \)
- \( K_d = 0.0000 \)

通过 Simulation|Run 菜单项启动仿真。最终最优仿真结果如图 10.48 所示。

接下来，我们需要将这些仿真控制参数应用到控制程序中，以完成对电机系统的闭环控制。

## 10.4.4 构建控制软件以实现 PID 控制器

打开 Keil® uVision®5 IDE，在文件夹 C:\ARM Class Projects\Chapter 10 下创建名为 PID-Control 的新项目，并将新的 C 源文件 PID-Control.c 添加到项目中。

将图 10.49 中所示的第一部分代码输入到此源文件中。让我们仔细看看这段代码，了解其工作原理。

- 1. 第 4~9 行的代码用于声明本项目使用的一些系统头文件。
- 2. 第 10~17 行声明了一些系统和用户定义的宏。这些宏包括 PWM 值的上下限 PWMMAX 和 PWMMIN、PWM 与反馈编码器速度值 HS 之间的传递函数或斜率，以及其他系统宏，例如 PHA0 和 PHB0 相位输入、GPIO 端口 D 和 F 基地址以及提交寄存器。
- 3. 第 18 和 19 行声明了两个用户定义的函数 InitPWM() 和 InitQEI()。
- 4. main() 程序从第 20 行开始。一些局部变量，pw 和 es，分别表示输出 PWM 值和编码器速度值 ES，upper 和 motor[] 数组用于定义循环的上限和收集的编码器速度值，这些变量在程序开头的第 22 行声明。

```c
// PID-Control.c - Motor PID Closed-Loop Control Program - QEI0
// ...
#include "stdint.h"
#include "stdbool.h"
#include "inc/hw_memmap.h"
#include "driverlib/sysctl.h"
#include "driverlib/gpio.h"
#include "driverlib/pwm.h"
#include "TM4C123GH6PM.h"
#define PWMKHZ 3999
#define PWMMIN 5
#define HS 1 // HS = 1K = 10.45 = 2.22
#define GPIO_PD6_PHA0 2.2200
#define GPIO_PD7_PHB0 000031806
#define GPIO_PORTB_BASE (0x40007000) // GPIO Port D
#define GPIO_PORTC_R ((volatile uint32_t *)0x40002524)
#define GPIO_PORTD_R ((volatile uint32_t *)0x40007524)
void initPWM(void);
void initQEI(void);
int main(void)
{
uint32_t pw, es, index, upper = 1000, s, n = 0, motor[100];
double ie = 0, de, kp, ki, kd = 0;
SysCtlClockSet(SYSCTL_SYSDIV_5|SYSCTL_USE_PLL|SYSCTL_XTAL_16MHZ|SYSCTL_OSC_MAIN);
// enable & check GPIO Ports B, D, S, F
GPIO_PORTB_DEN = 0xFF; // enable PB3 - PB0 as digital function pins
GPIO_PORTB_DIR = 0xF; // configure PB3 - PB0 as output pins
GPIO_PORTF_DEN = 0xC0; // configure PF7 - PF6 as output pins
GPIO_PORTD_DIR = 0xC0; // configure PD7 - PD6 as digital function pins
GPIO_PORTF_DEN = 0xF; // enable PF3 - PF0 as digital function pins
GPIO_PORTF_DIR = 0xF; // configure PF3 - PF0 as output pins
initPWM(); // configure PWM module 0
initQEI(); // configure QEI module 0
while(1)
{
PWM1->_2_CTL = 0x1; // enable PWM1_2B or M1PWM5
PWM1->ENABLE = 0x20; // s = 1, 100 values as s = 0.45*PWMN - 0.45*1000 = 450 ppr
s = 1000; // the 450 ppr can be considered as a setup input velocity
PWM1->_2_CMPB = s; // send desired PWM value or 450 ppr to motor
e[1] = s;
for (index = 0; index < upper; index++)
{
es = QEI0->SPEED; // get the current motor speed value
e[0] = es - HS; // compute error compared to PWM value
de = e[1] - e[0]; // get differential error
ie = ie + e[0]; // get integral error
pw = (int)(kp*e[0] + ... // compute the PID control value
e[1] = e[0]; // save the PID control value
PWM1->_2_CMPB = pw; // output the PID control value to the motor
SysCtlDelay(5); // collect the first 100 encoder speed values
n = 100; // motor[n] = es;
n++;
}
PWM1->_2_CMPB = 0; // 0 to motor to stop motor
PWM1->_2_CTL = 0x0; // disable PWM1_2B or M1PWM5
PWM1->ENABLE = 0x20;
for (index = 0; index < upper; index++) // stop the motor for a period of time
SysCtlDelay(10);
}
}
```

图 10.49. 项目 PID-Control 的第一部分代码。

