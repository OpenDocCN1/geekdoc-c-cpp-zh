

- 2. 在第 8 行，CAN0->INT 指令用于访问 CANINT 寄存器以获取此处理程序的中断源，并将源赋值给变量 ui32Status。

- 3. 如果返回的中断源是状态中断 (0x8000)，则连接到 PF1 引脚的红色 LED 将点亮以指示此状态，并且 CAN->STS 指令用于对 CANSTS 寄存器执行读取操作以清除此中断以及 CANINT 寄存器中所有其他挂起的中断。此外，错误标志 errFlag 设置为 1 以记录此错误信息，可供 main() 程序稍后使用。与这些操作相关的代码涉及第 9 行和第 14 行。

- 4. 如果此中断是由消息对象 1 引起的，这意味着消息对象已成功传输并准备好被提取，则连接到 PF2 引脚的蓝色 LED 在第 17 行点亮以指示此情况。

- 5. 在第 18 行，CANIFC1MSK 寄存器中的 CLRTINTPND 位 (位 3) 被设置以清除消息缓冲区中的此消息对象 1 中断。

- 6. 此外，此中断挂起清除指令连同消息对象编号 (1) 在第 19 行发送到 CAN 控制器。

- 7. 在第 20 行，使用 while() 循环检查 CANIFC1CRQ 寄存器中的 BUSY 位 (位 15)，以等待第 19 行中的清除指令完成。

- 8. 接收标志 rcvFlag 在第 21 行设置为 1 以指示主程序消息对象已准备好被提取，并且错误标志 errFlag 在第 22 行重置为 0。

- 9. main() 程序从第 25 行开始。

- 10. 首先声明一些局部变量、数据结构和数据数组。sCANMsg 和 rcANMsg 是特殊的 CAN 数据结构，tCANMsgObject 是我们在第 10.2.8.1 节中讨论的内容。sMsgData[] 和 rMsgData[] 是两个数据数组，用于保留要传输到 CAN 总线和从 CAN 总线接收的数据。

- 11. 在第 30 行，调用系统 API 函数 SysCtlClockSet() 以将系统时钟设置为 16-MHz 频率。

- 12. 在第 31 行，调用用户定义的函数 InitCAN() 以初始化和配置 CAN 模块 0 及相关 GPIO 端口和引脚。

- 13. 在第 32 行和第 33 行，CANCTL 寄存器中的 TEST 位 (位 7) 和 CANTST 寄存器中的 LBACK 位 (位 4) 被设置为 1 以开始测试模式和环回功能。

- 14. 在第 34 行，调用用户定义的函数 SetTMsgObj() 以设置要传输到 CAN 总线的消息对象。

- 15. 另一个用户定义的函数 TransMsg() 在第 35 行执行，以通过 CAN 总线传输消息对象。

- 16. 在第 36 行，调用 RecvMsg() 函数以提取传输的消息对象。

- 17. 连接到 PF3 引脚的绿色 LED 在第 37 行点亮，以指示传输和接收过程均已完成。

- 18. 第 38 行到第 45 行之间的代码用于在 EduBASE ARM™ Trainer 的 PB3~PB0 LED 上显示接收到的数据。执行 SimplyDelay() 函数以在这些 LED 上显示的每个数据项之间放置一定的时间间隔。

- 19. 在第 43 行执行一个无限 while() 循环，以使用户在项目运行时能够通过调用堆栈 + 局部变量窗口检查接收到的数据并将其与传输的数据进行比较。

现在让我们更仔细地查看此源文件中第二部分到第五部分的代码。这些部分包括 CAN 模块 0 初始化函数 InitCAN()、CAN 模块 0 消息对象设置过程函数 SetMsgObj()、CAN 传输消息对象函数 TransMsg() 和 CAN 接收函数 RecvMsg()。图 10.20 显示了这些部分的详细代码。

- 20. InitCAN() 函数从第 45 行开始。

- 21. 首先使用 SYSCTL->RCGC2 指令启用并为 GPIO 端口 B 和 F 提供时钟。

- 22. 在第 48 行，使用 SYSCTL->RCGC0 指令启用并为 CAN0 模块提供时钟。RCGC0 寄存器中的位 24 是 CAN0 启用和时钟门控控制位。

- 23. 第 49 行和第 50 行中的代码用于将 PF3->PE0 配置为数字功能和输出引脚。

- 24. 第 51 行中的代码用于将 PB5 和 PB4 配置为复用功能引脚。

- 25. 在第 52 行，PB5 和 PB4 引脚被配置为 CAN0TX 和 CAN0RX 引脚。

- 26. 第 53 行和第 54 行中的代码将 PB5->PB0 配置为数字功能和输出引脚，但例外是 PB4 被配置为输入引脚，因为它连接到 CAN0RX 引脚以用作数据接收引脚。

- 27. 在第 55 行，调用由 TivaWare™ Peripheral Driver Library 提供的系统 API 函数 CANInit() 以初始化和配置 CAN0 模块。

- 28. 在第 56 行，通过使用 CAN0->BIT 指令访问并设置 0x34CF 来配置和设置 CAN0 比特率。有关此设置参数及其值的更多详细信息，请参阅第 10.2.5.6.1 节和相关示例。

- 29. 在第 57 行注册 CAN0 中断处理程序 CANInt_Handler()，并且通过在第 58 行调用 API 函数 CANIntEnable() 也启用了与 CAN0 相关的中断源。三个宏 CAN_INT_MASTER、CAN_INT_ERROR 和 CAN_INT_STATUS 代表三个中断源；第一个宏用于启用全局中断，第二个用于启用所有 CAN0 错误中断，第三个用于启用所有与 CAN0 相关的状态中断。

- 30. 在第 59 行启用中断控制器，但第 60 行中的代码不是必需的。

- 31. 初始化和配置后，通过在第 61 行调用 API 函数 CANEnable() 启用 CAN0 模块，它将开始其功能。

- 32. 用户定义的函数 SetMsgObj() 从第 63 行开始。此函数的目的是设置和配置传输和接收消息对象，使其准备好进行传输和接收。

- 33. 第 65 行到第 69 行中的代码用于配置传输消息对象，包括在第 65 行和第 66 行设置消息对象 ID 和掩码，在第 67 行启用传输消息对象以生成中断，在第 68 行为每个传输消息对象分配数据长度，以及在第 69 行将传输数据数组的起始地址分配给传输数据数组。

- 34. 第 70 行到第 74 行中的代码用于设置接收消息对象，包括与传输消息对象相似的配置。唯一的区别是宏 MSG_OBJ_USE_ID_FILTER 被分配给接收数据结构中的标志项，以使接收器能够使用消息对象 ID 作为过滤器来识别正确的传输消息对象。

- 35. 在第 75 行，调用系统 API 函数 CANMessageSet() 以设置接收消息对象的配置。宏 MSG_OBJ_TYPE_RX 用于指示此函数要配置的消息对象是接收消息对象。

- 36. 用户定义的函数 TransMsg() 从第 71 行开始。此函数的目的是传输消息对象。

```
void initCAN(void)
{
    SYSCTL->RCGC2 = 0x22;             // enable & clock PB & PF
    SYSCTL->RCGC0 = 0x10000000;       // enable & clock CAN0 module
    GPIOF->DEN = 0x40;                // PF1 ~ PF3 as digital pins
    GPIOF->DIR = 0x40;                // PF1 ~ PF3 as output pins
    GPIOF->PCTL = 0x00000000;         // set PF1 ~ PF3 as GPIO function pins
    GPIOB->PCTL = 0x88000000;         // set PB4 & PB5 as CAN0 pins
    GPIOB->DEN = 0x3F;                // PB 5 ~ PB0 as digital pins
    GPIOB->DIR = 0x2F;                // PB5, PB3 ~ PB0 output pins, PB4 input pin
    CANInit(CAN0_BASE);               // tseg2 = 1, tseg1 = 5, sjw = 4 = 1, BRP = 6 - 1
    CANBitRateSet(CAN0_BASE, CANIntHandler); // register interrupt handler
    CANIntRegister(CAN0_BASE, CANIntHandler);
    CANIntEnable(CAN0_BASE, CAN_INT_MASTER|CAN_INT_ERROR|CAN_INT_STATUS);
    CANIntEnable(CAN0);
    IntMasterEnable();
    CANEnable(CAN0_BASE);
}

void SendMsgObj(uint8_t *tdata, tCANMsgObject *sMsg, uint8_t *rdata, tCANMsgObject *rMsg)
{
    tMsgObj ui32MsgId = 1;
    tMsgObj ui32MsgLen = 0;
    tMsgObj ui32MsgFlag = MSG_OBJ_TX_INT_ENABLE;
    tMsgObj ui32MsgLen = sizeof(data);
    tMsgObj ui32MsgData = sdata;
    rMsg->ui32MsgID = 0;              // CAN msg ID = 0 for any message object
    rMsg->ui32MsgIDMask = 0;          // mask is 0 for any ID
    rMsg->ui32MsgFlags = MSG_OBJ_ID_FILTER;
    rMsg->ui32MsgLen = sizeof(rdata);
    rMsg->ui32MsgData = rdata;
    CANMessageSet(CAN0_BASE, 2, rMsg, MSG_OBJ_TYPE_RX);
}

void TransMsg(uint8_t *tData, tCANMsgObject *sMsg)
{
    int index;
    for (index = 0; index < 4; index++)
        sData[index] = ui8MsgData[index];
    CANMessageSet(CAN0_BASE, 1, sMsg, MSG_OBJ_TYPE_TX);
    sMsg->ui32MsgLen();
    sMsg->ui32MsgData = tData;
    GPIOF->DATA = 0x0; // set both red & blue LEDs on to indicate this error
}

void RecvMsg(uint8_t *rData, tCANMsgObject *rMsg)
{
    while(1)
    {
        if(rcvFlag == 1)
        {
            rMsg->ui32MsgData = rData;
            CANMessageGet(CAN0_BASE, 2, rMsg, 0);
            rcvFlag = 0;
            if(rMsg->ui32MsgFlags & MSG_OBJ_DATA_LOST)
            GPIOF->DATA = 0x2; // set red LED on to indicate this data lost
            break;
        }
    }
}
```

图 10.20. 第二部分到第五部分的详细代码。

