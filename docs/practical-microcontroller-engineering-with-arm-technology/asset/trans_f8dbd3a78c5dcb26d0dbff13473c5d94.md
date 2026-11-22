

现在使用以下步骤构建主程序 int main(void)，执行以下操作：

- 14. 声明一个局部整数变量 index。
- 15. 声明一个基于 CAN 数据结构 tCANMsgObject 的新实例 sCANMsg。
- 16. 使用 uint8_t sMsgData[4], ui8MsgData[4] = { 1, 2, 4, 8 } 声明两个数据数组。
- 17. 使用带有参数 SYSCTL_SYSDIV_1|SYSCTL_USE_OSC|SYSCTL_OSC_MAIN|SYSCTL_XTAL_16MHZ 的 SysCtlClockSet() API 函数将系统时钟设置为 16MHz。
- 18. 使用带有适当值的 SYSCTL->RCGC2 对 GPIO 端口 B 和 F 进行时钟配置并使能。
- 19. 使用带有适当值的 SYSCTL->RCGC0 对 CAN0 模块进行时钟配置并使能。
- 20. 使用带有适当值的 GPIOB->DEN 将 PB3-PB0 设置为数字功能引脚。
- 21. 使用带有适当值的 GPIOB->DIR 将 PB3-PB0 设置为输出引脚。

- 22. 使用以下代码解锁并配置 PF0 引脚为 CAN0RX 引脚，并锁定：

```c
HWREG(GPIO_PORTF_BASE + GPIO_O_LOCK) = GPIO_LOCK_KEY; //unlock GPIOCR register
HWREG(GPIO_PORTF_BASE + GPIO_O_CR) = 0x1; //enable PF0 to be modified
GPIO_PinConfigure(GPIO_PF0_CAN0RX); //set PF0 as CAN0RX pin
GPIO_PinTypeCAN(GPIO_PORTF_BASE, GPIO_PIN_0);
HWREG(GPIO_PORTF_BASE + GPIO_O_LOCK) = 0; //lock GPIOCR register again
GPIO_PinConfigure(GPIO_PF3_CAN0TX); //set PF3 as CAN0TX pin
GPIO_PinTypeCAN(GPIO_PORTF_BASE, GPIO_PIN_3);
```

- 23. 调用 API 函数 CANInit(CAN0_BASE) 初始化 CAN0 模块。
- 24. 通过调用 API 函数 CANBitRateSet(CAN0_BASE, SysCtlClockGet(), 500000) 将比特率设置为 500kBit/s。
- 25. 通过调用 CANIntRegister(CAN0_BASE, CANIntHandler) API 函数注册 CAN 模块 0 中断处理程序。
- 26. 使用 CANIntEnable(CAN0_BASE, CAN_INT_MASTER|CAN_INT_ERROR|CAN_INT_STATUS) API 函数设置 CAN 模块 0 的中断源。
- 27. 使用 API 函数 IntEnable(INT_CAN0) 使能 CAN 模块 0 中断。
- 28. 调用 API 函数 CANEnable(CAN0_BASE) 使能 CAN 模块 0。

- 29. 使用以下代码设置要发送的消息对象：

```c
sCANMsg.ui32MsgID = 1; //set up msg object to be transmitted
sCANMsg.ui32MsgIDMask = 0;
sCANMsg.ui32Flags = MSG_OBJ_TX_INT_ENABLE; //enable transmit interrupts
sCANMsg.ui32MsgLen = sizeof(sMsgData);
sCANMsg.pui8MsgData = sMsgData;
for (index = 0; index < 4; index++) //init the data array
sMsgData[index] = ui8MsgData[index];
```

- 30. 使用无限 while() 循环重复发送 4 字节数据。
- 31. 使用 API 函数 CANMessageSet(CAN0_BASE, 1, &sCANMsg, MSG_OBJ_TYPE_TX) 发送消息对象 1。
- 32. 调用用户定义的函数 SimpleDelay(1) 延迟 1 秒。
- 33. 检查 errFlag 是否被置位，这意味着已发生错误，并点亮 PB3 LED 以指示此情况。

## 10.1.4 构建和运行项目的环境设置

要构建和运行项目，需要执行以下操作来设置环境：

- * 在 Debug 选项卡下的 Project | Options for Target 'Target 1' 菜单项中选择 Stellaris ICDI 调试器。
- * 通过 Project 菜单项下 Options for Target 'Target 1' 的 C/C++ 选项卡添加系统头文件路径 C:\ti\TivaWare_C_Series-2.0.1.11577。
- * 将 TivaWare 外设驱动程序库文件 driverlib.lib 添加到项目中。该文件位于 C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk。
- * 现在可以构建和运行项目。通常，应先运行 CANMaster 项目，然后才能运行 CANSlave 项目。

## 10.2 Lab10_2

### 10.2.1 目标

本项目或 CANSlave 项目使学生能够使用另一块 TM4C123GXL 评估板构建一个带有接收中断的 CAN 接收器，以检查和接收由 Lab10_1 中构建的 CANMaster 项目发送的包含四个字节数据项的一个消息对象。接收器还使用 PF0 和 PF3 引脚作为接收和发送引脚，以连接 MCP2551 收发器与 CAN 主机进行通信。

请参考图 10.17 完成本 CAN 从机项目的接口电路连接。

### 10.2.2 数据分配和硬件配置

示例电路连接如图 10.68 所示。

与 CANMaster 项目类似，PF0 引脚是一个特殊引脚，默认由 TM4C123GXL 评估板上的按钮开关 SW2 使用：该开关允许通过不可屏蔽中断（NMI）在按下时使评估板进入睡眠模式。因此，系统复位后 PF0 引脚通常被锁定。为了将 PF0 引脚配置为 GPIO 复用功能引脚，或者具体来说配置为 CAN0RX 引脚，必须先对其解锁。配置完该引脚后，必须再次锁定，以防止该引脚在项目后续过程中可能被更改。一旦 GPIOLOCK 和 GPIOCR 寄存器被解锁并执行锁定功能。只要 GPIOCR 寄存器被解锁，PF0 引脚或 GPIO 端口 F 就可以被配置和修改。

### 10.2.3 项目开发

在文件夹 C:\ARM Lab Projects\Chapter 10\CANSlave 中创建名为 CANSlave 的新项目，并创建名为 CANSlave.h 的新头文件。将以下代码添加到此头文件中：

```c
#include <stdio.h>
#include "inc/hw_types.h"
#include "inc/hw_memmap.h"
#include "TM4C123GH6PM.h"
#include "driverlib/can.h"
#include "driverlib/interrupt.h"
#include "driverlib/sysctl.h"
#include "driverlib/gpio.h"
#define INT_CAN0 55 //CAN0
#define GPIO_PF0_CAN0RX 0x00050003
#define GPIO_PF3_CAN0TX 0x00050C03
#define GPIO_PORTF_BASE 0x40025000 //GPIO Port F
#define GPIO_LOCK_KEY 0x4C4F434B //unlocks key for
#define GPIO_O_LOCK 0x00000520 //GPIOCR register
#define GPIO_O_CR 0x00000524 //GPIO Commit register
#define HWREG(x) (*((volatile uint32_t *)(x)))
int rcFlag = 0; //global msg receiving flag
int errFlag = 0; //global error flag
void SimpleDelay(double seconds) //delay subroutine
{
    SysCtlDelay((seconds * 16000000)/3);
}
```

### 10.2.4 C 源文件开发

执行以下操作以完成本项目：

- 1. 创建名为 CANSlave.c 的新 C 文件并将其添加到项目 CANSlave 中。
- 2. 参考上一项目 C 文件 CANMaster.c 中的步骤 5~13，构建 CAN0 中断处理程序 CANInt_Handler()。

现在使用以下步骤构建主程序 int main(void)：

- 3. 声明一个局部整数变量 size。
- 4. 声明一个基于 CAN 数据结构 tCANMsgObject 的新实例 tCANMsg。
- 5. 使用 uint8_t rMsgData[4] 声明一个接收数据数组。
- 6. 使用带有参数 SYSCTL_SYSDIV_1|SYSCTL_USE_OSC|SYSCTL_OSC_MAIN|SYSCTL_XTAL_16MHZ 的 SysCtlClockSet() API 函数将系统时钟设置为 16MHz。
- 7. 使用带有适当值的 SYSCTL->RCGC2 对 GPIO 端口 B 和 F 进行时钟配置并使能。
- 8. 使用带有适当值的 SYSCTL->RCGC0 对 CAN0 模块进行时钟配置并使能。
- 9. 使用带有适当值的 GPIOB->DEN 将 PB3~PB0 设置为数字功能引脚。
- 10. 使用带有适当值的 GPIOB->DIR 将 PB3~PB0 设置为输出引脚。
- 11. 使用带有适当值的 GPIOF->DEN 将 PF3~PF0 设置为数字功能引脚。
- 12. 使用带有适当值的 GPIOF->DIR 将 PF3~PF1 设置为输出引脚。
- 13. 使用以下代码解锁、将 PF0 引脚配置为 CAN0RX 引脚、锁定 GPIOCR 寄存器，并将 PF3 引脚配置为 CAN0TX 引脚：

```c
HWREG(GPIO_PORTF_BASE + GPIO_O_LOCK) = GPIO_LOCK_KEY; //unlock GPIOCR register
HWREG(GPIO_PORTF_BASE + GPIO_O_CR) = 0x1; //enable PF0 to be modified
GPIO_PinConfigure(GPIO_PF0_CAN0RX); //set PF0 as CAN0RX pin
GPIO_PinTypeCAN(GPIO_PORTF_BASE, GPIO_PIN_0);
HWREG(GPIO_PORTF_BASE + GPIO_O_LOCK) = 0; //lock GPIOCR register
GPIO_PinConfigure(GPIO_PF3_CAN0TX); //set PF3 as CAN0TX pin
GPIO_PinTypeCAN(GPIO_PORTF_BASE, GPIO_PIN_3);
```

- 14. 调用 API 函数 CANInit(CAN0_BASE) 初始化 CAN0 模块。
- 15. 通过调用 API 函数 CANBitRateSet(CAN0_BASE, SysCtlClockGet(), 500000) 将比特率设置为 500KHz。
- 16. 通过调用 CANIntRegister(CAN0_BASE, CANIntHandler) API 函数注册 CAN 模块 0 中断处理程序。
- 17. 使用 CANIntEnable(CAN0_BASE, CAN_INT_MASTER|CAN_INT_ERROR|CAN_INT_STATUS) API 函数设置 CAN 模块 0 的中断源。
- 18. 使用 API 函数 IntEnable(INT_CAN0) 使能 CAN 模块 0 中断。
- 19. 调用 API 函数 CANEnable(CAN0_BASE) 使能 CAN 模块 0。
- 20. 使用以下代码设置要接收的消息对象：

```c
rCANMsg.ui32MsgID = 0;
rCANMsg.ui32MsgIDMask = 0;
rCANMsg.ui32Flags = MSG_OBJ_RX_INT_ENABLE |
MSG_OBJ_USE_ID_FILTER;
rCANMsg.ui32MsgLen = sizeof(rMsgData);
CANMessageSet(CAN0_BASE, 1, &rCANMsg, MSG_OBJ_TYPE_RX);
```

- 21. 使用无限 while() 循环等待匹配 ID 发生。
- 22. 使用 if() 语句检查全局接收标志 rcFlag 是否已被置位。如果 CANMaster 项目发送了消息对象且 CANSlave 项目已接收，则该标志应在 CAN0 中断处理程序内被置位。
- 23. 如果 rcFlag 已置位，使用 rCANMsg.pui8MsgData = rMsgData; 初始化接收消息对象中的数据数组。
- 24. 然后调用 API 函数 CANMessageGet(CAN0_BASE, 1, &rCANMsg, 0) 获取接收到的消息对象。
- 25. 调用用户定义的函数 SimpleDelay(0.005) 延迟 5ms，并将 rcFlag 重置为 0，以便为接收下一个匹配的消息对象做好准备。
- 26. 使用 if(rCANMsg.ui32Flags & MSG_OBJ_DATA_LOST) 检查是否有数据丢失。如果发生这种情况，点亮 PF1 红色 LED 以指示此情况。
- 27. 使用 for() 循环获取所有 4 字节数据，并将其分配给 PB3->PB0 LED 进行显示（GPIOB->DATA |= rMsgData[size]）。
- 28. 在 for() 循环内部，调用延迟函数 SimpleDelay(0.5) 将程序延迟 0.5 秒，以便 LED 上显示的数据保持稳定。
- 29. 如果数据已接收，放置 break 指令以跳出 while() 循环。
- 30. 可以在此处放置一个无限 while() 循环，在 Call Stack + Locals 窗口中检查接收到的数据数组 rMsgData[]，以确认项目运行结果。

### 10.2.5 构建和运行项目的环境设置

请参考第 10.2.9.4 节完成这些环境设置。现在可以构建和运行项目。但是，通常应在 CANMaster 运行后再运行 CANSlave 项目。

