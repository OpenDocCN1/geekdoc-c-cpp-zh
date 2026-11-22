

% Calculate the fuzzy lookup table for DC Motor control system – DCMotorL.T.m
% Feb 28, 2015
% Y. Bai
MLT = zeros(5, 5);    % lookup table is a 5 by 5 matrix
e = -400;    % most negative speed error: range: -400 - 400: step 200 (4 steps)
de = -120;   % most negative speed error rate: range: -120 - 120: step 60 (4 steps)
% the result lookup table is a 5 by 5 matrix
a = readfis('DCMotor.fis'); % get the DCMotor fuzzy inference system – DCMotor.fis
for i = 1:5
    for j = 1:5
        MLT(i, j) = evalfis([(i + (i-1)*200) (de + (j-1)*60)], a);
    end
end
MLT    % display the resulted lookup table

![](img/29c1e26d256d271a32813b5132218e81_926_0.png)

范围越大，从查找表中获得的准确控制输出数量就越多。但是，需要更多的内存空间来存储较大查找表中的这些控制输出。例如，如果我们项目中的误差和误差率都被分为 4 个范围，例如误差为 –400–400，误差率为 –120–120，且误差和误差率的每个范围分别为 200 和 60，则控制输出查找表将是一个包含 25 个元素的 5 x 5 矩阵。在程序中，将使用 25 条 if-then 指令来区分这些误差和误差率，以便从查找表中获得所需的控制输出。

为了制作更准确的查找表，可以将输入速度误差 e 和误差率 Δe 分为更多相等的段或范围。对于任何控制系统，都需要在精度和空间之间进行权衡。在本项目中，我们选择使用 5 x 5 查找表将输入分为 4 个范围。

用于计算我们查找表的 MATLAB® 脚本如图 10.57 所示。在此脚本中，使用了模糊逻辑工具箱中的 MATLAB® 函数 evalfis() 来计算这个 5 x 5 查找表。完成的查找表如图 10.58 所示。

表 10.26 显示了我们查找表中输入误差、误差率范围和控制输出之间的关系。本程序可以直接使用此表，借助 if-then 选择指令，根据速度误差和误差率输入范围来确定和识别所需的控制输出。需要注意的是

| | | | | |
|---|---|---|---|---|
| 1616.5 | 1573.4 | 958.2 | 919.7 | 76.8 |
| 1513.0 | 958.2 | 899.5 | 30.0 | 818.5 |
| 1513.0 | 860.0 | 0.000 | -860.0 | -1419.6 |
| 1289.9 | 809.9 | -889.5 | -958.2 | -1513.0 |
| -74.6 | -889.6 | -1384.8 | -1002.6 | -1513.0 |

![](img/29c1e26d256d271a32813b5132218e81_926_1.png)

| c \ Δe | <-120 | -120 ~ -60 | -60 ~ 0 | 0 ~ 60 | 60 ~ 120 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| < -400 | 1617 | 1573 | 958 | 920 | 77 |
| -400 ~ -200 | 1513 | 958 | 890 | 30 | 819 |
| -200 ~ 0 | 1513 | 860 | 0 | -860 | -1420 |
| 0 ~ 200 | 1290 | 810 | -890 | -958 | -1513 |
| 200 ~ 400 | -75 | -890 | -1365 | -1003 | -1513 |

，由于我们在程序中未配置电机以 CCW 方向旋转，因此某些负控制输出可能永远不会被使用。

通常，您应该使用 MATLAB® SIMULINK® 对此模糊控制器进行仿真。由于空间限制，我们必须跳过此步骤。现在让我们构建模糊控制程序 Fuzzy-Control，以使用模糊逻辑控制器控制直流电机。

## 10.5.5 构建模糊逻辑控制项目 Fuzzy-Control

在文件夹 C:\ARM Class Projects\Chapter 10 下创建一个名为 Fuzzy-Control 的新文件夹，并在该文件夹下创建一个名为 Fuzzy-Control 的新 Keil® µVision®5 项目。由于此项目较大，因此需要开发一个头文件和一个 C 源文件。

### 10.5.5.1 创建头文件 Fuzzy-Control.h

创建一个新头文件 Fuzzy-Control.h，并将其添加到刚才创建的项目 Fuzzy-Control 中。将图 10.59 所示的代码输入到此头文件中。

让我们仔细查看此头文件，了解其工作原理。

- 1. 第 4~9 行的代码用于声明本项目中使用的一些系统头文件。
- 2. 第 10~12 行的代码用于定义本项目中使用的三个常数；这些常数是 PWM 输出值的上限和下限，以及用于将反馈速度值转换为相应 PWM 值的转换系数 HS。
- 3. 第 13~17 行定义了 GPIO 端口 D 和 F 以及与 QEI0 相关的 GPIO 引脚的映射地址。
- 4. 第 18~20 行声明了三个用户定义函数，InitPWM()、InitQEI() 和 GetLookup()。GetLookup() 函数用于根据当前输入速度误差和误差率值，从模糊查找表中获取精确控制输出值。
- 5. 第 21 和 22 行定义了模糊输入速度误差和误差率的范围。定义了五个点来将输入误差和误差率分为 4 个范围，这些点直接从表 10.26 中获得。

// Fuzzy-Control.h - Header File for Fuzzy-Control Program
//
#include <stdint.h>
#include <stdlib.h>
#include "driverlib/sysctl.h"
#include "driverlib/gpio.h"
#include "driverlib/pwm.h"
#include "TM4C123GH6PM.h"
#define PWMMAX 3999
#define PWMIN 5
#define HS 2.22 // HS = 1*K = 10.45 = 2.22
#define GPIO_PD6_PHSA 0x00031806
#define GPIO_PD7_PHB0 0x00031C06
#define GPIO_PORTD_BASE 0x40007000 // GPIO Port D
#define GPIO_PORTF_GPIOR_R (*((volatile unsigned long *)0x40025244))
#define GPIO_PORTD_GPIOR_R (*((volatile uint32_t *)0x40007524))
void InitPWM(void);
void InitQEI(void);
int GetLookup(double error, double error_rate);
int E_LN = 400, E_SN = -200, E_ZE = 0, E_SP = 200, E_LP = 400;
int ER_LN = 120, ER_SN = 60, ER_ZE = 0, ER_SP = 60, ER_LP = 120;
static int MLT[5][5] = {{1617, 1575, 958, 920, 77},
{1513, 958, 890, 30, -819},
{1513, 860, 0, -860, -1420},
{1290, 810, -890, -958, -1513},
{-75, -890, -1365, -1003, -1513}};

图 10.59. 项目 Fuzzy-Control 的头文件。

- 6. 第 23~27 行声明了查找表 MLT[]，它是一个 5 x 5 矩阵。此查找表上的值也从表 10.26 中获得。

接下来，让我们为本项目构建 C 源文件。

### 10.5.5.2 创建 C 源文件 Fuzzy-Control.c

由于此源文件包含模糊推理过程的代码，因此其大小稍大。因此，此源文件可分为三部分：main() 程序部分、模糊推理过程部分，以及 PWM 和 QEI0 模块的初始化过程。由于 PWM 和 QEI 模块的初始化过程函数 InitPWM() 和 InitQEI() 与以前项目（如 CaliEncoder 和 PID-Control）中构建的函数相同，因此本节不再讨论它们。请参阅这些项目以获取有关这两个函数代码的更多详细信息。

此源文件的第一部分如图 10.60 所示。

基本上，此部分的代码与上一节构建的 PID-Control 项目中的代码相同；因此，我们只讨论与该项目中代码不同的代码。让我们仔细查看这些代码，了解其工作原理。

- 1. 由于模糊查找表中存在正负 PWM 输出值，因此第 9 行中 PWM 输出变量 pw 的类型已从 uint32_t 更改为 int。

//********************************************************************
// Fuzzy-Control.c - Motor Fuzzy Logic Control Program - QEI0
//********************************************************************
//#include "Fuzzy-Control.h"
#include <math.h>
int main(void)
{
    uint32_t es_index, upper = 1000, s, n = 0, motor[100];
    double e[2];
    int pw, de;
    SysCtlClockSet(SYSCTL_SYSDIV_5|SYSCTL_USE_PLL|SYSCTL_XTAL_16MHZ|SYSCTL_OSC_MAIN);
    SYSCTL->RCGC2 = 0x2A; // enable & clock GPIO Ports B, D, F
    GPIO->PORTB_DIR = 0xFF; // configure Port B as output pins
    GPIO->PORTB_DEN = 0xFF; // configure PB3 - PB0 as output pins
    GPIO->PORTD = 0xC0; // enable PD7 - PD6 as digital function pins
    GPIO->PORTD_DIR = 0xC0; // configure PD7 - PD6 as input pins
    GPIO->PORTD_DEN = 0xC0; // configure PD7 - PD6 as digital function pins
    GPIO->PORTF_DIR = 0xEF; // configure PF3 - PF0 as output pins
    GPIO->PORTF_DEN = 0xEF; // configure PWM3 module 1
    IntMasterEnable(); // configure QEI module 0
    IntEnable(0);
    while(1)
    {
        PWM1_2_CTL = 0x1; // enable PWM1_2B or M1PWM5
        PWM1_2_ENABLE = 0x20; // s = 1000 makes es = 0.45*PWM = 0.45*1000 = 450 ppr
        s = 1000; // the 450 ppr can be considered as a setup input velocity
        PWM1_2_CMPB = s; // send desired PWM value to 450 ppr to motor
        e[1] = s; // output a square wave form to motor
        for(index = 0; index < upper; index++)
        {
            es = QEI0->SPEED; // get the current encoder speed value
            e[0] = s - es; // convert speed to corresponding PWM value
            de = e[0] - e[1]; // get differential error
            pw = GetLookup(e[0], de); // get crisp control output from lookup table
            e[1] = e[0];
            PWM1_2_CMPB = pw; // with fuzzy logic control
            SysCtlDelay(5);
        }
        for(index = 0; index < upper; index++)
        {
            n++;
        }
        PWM1_2_CMPB = 0; // 0 to motor to stop motor
        PWM1_2_CTL = 0x0; // disable PWM1_2B or M1PWM5
        PWM1_2_ENABLE = 0x20;
        for(index = s; index < upper; index++)
        {
            SysCtlDelay(100);
        }
    }
}

图 10.60. 项目 Fuzzy-Control 的第一部分代码。

- 2. 第 33 行的代码已被调用用户定义函数 GetLookup() 所取代，以执行模糊推理计算并从查找表中获取精确 PWM 输出，而不是使用 PID 算法来获取 PID 控制输出值。

本项目中其余所有代码均与 PID-Control 项目中构建的代码相同。现在让我们查看本项目的第二部分代码，即另一个用户定义函数 GetLookup()。此函数的详细代码如图 10.61 所示。让我们仔细查看此函数内部的代码，了解其工作原理。

- 1. GetLookup() 函数从第 1 行开始，带有两个参数：反馈速度误差和误差率 error_rate，两者均为 double 数据类型。返回变量的数据类型为 int。

