

```c
#if OS_CFG_ISR_POST_DEFERRED_EN > 0u
    AppTS_Delta[15] = (CPU_TS_TMR)OSIntEnterTimeTickMax;
#endif

#if OS_CFG_STAT_TASK_EN > 0u
    AppTS_Delta[16] = (CPU_TS_TMR)OSStatTaskTimeTickMax;
#endif

#if OS_CFG_TMR_EN > 0u
    AppTS_Delta[17] = (CPU_TS_TMR)OSTickTaskTimeTickMax;
#endif

#if OS_CFG_ISR_POST_DEFERRED_EN > 0u
    AppTS_Delta[18] = (CPU_TS_TMR)OSIntExitTimeTickMax;
#endif

    AppTS_Delta[19] = (CPU_TS_TMR)OSIntDisTimeTimeMax;
    AppTS_Delta[20] = (CPU_TS_TMR)OSSchedLockTimeTickMax;

    AppTestTime_us = (CPU_INT16U)((CPU_FP32)AppTS_Delta[AppTestSel] * App_TS_to_us);
}
}
```

## 清单 6-2 AppTaskRx()

- L6-2(1) 从 CPU_TS_TMR 到微秒的转换因子是预先计算好的，以避免在执行所有测试的循环中进行除法运算。该值采用浮点数计算，因为频率不是整数倍。
- L6-2(2) 包含执行时间的表被清除（即初始化）。
- L6-2(3) AppTaskRx() 每 50 毫秒执行一次测试，即每秒 20 次测试。
- L6-2(4) AppTaskRx() 遍历 AppTestTbl[] 直到所有测试都执行完毕，并从头开始连续重新启动测试。
- L6-2(5) AppTaskRx() 将当前 AppTestTbl[] 条目的地址发送给 AppTaskTx()。AppTestTbl[] 中的索引作为消息大小发送。
- L6-2(6) AppTaskRx() 然后执行 AppTestTbl[] 中当前条目提供的“Rx”函数。
- L6-2(7) 执行时间（以 CPU_TS_TMR 为单位）被复制到 AppTS_Delta[] 数组的相应位置。
- L6-2(8) 计算测试的执行时间（以微秒为单位），以便 µC/Probe 可以显示它。AppTestSel 对应 µC/Probe 应用程序数据屏幕上的“拨盘”值。

AppTaskTx() 的代码如清单 6-3 所示。

```c
static void AppTaskTx (void *p_arg)
{
    OS_ERR      err;
    OS_MSG_SIZE msg_size;
    CPU_TS      ts;
    APP_TEST    *p_test;

    (void)p_arg;

    while (DEF_ON) {
        LED_Toggle(5);
        p_test = (APP_TEST *)OSTaskQPend((OS_TICK   )0,
                                         (OS_OPT   )OS_OPT_PEND_BLOCKING,
                                         (OS_MSG_SIZE *)&msg_size,
                                         (CPU_TS   *)&ts,
                                         (OS_ERR   *)&err);
        (*p_test->Tx)((CPU_INT08U)msg_size);
    }
}
```

## 清单 6-3 AppTaskTx()

- L6-3(1) AppTaskTx() 等待 AppTaskRx() 发送的消息。
- L6-3(2) 收到消息后，AppTaskTx() 执行 AppTestTbl[] 中当前条目的函数。“Tx”函数期望 AppTS_Start[]、AppTS_End[] 和 AppTS_Delta[] 中的索引，测量结果保存在此处。

## 6-4 摘要

本示例仅展示了 µC/OS-III 执行的性能测试的一小部分。

预留了四个空闲槽位（AppTS_Delta[11] 到 AppTS_Delta[14]）以扩展示例并添加更多性能测量。该数组假设值以 CPU_TS_TMR 单位存放。

使用 µC/Probe，可以显示应用程序任务的性能数据。但是，µC/Probe 试用版一次只能显示八个应用程序变量。µC/OS-III 变量没有限制，因为 µC/Probe 了解 µC/OS-III，µC/OS-III 许可证持有者可获得一份 µC/Probe 完整版的免费许可证，以便在不受任何限制的情况下使用所有可用功能。

## 电机驱动仿真

本章演示了由 PWM 信号控制的变频驱动（VFD）电机仿真，使用专用定时器和输出信号的快速傅里叶变换（FFT）。对于仿真，使用单个 PWM 输出，并对该输出进行滤波以产生频率在 50 到 200 Hz 之间的正弦波。正弦波的频率使用 YRDKRX62N 上的电位器或 µC/Probe 中的滑块对象进行调整。然后将正弦波馈送到 ADC。对 ADC 进行采样，并使用 FFT 计算频率。然后使用测得的频率来改变安装在 YRDKRX62N 上的 12 个 LED 的旋转频率。测得的频率还使用 µC/Probe 和板载 LCD 显示。

本示例演示以下特性：

- RX62N 的电机驱动能力
- FPU 密集型处理
- RX62N 快速、非内核感知 ISR
- µC/OS-III 的内置任务信号量
- µC/Probe 使用滑块写入变量
- 使用瑞萨的信号处理库 (SPL)

### 7-1 交流电机控制理论

演示的示例基于电机控制理论：变频驱动（VFD）。交流电机由交流电源驱动，电机速度由电源频率控制。通过改变供电频率，可以控制电机速度，这种驱动控制系统称为变频驱动。为了控制产生的转矩，供给驱动器的电压也受到控制。

在 VFD 应用中，交流电源通过由高电流驱动器（如 MOSFET（金属氧化物半导体场效应晶体管）或 IGBT（绝栅双极型晶体管））组成的桥电路生成并供给电机。通常，交流电机由三相交流信号驱动，每相有一对驱动器。因此，三相系统总共有六个高电流驱动器，如图 7-1 所示。

![](img/ef2060a572efd7e3a5e73acf821080ba_765_0.png)

图 7-1 VFD 电机控制

电机的每相都有一对晶体管。一对用于信号的正侧（A+、B+ 和 C+），一对用于负侧（A-、B- 和 C-）。一对晶体管中的两个晶体管（例如 A+ 和 A-）绝不能同时导通，否则会在电源轨之间产生短路，并肯定会导致桥路失效。由于晶体管通常不会以相同的速度开启和关闭，因此需要在一对晶体管中，一个晶体管关闭和下一个晶体管开启之间插入一些死区时间。在此期间，两个晶体管都不导通。

电机所需的交流波形在微控制器中使用脉冲宽度调制（PWM）生成。瑞萨 RX 微控制器特别适合电机驱动应用，因为具有 MTU2 等外设，MTU2 能够生成由总共六个输出组成的三相互补 PWM 信号。PWM 产生三个正弦波（电机将其视为滤波器），相位相差 120 度。MTU2 可以自动插入死区时间，还可以测量该死区时间，以便在运行期间进行调整，确保系统安全高效运行。MTU2 定时器比较匹配寄存器是缓冲的，这可以放宽 CPU 的中断响应时间，以便更新比较匹配值。瑞萨 RX 微控制器还提供 POE（端口输出使能）外设，可在受到外部源触发时关闭三相信号。因此，外部电路可以监控电机中的电流，如果发生问题，可以在不需要通过软件（如 ISR）的情况下关闭 MTU2 输出。

MTU2 PWM 输出用于生成正弦波。这些正弦波的频率控制交流电机的同步速度。VFD 电机的同步速度基本上取决于输入频率和定子极数，根据以下公式。

$$RPM = \frac{120 \times f}{p}$$

其中，“RPM”是电机转速（每分钟转数，RPM），“f”是交流电源频率（Hz），“p”是定子绕组极数。因此，带有 50Hz 到 200Hz（f）变频电源的 4 极电机（p）将以 1500 到 6000 RPM 的速度运行。

### 7-2 运行项目

启动 HEW 并打开以下工作区：

```
\Micrium\Software\EvalBoards\Renesas\YRDKRX62N\GNURX\GNURX.hws
```

如图 7-2 所示，右键单击 HEW 工作区左上角的 "uC/OS-III-Ex4"，然后选择 "设置为当前项目"。将出现一个消息框，询问是否保存会话设置中的修改。单击 "否" 以关闭消息框。HEW 将尝试连接到 YRDKRX62N 板载 J-Link，如第 4 章 "连接到目标" 第 717 页所述。连接到目标后，按 "F7" 键以确保项目已构建。项目构建完成后，单击 "是" 以确认下载模块。如果出现文件定位对话框，单击 "取消" 以关闭它。

