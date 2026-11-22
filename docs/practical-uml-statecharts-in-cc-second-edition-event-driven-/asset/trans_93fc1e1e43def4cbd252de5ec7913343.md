
清单 9.5 带有“原生”内核的裸机 Cortex-M3 上 DPP 应用程序的 BSP（文件 <qp>\<qp>\examples\cortex-m3\vanilla\iar\pp-ev-lm3s811\bsp.c）
```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

(1) #include "hw_ints.h" /* other Luminary Micro driver library include files */
   ...
   /* Local-scope objects -----------------------------------------------*/
   static uint32_t l_delay = 0UL; /* limit for the loop counter in busyDelay() */
   ...
   ...
   ...
(2) void ISR_SysTick(void) {
       QF_tick(); /* process all armed time events */
       /* add any application-specific clock-tick processing, as needed */
   }
   ...
   ...
   void BSP_init(int argc, char *argv[]) {
       (void)argc; /* unused: avoid the compiler warning */
       (void)argv; /* unused: avoid the compiler warning */
       ...
       /* Set the clocking to run at 20MHz from the PLL. */
(3)    SysCtlClockSet((SYSCTL_SYSDIV_10 | SYSCTL_USE_PLL |
                       SYSCTL_OSC_MAIN | SYSCTL_XTAL_6MHZ));
       ...
       /* Enable the peripherals used by the application. */
(4)    SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOA);
       SysCtlPeripheralEnable(SYSCTL_PERIPH_GPIOC);
       ...
       /* Configure the LED, push button, and UART GPIO pins as required. */
(5)    GPIODirModeSet(GPIO_PORT_BASE, GPIO_PIN_0 | GPIO_PIN_1,
                       GPIO_DIR_MODE_IN);
       GPIODirModeSet(GPIO_PORT_BASE, PUSH_BUTTON, GPIO_DIR_MODE_IN);
       GPIODirModeSet(GPIO_PORT_BASE, USER_LED, GPIO_DIR_MODE_OUT);
       GPIOPinWrite(GPIO_PORT_BASE, USER_LED, 0);
       ...
       /* Initialize the OSRAM OLED display. */
(6)    OSRAMInit();
(7)    OSRAMstringDraw("Dining Philos", 0, 0);
(8)    OSRAMstringDraw("0, 1, 2, 3, 4, 0, 1");
       ...
       /* BSP_displayPhilStat() */
       void BSP_displayPhilStat(uint8_t n, char const *stat) {
           char str[2];
           str[0] = stat[0];
           str[1] = '\0';
           OSRAMstringDraw(str, (3*6+n + 6), 1);
       }
/*********************************************************************
* void BSP_busyDelay(void) {
    uint32_t volatile i = l_delay;
    while (i-- > 0UL) {    /* busy-wait loop */
    }
}
/*********************************************************************
* void QF_onStartup(void) {
    /* Set up and enable the SysTick timer. It will be used as a reference
     * for delay loops in the interrupt handlers. The SysTick timer period
     * will be set up for BSP_TICKS_PER_SEC.
     */
SysTickPeriodSet(SysCtlClockGet() / BSP_TICKS_PER_SEC);
SysTickEnable();
IntPrioritySet(FAULT_SYSTICK, 0xC0);    /* set the priority of SysTick */
SysTickIntEnable();    /* Enable the SysTick interrupts */
QF_INT_UNLOCK(dummy);    /* set the interrupt flag in PRIMASK */
}
/*********************************************************************
* void QF_onCleanup(void) {
*/
void QF_onIdle(void) {    /* entered with interrupts LOCKED, see NOTE001 */
    /* toggle the User LED on and then off, see NOTE002 */
    GPIOPinWrite(GPIO_PORTG_BASE, USER_LED, USER_LED);    /* User LED on */
    GPIOPinWrite(GPIO_PORTG_BASE, USER_LED, 0);    /* User LED off */
}
#ifdef NDEBUG
    /* Put the CPU and peripherals to the low-power mode.
     * you might need to customize the clock management for your application,
     * see the datasheet for your particular Cortex-M3 MCU.
     */
#endif /* NDEBUG */
QF_INT_UNLOCK(dummy);    /* always unlock the interrupts */
}
/*********************************************************************
* void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line) {
    (void)file;    /* avoid compiler warning */
    (void)line;    /* avoid compiler warning */
    QF_INT_LOCK(dummy);    /* make sure that all interrupts are disabled */
    for (;;) {    /* NOTE: replace the loop with reset for the final version */
    }
/* error routine that is called if the Luminary library encounters an error */
void error_(char *pcFilename, unsigned long uline) {
    Q_onAssert(pcFilename, uline);
}
}
```

- (1) Cortex-M3 的 BSP 依赖于随 EV-LM3S811 开发板提供的 Luminary Micro 驱动程序库。

- (2) 如第 8 章第 8.2.3 节所述，Cortex-M3 中的 ISR 只是常规 C 函数。系统时钟滴答由专为此目的设计的 Cortex-M3 SysTick 中断实现。请注意，Cortex-M3 进入 ISR 时中断处于解锁状态，因此在调用 QF 服务（例如 QF_tick()）之前无需解锁中断。

- (3-5) 板级初始化包括启用 DPP 应用程序使用的所有外设。

- (6-8) 图形 OLED 显示驱动程序已初始化，屏幕已为 DPP 应用程序做好准备。

- (9) 哲学家状态的输出实现为在屏幕上绘制一个字母（参见图 9.6）。请注意，输出仅发生在 Table 主动对象的上下文中。

- (10) 启动时，设置硬件系统时钟滴答速率。

- (11) 启用系统时钟滴答硬件。

- (12) Cortex-M3 在硬件中对所有中断进行优先级排序，强烈建议显式设置应用程序使用的每个中断的优先级。Cortex-M3 在字节的三个最高有效位中表示 ISR 优先级，其中 0xE0 为最低，0x00 为最高硬件优先级。优先级 0xC0 对应系统中的第二低优先级。

- (13) 在硬件中启用系统时钟滴答中断。

- (14) 已启用中断。

- (15) 运行在 EV-LM3S811 开发板上的 DPP 应用程序在“裸机”上运行，没有可返回的操作系统。在这种情况下，不使用清理回调。

- (16-18) 在第 8.2.4 节中，我已经讨论了运行在 Cortex-M3 上的“原生”内核的空闲处理。

- (19) 断言处理程序在 DPP 应用程序中进入永久循环。您需要将此循环替换为故障安全关机，随后可能在应用程序的生产版本中执行复位。

- (20) 函数 __error__() 用于 Luminary Micro 驱动程序库内部。该函数与 Q_onAssert() 具有相同的目的和签名。

## 9.3.3 µC/OS-II

带有 µC/OS-II RTOS 的 DPP 移植到 80x86 的代码位于目录 <cpp>\qpc\examples\80x86\ucos2\tcpp101\l\dpp\ 中。该目录包含用于构建应用程序的 make.bat 批处理文件。您可以通过双击 dbg\, rel\ 或 spy\ 子目录中的可执行文件来运行 DPP 应用程序。图 9.7 显示了 DPP 可执行文件生成的输出。

![](img/7492738fd56bd2632c3f3134e0cf0873_502_0.png)

图 9.7: 在 µC/OS-II v2.86 之上的 DOS 控制台中运行的 DPP 测试应用程序。

如清单 9.6 所示，对于 µC/OS-II，您需要修改 main.c 源文件以提供主动对象任务的私有堆栈。这是传统抢占式内核所需 RAM 使用量中的一项大宗开销。您还需要创建一个专用的 µC/OS-II 任务来启动中断，如 Micro-C/OS-II 书籍 [Labrosse 02] 中所述。清单 9.7 显示了 µC/OS-II 钩子（回调）的定制，以调用 QF 时钟滴答处理。

清单 9.6 带有 µC/OS-II RTOS 的 DOS 上 DPP 应用程序的 main() 函数（文件 \qp\qp\examples\80x86\ucos2\tcpp101\l\dpp\main.c）
```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
/* --------------------------------------------------------------- */
/* Local-scope objects ------------------------------------------- */
(1) static OS_STK i_philoStk[N_PHILO] [256]; /* stacks for the Philosophers */
(2) static OS_STK i_tableStk[256]; /* stack for the Table */
(3) static OS_STK i_ucosTaskStk[256]; /* stack for the ucosTask */
/* --------------------------------------------------------------- */
int main(int argc, char *argv[]) {
    ...
    for (n = 0; n < N_PHILO; ++n) {
(4)     QActive_start(AO_Philo[n],
        i_philoQueueSto[n], Q_DIM(i_philoQueueSto[n]),
        i_philoStk[n], sizeof(i_philoStk[n]), QEvent *)0);
    }
(5)     QActive_start(AO_Table, (uint8_t) (N_PHILO + 1),
        i_tableQueueSto, Q_DIM(i_tableQueueSto),
        i_tableStk, sizeof(i_tableStk), QEvent *)0);
    /* create a uC/OS-II task to start interrupts and poll the keyboard */
(6)     OSTaskCreate(ucosTask,
        (void *)0,
        &i_ucosTaskStk[Q_DIM(i_ucosTaskStk) - 1], /* pdata */
        0); /* the highest uC/OS-II priority */
    QF_run(); /* run the QF application */
    return 0;
}
```

- (1-3) 您需要为应用程序中使用的所有 µC/OS-II 任务静态分配私有堆栈。在此，我将所有堆栈都超大地设置为 256 个 16 位堆栈条目（参见 µC/OS-II 移植文件 os_cpu.h 中 OS_STK 的定义）。但是，µC/OS-II 允许每个堆栈具有不同的大小。

- (4-5) 堆栈存储通过 QActive_start() 函数的 stkSto 和 stkSize 参数传递给主动对象。

- (6) 我还创建了额外的“原始”µC/OS-II 任务 ucosTask()，它启动所有中断并轮询键盘以确定何时终止应用程序。ucosTask() 函数的主体在清单 9.7 中显示。
