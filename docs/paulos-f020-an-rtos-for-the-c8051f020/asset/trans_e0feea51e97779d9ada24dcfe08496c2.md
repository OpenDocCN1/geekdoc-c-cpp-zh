

在可根据应用需求更改的RTOS同步协议中，我们也选择在此点禁用被寻址从机的串行中断。这是因为串行中断被解释为时钟同步脉冲，只有能够中断所有从机的消息才会被视为如此。同一个从机可以清除其SM20位，然后向主机发送确认（始终作为第9位设置为0的11位字符），随后从机将等待来自主机的进一步数据传输。主机在收到被寻址从机的确认后，将根据应用需求向同一从机发送一个或多个数据字节（第9位仍为0）。在发送约定数量的数据字节后，被寻址从机将通过将其SM20位设置回1来恢复到地址监听模式。时钟之间的周期间隔必须足够长，以便完成3个字节的所有串行传输，并为从机（和主机）在时钟之间留出额外空闲时间，以便处理应用中与其他任务相关的其他工作。所有这些串行传输都将使用上述以及(Debono, 2013a, p. 107)中描述的UART 11位字节主从操作模式进行。本协议的更详细解释将在本章后续章节中给出。

![](img/916e12cdc2251a7cd262f5f07fa7bd16_69_0.png)

图 3-2 主机与两个从机之间用于同步RTOS的串行通信

简单·聪明

![](img/916e12cdc2251a7cd262f5f07fa7bd16_69_1.png)

## 我们将把您的简历转化为一次难得的机会

![](img/916e12cdc2251a7cd262f5f07fa7bd16_69_2.png)

您喜欢汽车吗？您希望成为成功品牌的一部分吗？我们将赏识并奖励您的热情与才华。请将您的简历发送给我们。它能带您去往何处，您将感到惊讶。

请在 www.employerforlife.com 上将您的简历发送给我们

点击广告以了解更多

## 3.2 主机

主机板的UART0初始化程序如图3-3所示

```
/***********************************************************************/
/* Initialise the F020 8051 UART for multi-processor comms operations */
/* For the MASTER, it will not run under interrupt control */
/* void mpUART0_Master_Init (unsigned long baudrate) */
/* */
/* ES0 = 0; // Disable Serial Interrupt */
/* */
/* For baud rates 1200 to 460800 use Timer 1 as the baud rate generator */
/* We use the 22.1184 MHz Crystal */
/* */
/* Setup serial port control register SCON0 = 0xDA, not under interrupt control */
/* Mode 3: 9-bit UART, using timer 1 */
/* SM0=1, SM1=0, SM2=0, REN = 1, TB8 = 1, RB8 = 0, TI0 = 1, RI0 = 0 */
/* 1 1 0 1 1 0 1 0 = DA hex */
/* */
/* A very fast baud rate might create problems when receiving data from the slaves, */
/* if we are using the diodes at the TXD pins of the slaves. */
/* Depends on diode quality. Length of cable also becomes critical. */
/* */
/* For the MASTER program, TB80 will be set to 1 when sending an address, */
/* and set to 0 when sending data. */
/* */
/* SCON0 = 0xDA; // SCON0: mode 1, 9-bit UART, see above */
/* TMOD &= 0x0F; // TMOD: timer 1, mode 2, 8-bit reload */
/* TMOD |= 0x20; // set Timer1 reload value for baud rate */
/* TH1 = -(SYSTEMCLK/baudrate/16UL); // start Timer1 */
/* TL1 = TH1; */
/* TR1 = 1; // Timer1 uses SYSCLK as time base */
/* TCON |= 0x10; // SMOD0 = 1 */
/* PCON |= 0x80; */
/* #message "Using Timer 1 for F020 UART0 baud rate generator as the RTOS slave tick" */
/* #message "UART0 running in 9-bit multi-processor comms mode." */
/* #message "Baud parameter in PaulOS_F020_Master_Parameters.h" */
/* */
/***********************************************************************/
```

图 3-3 主机UART0 9位模式初始化程序清单

多处理器通信串口的波特率通常设置为较高值，以免在发送或接收地址和数据字节时浪费太多时间。主机UART0不会在串行中断控制下运行，一旦将地址或数据加载到SBUF0，传输将立即开始。

图3-4列出了主机RTOS时钟定时器中断例程（根据所选TICK_TIMER定时器0、1、2或3溢出执行）中处理此协议所需的附加代码。这些附加代码用于发送地址（第8位[即第9位]设置为1），这会导致所有从机产生串行中断，从而触发从机中的RTOS中断例程。这是所有从机将同时接收到的RTOS同步信号。随后，主机在设定的超时时间内等待被寻址从机的确认，如果未收到确认，则将其标记为失效。收到该确认后，主机向被寻址从机发送一个数据字节（第8位[即第9位]设置为0），该字节可包含应用所需的任何信息。由于发送数据时第9位始终设置为零，因此该数据字节不会在任何从机中引起中断。

随后，该序列将针对下一个从机重复，以此类推，直到循环回到初始从机编号，无限重复‘轮询’。

```c
/******************************************************************
*                                                                   *
* Function name : RTOS_Timer_Int                                    *
*                                                                   *
* Function type : Scheduler Interrupt Service Routine               *
*                                                                   *
* Description   : This is the RTOS scheduler ISR. It generates system ticks and calculates
*                 any remaining         waiting and periodic interval time for each task.   *
*                                                                   *
* Arguments     : None                                            *
*                                                                   *
* Returns       : None                                            *
*                                                                   *
******************************************************************/
/*
#if (TICK_TIMER == 0)   /* If Timer 0 is used for the scheduler */
void RTOS_Timer_Int (void) interrupt 1 using 1
{
    uchar data k,s;        /* Timer 0 is used, s is the slave address */
    ulong data t;
    uchar data ldata q;    /* used for acknowledge timeout period */   */
    bit  data m0;

    TH0 = BASIC_TICK / 256;   /* Timer registers reloaded   */
TL0 = BASIC_TICK % 256;
#elif (TICK_TIMER == 1) /* If Timer 1 is used for the scheduler */
void RTOS_Timer_Int (void) interrupt 3 using 1
{
    uchar data k,s; /* Timer 1 is used */
    ulong data t; /* used for acknowledge timeout period */
    uchar data * idata q; /* for scheduling. */
    bit data On_Q;
}
TH1 = BASIC_TICK / 256; /* Timer registers reloaded */
TL1 = BASIC_TICK % 256;
#elif (TICK_TIMER == 2) /* If Timer 2 is used for the scheduler */
void RTOS_Timer_Int (void) interrupt 5 using 1
{
    uchar data k,s; /* Timer 2 is used */
    ulong data t; /* used for acknowledge timeout period */
    uchar data * idata q; /* for scheduling. */
    bit data On_Q;
}
TF2 = 0; /* Timer 2 interrupt flag is cleared */
#elif (TICK_TIMER == 3) /* If Timer 3 is used for the scheduler */
void RTOS_Timer_Int (void) interrupt 14 using 1
{
    uchar data k,s; /* Timer 3 is used */
    ulong data t; /* used for acknowledge timeout period */
    uchar data * idata q; /* for scheduling. */
    bit data On_Q;
}
TMR3CN &= ~TF3; /* Timer 3 interrupt flag is cleared */
#endif
// start of Master/Slave add-ons
// Master sends address (0 to NOOFSLAVES which is stored in parameters_master.h,
// incremented each time)
// Master receives ACK from the addressed slave
// Master sends a byte of data to this slave
/*********************************************************************/
// Add-on to send address to slaves - reply expected within timeout, for this version
// a range is from 0 to (NOOFSLAVES - 1)
// initially set to slave, when initialised
while(TI0 == 0) {
    TI0 = 1; master ready to load new character in SBUF0 for Tx
    TB80 = 1; // set bit 8 (9th bit), for address transmission
    TI0 = 0; // clear TI0 since we are going to transmit
    SBUF0 = s; // load character into SBUF0
    while(TI0 == 0) // TI0 will be set to one, once the transmission is ready
    while(TI0 == 0) // wait for transmission to finish.
/*********************************************************************/
// Add-on to receive acknowledgement from addressed slave
// If no acknowledgement is received within timeout period, then mark it with an * as dead
// t = 100000;
while((RI0) & (t != 0)) {--t;} // wait a while for acknowledgement within
// timeout period
if(RI0 == 1) // RI0 = 1, means received character in SBUF0
{
    RI0 = 0; // clear RI0
    ack[s] = SBUF0; // read acknowledgement from slave, stored in array
    // sorted and used also in application program
}
else if(t==0) // no acknowledgement received within timeout period
```

