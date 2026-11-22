

```c
unsigned int i;             // delay counter
OSCXCN = 0x67;              // start external oscillator with
                            // 22.1184MHz crystal
for (i=0; i < 256; i++) ;   // wait for oscillator to start
#ifndef SIMULATOR
    while ((OSCXCN & 0x80) ); // Wait for crystal osc. to settle
#endif
    OSCICN = 0x88;          // not required during simulation
                            // select external oscillator as SYSCLK
                            // source and enable missing clock
                            // detector
}
// DISABLE_Watchdog
// Disables the watchdog timer
void DISABLE_Watchdog (void)
{
    EA = 0;
    WDTCN = 0xDE;
    WDTCN = 0xAD;
    EA = 1;
}
// PORT_Init
// Configure the Crossbar and GPIO ports
void PORT_Init (void)
{
    XBR0     = 0x04;        // Enable UART 0
    XBR1     = 0x00;
    XBR2     = 0x40;        // Enable crossbar and weak pull-ups
    PMDOUT   = 0x01;        // enable TX0 as a push-pull output
    P1MDOUT |= 0x40;        // enable P1.6 (LED) as push-pull output
}
/******************************************************************/
/* Task 0 'Blink'
*******************************************************************/
void BlinkTask (void)
{
    OS_PERIODIC_A(0,500);   /* Repeat every 500 ms */
    while(1)
{
        LED = !LED;
        OS_WAIT();
    }
}
/******************************************************************/
/* Task 1 'clock'
*******************************************************************/
void clock (void)
{
    OS_PERIODIC_A(0,1,0);    /* Repeat every 1 second */
    while (1)                {   /* clock is an endless loop   */
        if (ctime.sec == 60) {  /* calculate the second   */
            ctime.sec = 0;
            if (ctime.min == 60) { /* calculate the minute */
                ctime.min = 0;
                if (ctime.hour == 24) { /* calculate the hour */
                    ctime.hour = 0;
                }
            }
        }
    }
    printf ("Clock Time: %02bu:%02bu:%02bu\r",
            ctime.hour, ctime.min, ctime.sec); /* display time */
    OS_WAITP();           /* wait for 1 second */
}
//////////////////////////////////////////////////
// MAIN Routine
//////////////////////////////////////////////////
void main (void) {
    DISABLE_Watchdog ();
    SYSCLK_Init ();
    SetUpUART (0, 115200, 1); /* Set up UART 0, at 115200 baud using Timer 1 */
    PORT_Init ();
    OS_INIT_RTOS();           /* initialise RTOS, variables and stack */
    OS_CREATE_TASK(0,BlinkTask);   /* CREATE task   */
    OS_CREATE_TASK(1,clock);
    OS_RTOS_GO(0);            /* Start multitasking, no priorities */
    while (1) {
        #ifndef SIMULATOR
        OS_CPU_IDLE ();       /* Go to idle mode if doing nothing, to conserve energy */
        #else
        #endif
    }
}
```

LED 闪烁由 Task 0 或 ‘BlinkTask’ 例程处理。请注意，任何任务都必须编写为无限例程。在此示例中，任务被声明为周期性任务，使用 OS_PERIODIC_A() 命令，该命令位于无限循环之外，因此仅在开始时执行一次。在 ‘while(1)’ 无限循环中，LED 仅被简单地开/关切换，然后任务被放入等待队列，通过发出 OS_WAITP() RTOS 命令等待周期间隔过去。

第二个任务是 ‘clock’ 任务，同样每秒运行一次。无限循环负责更新秒、分钟和小时，并通过 UART0 发送 ‘Clock Time.’ 字符串。实际的 UART0 设置未在此列出，但可在附录 B.2 UART0 和 UART1 中找到。

‘main’ 例程禁用看门狗定时器，初始化系统时钟、UART0 和 RTOS。然后它创建任务，并通过启动 RTOS 来启动多任务处理。主程序随后简单地在空闲状态中循环。

## 3 主 – 从 RTOS

### 3.1 多控制器 RTOS

多个微控制器可以联网在一起，每个微控制器运行自己的 RTOS，但同时它们都将同步在一起。一个控制器将充当主控，其余所有控制器将是从控。主控的发送引脚将连接到所有从控的接收引脚，而从控的发送引脚将连接到主控的接收引脚（通常通过二极管）。图 3-2 所示的图纸表示两个从控连接到主控的情况。从控的数量可以根据需要增加。

![](img/916e12cdc2251a7cd262f5f07fa7bd16_66_0.png)

图 3-1 使用 UART 同步其 RTOS 的联网微控制器

主控与从控微控制器之间的串行传输用于同步运行在从控上的独立 RTOS 与运行在主控板上的 RTOS。UART 具有一种专门用于此类板级联网的特殊模式。UART 的模式 2（波特率由振荡器频率决定）和模式 3（波特率由定时器溢出决定）提供使用 11 位进行的异步全双工多处理器通信，这 11 位由 1 个起始位、8 个数据位、1 个可编程的附加第 9 位和 1 个停止位组成。模式 3 使用更频繁，因为通过向定时器加载正确的寄存器重装载值，可以轻松将波特率编程为标准波特率之一。为作此说明，我们将使用 UART0（UART1 不支持模式 2）。

第 9 位可以通过编程寄存器 SCON0 中的 TB8 位设置为 ‘1’ 或 ‘0’。此外，SCON0 中的另一位称为 SM20，置位后可在模式 2 或 3 中启用多处理器通信。从控板通常会在模式 3 下编程并启用 UART0 中断。当 SM20 设置为 ‘1’ 时，仅当接收到的第 9 位为 ‘1’ 时，接收器中断标志 RI0 才会置位。这种特定行为正是使该模式非常适合多处理器通信（尤其是在我们的用例中用于同步 RTOS）的原因。通常，第 9 位为 1 表示地址字节，而 0 表示数据字节。网络协议最好通过以下要点来解释：

- 主控和所有从控都将以相同的波特率编程为模式 3。
- 所有从控最初都会设置为 SM20 为 1，以便处于所谓的地址监听模式，并启用其串行 UART0 中断。在此设置下，仅当且当从控接收到第 9 位设置为 1 的字符时，它们的 RI0 才会置位（表示串行中断请求）。
- 主控 UART0 的 SM20 位将被清零为 0，且它不会在串行中断下运行。
- 每个从控都有一个不同的地址，存储在某个变量中。
- 主控指导从控的活动，因此发起传输。
- 主控将其第 9 位设置为 1，并通过发送地址（通常是循环中第一个从控的地址）来启动网络协议。

![](img/916e12cdc2251a7cd262f5f07fa7bd16_67_0.png)

- 所有从控都将接收此地址并都会请求串行中断。随后，它们各自的串行 ISR 将检查并比较接收到的地址字节与其自身存储的地址。
- 只有地址与接收到的地址一致的从控才会将其自身的 SM20 位清零为 0。从此时起，即使接收到的第 9 位为 0，其 RI0 仍会置位。如果串行中断仍保持启用，那么从此时起，只有这个特定的从控会因任何接收到的字节而被“串行中断”，即使数据字节的接收第 9 位为 0。其他从控仍会期待一个第 9 位设置为 1 的地址。
- 在大多数协议中，被寻址的从控通常会随后向主控发送一个确认字节，作为第 9 位设置为 0 的 11 位字符。
- 主控随后可以向该从控发送任何所需的数据字节，始终将第 9 位清零（=0），以便其他未被寻址的从控不会收到任何串行中断请求。
- 主控将在数据传输结束时发送一个特殊的预先约定的结束消息字符，例如 ‘S’ 或 ‘E’，或者发送先前约定的数据字节数量。
- 一旦被寻址的从控接收到结束消息字符或约定的数据字节数量，它就会将其 SM20 重新设置为 1，以准备接收主控发送的下一个地址字节。
- 主控随后可以通过发送下一个从控地址（同样将第 9 位设置为 1）来重新启动序列。

对于我们特定的 RTOS 同步用例，对上述协议做了一些小幅修改。主控 RTOS 将在其自身定时器生成的时钟滴答下运行。其自身的 RTOS 定时器中断例程将包含一些附加代码，以便通过串行链路向从控发送和接收字节（或消息）。另一方面，从控的时钟滴答中断例程将与串行中断相关联。如图 3-2 所示的消息序列，这是对 (Pont, 2002, 第 27 章) 在时间触发应用方面的优秀书籍中描述的方法的略有不同的改编。在每个主控时钟滴答时，主控将发送一个从控的地址（每个时钟滴答时从控地址编号都会变化）。所有从控都将接收此地址，它们各自的 UART 设置将生成一个中断，该中断将用作其 RTOS 时钟滴答生成例程。因此，所有从控的 RTOS 都将彼此同步，但相对于主控它们会延迟一个字节运行，因为串行中断在接收到一个字节后发生，而主控的时钟滴答是在它发送地址之前生成的。

