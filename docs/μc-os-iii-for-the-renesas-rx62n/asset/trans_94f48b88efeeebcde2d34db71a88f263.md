

19-4(13) 如果音频流处于缓冲模式且音频缓冲队列中的元素数量大于缓冲阈值，则激活播放。

19-4(14) 数据传输控制器（DTC）使用音频缓冲队列中的第一个元素进行初始化。

19-4(15) 通过启用数据传输控制器（DTC）来激活播放。

清单 9-5 显示了在每次 DTC 传输完成时调用的音频回调函数。

```
void AudioCallbackHandler (void)
{
    AUDIO_BUF *p_buf;
    AUDIO_BUF *p_buf_next;
    OS_ERR   os_err;

    if (AudioBuf_Q_Entries > 0u) {
        p_buf = AudioBuf_Q_HeadPtr;
        if (AudioBuf_Q_Entries > 1u) {
            p_buf_next = p_buf->NextPtr;                    (1)
            DTC_SetXfer(p_buf_next);                        (2)
            DTC_IntAck();                                   (3)
            AudioBuf_Q_HeadPtr = p_buf_next;                (4)
        } else {                                            (5)
            AudioBuf_Q_HeadPtr = (AUDIO_BUF *)0;
            AudioBuf_Q_TailPtr = (AUDIO_BUF *)0;
            AudioStream_Buffering = DEF_TRUE;
            if (AudioStream_State == AUDIO_STREAM_CLOSING) { (6)
                AudioStream_State = AUDIO_STREAM_CLOSED;
                OSSemPost(&AudioStream_ClosedSem,
                          OS_OPT_POST_FLAG,
                         &os_err);
            }
        }
        DTC_Dis();                                          (7)
    }
    AudioBuf_Q_Entries--;
    AudioBuf_Abort(p_buf);                                  (8)
}
```

- 19-5(1) 与 DTC 传输完成相关的音频缓冲区是音频缓冲队列的头部。
- 19-5(2) 如果音频缓冲队列中有多个元素，则音频缓冲队列中的下一个缓冲区必须准备好由 DTC 传输。
- 19-5(3) DTC 使用音频缓冲队列中的下一个元素进行初始化。
- 19-5(4) 确认 DTC 中断以激活下一次传输。
- 19-5(5) 如果音频缓冲队列中只有一个元素，则清空队列并启用音频流缓冲。
- 19-5(6) 如果音频流状态设置为 'closing' 状态，则状态更改为 'closed' 并发布 'Stream Close Signal' 信号量。
- 19-5(7) DTC 被禁用。
- 19-5(8) 通过调用 AudioBuf_Abort() 将与 DTC 传输完成相关的音频缓冲区返回到空闲音频缓冲池。

## 9-14 摘要

得益于 MTU 和 DTC 等外设，RX62N 在音频播放等应用特定角色中表现出色。MTU 生成用于音频输出的 PWM 波形，从而避免了对数字模拟转换器（DAC）的需求。DTC 允许在无需 CPU 干预的情况下在内存与外设之间双向传输数据，从而减少了这些操作原本会对应用程序造成的开销。

瑞萨电子公司（REC）ADPCM 库帮助用户快速上手本示例等应用程序。在本音频播放器应用程序中使用 ADPCM 演示了压缩在减少通信带宽和存储所需空间方面的优势。

有几个有趣的数字信号处理练习可以进一步扩展本示例应用程序：

- 滤波：从文件读取音频样本后，可以将其传递给滤波函数以操纵其值。滤波应用示例包括自动调整音量（自动增益控制）、均衡、立体声流中的人声消除、噪声消除、回声、混响和音调转换等。

- 效果：音频样本也可以作为不一定操纵样本值的滤波函数的输入。此类滤波函数可用于创建例如使用评估板 LED 的可视化效果。快速傅里叶变换可以提供频率箱，阈值检测器可以启用或禁用每个 LED。使用一系列带通无限冲激响应（IIR）滤波器并保持信号能量的运行平均值，也可以实现类似结果。

本示例应用程序的其他增强功能可以包括：

- 解码：音频播放器示例可以扩展以支持其他音频格式，例如 MPEG Layer-3（MP3）。

- 流式传输：使用示例应用程序中提供的 TCP/IP 堆栈，TCP 或 UDP 服务器可以将传入的有效载荷重定向到音频管理器。

## RX600 的 µC/OS-III 移植

本附录描述了 µC/OS-III 对瑞萨 RX600 架构的适配（这称为移植）。该移植由 Micrium/Renesas 完成，这些文件大多数情况下不需要更改。瑞萨 RX600 移植适用于所有 RX600 MCU。

移植文件位于以下目录：

```
\Micrium\Software\uCOS-III\Ports\Renesas\RX600\HEW
\Micrium\Software\uCOS-III\Ports\Renesas\RX600\GNU\RX
```

RX600 的 µC/OS-III 移植文件包含四个文件：

- OS_CPU.H
- OS_CPU_C.C
- OS_CPU_A.INC
- OS_CPU_A.SRC

上述移植文件的内容将在以下各节中详细说明。关于内核感知与非内核感知中断处理程序的说明在第 A-7 节第 855 页。最后一节描述了如何编写 ISR 以满足 µC/OS-III 的要求。

RX600 程序员模型在第 2 章“瑞萨 RX600 MCU”第 675 页中介绍，本附录假设读者已熟悉该模型。

## A-1 OS_CPU.H

OS_CPU.H 包含特定于处理器和实现的 #define 常量、宏和 typedef。OS_CPU.H 如清单 A-1 所示。

```
#ifndef OS_CPU_H                                    (1)
#define OS_CPU_H
#ifdef OS_CPU_GLOBALS                               (2)
#define OS_CPU_EXT
#else
#define OS_CPU_EXT  extern
#endif

/*
*********************************************************************************************************
*                                               MACROS
*********************************************************************************************************
*/

#if    OS_CFG_TS_EN == 1u
#define OS_TS_GET()              (CPU_TS)CPU_TS_Get32()    (3)
#else
#define OS_TS_GET()              (CPU_TS)0u
#endif

/*
*********************************************************************************************************
*                                               PROTOTYPES
*********************************************************************************************************
*/

void   OSCtxSw                 (void);                (4)
void   OSIntCtxSw              (void);
void   OSStartHighRdy          (void);

void   OS_CPU_TickInit(void);                         (5)

#endif
```

- LA-1(1) 这是典型的多重头文件包含保护。
- LA-1(2) OS_CPU_GLOBALS 和 OS_CPU_EXT 允许声明特定于此移植的全局变量。RX600 移植目前未定义任何移植特定变量。
- LA-1(3) 时间戳通过调用 µC/CPU 函数 CPU_TS_Get32() 获得，该函数返回 32 位自由运行计数器的值，即使仅可用 16 位硬件定时器也是如此（参见附录 B，瑞萨 RX600 的 µC/CPU 移植）。
- LA-1(4) 强制性 µC/OS-III 函数的原型。
- LA-1(5) 负责初始化 µC/OS-III 使用的定时器的函数原型。该函数在板级支持包（BSP）中定义。

任务级上下文切换由软件中断执行。软件中断指令的行为几乎与中断完全相同，只不过它是由代码同步调用的。软件中断处理程序由 OS_CPU_A.SRC 中的 OSCtxSw() 实现。

瑞萨 RX 和 GNU RX 编译器的任务级上下文切换宏定义如清单 A-2 所示。

| 编译器 | 定义 |
|---|---|
| 瑞萨 RX 编译器 | `#Define OS_TASK_SW() int_exception(1) /* Renesas RX Compiler */` |
| GNU RX 编译器 | `#Define OS_TASK_SW() _builtin_rx_int(1) /* GNU RX Compiler */` |

清单 A-2 任务级上下文切换宏

