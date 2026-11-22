

```c
void clock_reset (void)
{
while(1)
{
OS_WAIT(0); // wait for /INT0
ctime.hour = 23;
ctime.min = 59;
ctime.sec = 50;
}
}
/**********************************************************************/
/* Task 4 'Blink' */
/**********************************************************************/
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_196_0.png)

```c
void BlinkTask (void)
{
    OS_PERIODIC_A(0,0,500);       /* Repeat every 500 ms */
while(1)
{
        LED = !LED;
        OS_WAITP();   // wait for the periodic interval
    }
}
/***********************************************************************/
/*
***********************************************************************/
//
// MAIN Routine
//

void main (void) {
    DISABLE_Watchdog ();
    SYSCLK_Init ();
    UART_Selector ();   /* Set up UART */
PORT_Init ();
OS_INIT_RTOS(TICK_TIMER);   /* initialise RTOS (Timer 0 interrupt), */
               /* variables and stack */
/* CREATE the 5 tasks */
OS_CREATE_TASK(CLOCK_SEC,clock_sec);
OS_CREATE_TASK(CLOCK_MIN,clock_min);
OS_CREATE_TASK(CLOCK_HOUR,clock_hour);
OS_CREATE_TASK(CLOCK_RESET,clock_reset);
OS_CREATE_TASK(BLINK,BlinkTask);
IT0 = 1;   // falling edge triggered
EX0 = 1;   // enable external 0 (/INT0) interrupt
```

```c
OS_RTOS_GO(0); /* Start the RTOS */

while (1)
{
    #ifndef SIMULATOR
    OS_CPU_IDLE(); /* Go to idle mode if doing nothing, to conserve energy */
#else
    ;
#endif
}
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_198_0.png)

## 参考文献

- Blaut, J. (2004). 8051 RTOS. 马耳他大学电气工程学士学位论文。
- Chew, M.T., & Gupta, G.S. (2005). 现场可编程混合信号微控制器嵌入式编程。Silicon Laboratories。
- Debono, P.P. (2013a). PaulOS：第一部分 – 8051 实时操作系统（第 1 版）。bookboon.com。
- Debono, P.P. (2013b). PaulOS：第二部分 – 8051 实时操作系统（第 1 版）。bookboon.com。
- Huang, H. (2009). 基于 C8051 的嵌入式系统设计。Stanford, CT, USA: Cengage Learning。
- Pont, M.J. (2002). 时触发式嵌入式系统模式：使用 8051 系列微控制器构建可靠的应用。Boston, Ma, USA: Addison-Wesley Longman Publishing Co., Inc.
- Schultz, T.W. (1999). 《C and the 8051》（第 II 卷）：构建高效应用。Upper Saddle River, NJ, USA: Prentice Hall PTR.
- Schultz, T.W. (2004). C and the 8051。Pagefree Publishing。
- Silicon Labs. (2003a). AN122 – “F02x” 系列的带注释“C”示例。Austin, TX, USA: Silicon Laboratories Inc.
- Silicon Labs. (2003b). C8051F020 数据手册。Austin, TX, USA: Silicon Laboratories Inc.

## 索引

### A
- 地址 18, 20, 26, 27, 28, 78, 79, 158, 204
- 区域 16, 18, 20, 21, 22, 23, 25, 44, 45, 50, 51, 78, 109, 130, 131

### B
- 可位寻址 23, 28, 80, 154, 162

### C
- 代码 7, 8, 13, 14, 16, 17, 24, 30, 45, 50, 55, 56, 62, 69, 76, 78, 79, 81, 84, 85, 100, 104, 105
- 协作式 7, 8, 43, 44, 45, 54, 83, 84, 204
- Crossbar 33, 34, 35, 36, 37, 38, 39, 40, 79, 168, 169, 180, 193, 204
- C 语言技巧 84

### D
- 描述 28, 49

### E
- EIE1 41, 157
- EIE2 41, 92, 108, 112, 157, 169
- EIP1 41, 157, 171
- EIP2 41, 108, 157, 171
- 外部 15, 17, 40, 97, 126, 166, 168, 169, 171, 190

### I
- IE 41, 81, 108, 155, 159
- 内部数据 15, 17, 19
- 中断 7, 20, 30, 40, 41, 43, 47, 50, 52, 70, 81, 84, 85, 108, 112, 136, 153, 172, 175, 204
- IP 41, 81, 108, 156, 159
- ISR 独立式 – PaulOS_F020 62

### M
- 模式 3 68, 172, 174, 175, 176, 177
- Mode 3 67, 172

### O
- 片上 15, 17
- 组织 7, 13, 14
- OS_CPU_DOWN() 61
- OS_CPU_IDLE() 61
- OS_CREATE_TASK(uchar tasknum, uint taskadd) 48, 49
- OSCXCN 28, 29, 156, 178, 179, 192
- OS_DEFER() 53, 54, 60
- OS_INIT_RTOS (uchar blank) 48, 49, 90
- OS_KILL_IT() 59
- OS_PAUSE_RTOS() 61, 62, 77
- OS_PERIODIC_A(min, sec, msec) 54
- OS_PERIODIC(Ticks) 54
- OS_RESUME_RTOS() 61, 62, 77
- OS_RESUME_TASK (uchar tasknum) 48, 49, 129
- OS_RTOS_GO(priority) 47
- OS_RUNNING_TASK_ID() 53
- OS_SCHECK 48, 49, 90, 114
- OS_SIGNAL_TASK (uchar tasknum) 48, 49
- OS_WAITI (uchar intrnum) 48, 49, 90
- OS_WAITP() 32, 54, 56
- OS_WAITS_A(M,S,ms) 61, 96
- OS_WAITS(ticks) 46, 57, 61
- OS_WAITT_A(M,S,ms) 61, 96
- OS_WAITT(ticks) 59, 61

### P
- PaulOS_F020 7, 8, 44, 47, 62, 64, 77, 84, 85, 86, 89, 91, 100, 102, 105, 106, 190
- OS_WAITP() 54
- 独立式 ISR 62
- PaulOS_F020.h 86, 89, 106, 190
- PaulOS_F020_Parameters.h 62, 86, 102
- PaulOS_F020 RTOS 7, 44, 47, 62, 64
- 陷阱 8, 78, 84
- PORT 33, 154, 155, 156, 157, 159, 168, 169, 176, 178, 180, 190, 192, 193, 198
- 编程 7, 8, 13, 14, 15, 24, 29, 54, 55, 68, 78, 83
- 编程 78, 200

### R
- RAM 大小 78
- 就绪 47, 109, 110, 115, 130, 131, 134, 153
- 寄存器组 18, 20, 62, 84
- 运行 8, 16, 28, 29, 31, 44, 45, 46, 47, 48, 49, 51, 57, 61, 62, 67, 68, 69, 71, 74, 76, 83, 87, 90, 100, 109, 113, 130, 131, 134, 135, 137, 172, 176, 190, 204

### S
- 串行 8, 23, 24, 27, 34, 41, 68, 69, 70, 71, 72, 74, 75, 77, 79, 80, 81, 122, 123, 139
- SFR 17, 18, 23, 24, 25, 26, 27, 28, 50, 61, 62, 78, 79, 81, 102, 103, 204
- SFRs 17, 19, 23, 24, 25, 26, 27, 28, 41, 62, 78, 79, 80, 81, 154, 162, 204
- 源代码清单 56, 79, 86
- 分割定时器 174
- 独立式 61, 62, 85, 90
- 独立式 ISR 61, 62, 85, 90
- Startup_PaulOS_F020.A51 86, 91, 100
- 系统时钟 28, 29, 30, 66, 79, 93, 178, 192
- 系统时钟 28, 79
- 系统命令 47

### T
- 技巧 8, 78

### U
- UART0 23, 24, 27, 33, 34, 38, 39, 64, 66, 67, 68, 71, 74, 75, 77, 80, 81, 94, 122, 139, 159, 160, 168, 171, 173, 174, 176, 180, 181, 182, 183, 185, 186, 187, 188, 189, 190, 191, 193, 194
- UART1 23, 38, 66, 67, 80, 81, 95, 126, 150, 151, 169, 170, 171, 180, 181, 182, 183, 185, 186, 188, 189, 190, 191, 193, 194, 195
- 用法 54, 55, 85, 180

### W
- 等待 28, 45, 46, 47, 48, 49, 50, 51, 53, 54, 55, 56, 57, 58, 59, 60, 66, 70, 75, 90, 93, 106, 109, 115, 116, 117, 118, 119, 121, 127, 129, 132, 134, 135, 152, 153, 190
- 看门狗定时器 29, 79, 170
- 看门狗定时器设置 79
- WDTCN 29, 30, 31, 32, 158, 179, 180, 193

### X
- XBR0 33, 34, 35, 36, 79, 157, 168, 180, 181, 184, 193
- XBR1 33, 34, 35, 36, 79, 157, 169, 193
- XBR2 33, 34, 35, 37, 38, 40, 79, 157, 169, 180, 181, 184, 193

## 尾注

- 1 这种资源分配灵活性是通过使用优先级交叉解码器实现的。请注意，无论端口 I/O 引脚是否已分配给数字外设或作为 GPIO 行为，其状态始终可以从其关联的数据寄存器中读取。
- 2 当中断同时被微控制器识别时（即同时发生），必须决定先服务哪个中断。如果所有这些中断都有相同的高/低优先级设置，控制器将遵循表 1-5 中显示的固定优先级顺序列来确定哪个应首先运行。如果中断不是同时发生，则优先级顺序列根本不起作用。在另一个相同高/低优先级设置的中断运行期间发生的中断，不得中断此正在运行的 ISR。
- 3 这个 RTOS 的主要结构来自 Thomas W. Schultz 所著、由 Prentice Hall 出版的书籍 "C and the 8051 – Building Efficient Applications – Volume II"（ISBN 0-13-521121-2）。在此书中，Schultz 教授讨论了两个实时内核的开发。第一个是 RTKS，我对其进行了修正并发展为 PaulOS 协作式 RTOS。第二个是 RTKB，我也对其进行了修正、修改并发展为 MagnoPS 抢占式 RTOS。书中编写的 RTKS 和 RTKB 两个操作系统均不完全功能，包含一些错误且缺少一些基本组件。我曾与 Schultz 教授通信，并将我的修改和程序最终版本发送给他，他在 Prentice-Hall 出版的《C and the 8051》第 3 版（ISBN 0-58961-237-X）中再次予以承认。因此，我特别感谢 Schultz 教授，他是我对 RTOS 兴趣日益增长的催化剂。
- 4 16 位 SFR 声明：某些 8051 衍生器件具有 16 位 SFR，它们通过在 SFR 内存中使用连续地址来指定 16 位值。例如，C8051F020 分别使用地址 0xCC 和 0xCD 作为定时器/计数器 2 的低字节和高字节。Cx51 编译器提供 sfr16 数据类型，以将两个 8 位 SFR 作为单个 16 位 SFR 访问（另见第 1.7 节）。
- 使用 sfr16 访问 16 位 SFR 仅在低字节地址位置紧挨着高字节之前（小端序）且低字节最后写入时才可行。低字节用作 sfr16 声明中的地址。例如：
- sfr16 ADC0 = 0xBE; // ADCOL 0BEh, ADCOH 0BFh */
- sfr16 T2 = 0xCCh; // T2L 0CCh, T2H 0CDh */
- sfr16 RCAP2 = 0xCA; // RCAP2L 0CAh, RCAP2H 0CBh */
- sfr16 RCAP4 = 0xE4; // RCAP4L 0E4h, RCAP4H 0E5h */
- 在这个示例中，ADC0、T2、RCAP2 和 RCAP4 被声明为 16 位 SFR，可以像下面这样使用：
- T2 = 0x1234; // 相当于 TH2 = 0x12 和 TL2 = 0x34

