

## 清单 9.7 针对 DOS 上 µC/OS-II RTOS 的 DPP 应用程序的 BSP (文件 <qp>/qp/examples\80x86\uCOS2\tcpp101\1\dpp\bsp.c)

```
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"
#include "video.h"

/************************************************************/
(1) void ucosTask(void *pdata) {
    (void)pdata; /* avoid the compiler warning about unused parameter */
}

(2) QF_onStartup(); /* start interrupts including the clock tick, NOTE01 */

(3) for (;;) {
    OSTimeDly(OS_TICKS_PER_SEC/10); /* sleep for 1/10 s */
    if (kbhit()) { /* poll for a new keypress */
        uint8_t key = (uint8_t)getch();
        if (key == 0x1B) { /* is this the ESC key? */
            QF_publish(Q_NEW(QEvent, TERMINATE_SIG));
        }
        else { /* other key pressed */
            Video_printNumAt(30, 13 + N_PHILO, VIDEO_FGND_YELLOW, key);
        }
    }
}

/* ... */
void OSTimeTickHook(void) {
    QF_tick();
    /* add any application-specific clock-tick processing, as needed */
}

void OSTaskIdleHook(void) {
    /* put the MCU to sleep, if desired */
}
...
```

- (1) BSP 包含一个“原始”µC/OS-II 任务，其主要职责是启动中断，在 µC/OS-II 中，这必须仅在从 QF_run() 调用 OSStart() 函数后才能发生（参见 [Labrosse 02]）。

- (2) QF_onStartup() 回调函数启动中断，在此情况下与清单 9.4(6-9) 中相同。

- (3) 与任何常规任务一样，ucosTask() 必须调用某个阻塞 RTOS 函数。在此情况下，该任务在定时延迟上阻塞。

- (4) 每次任务唤醒时，它都会轮询键盘并检查用户是否按下了 Esc 键。如果是，µC/OS-II 任务会发布静态 TERMINATE 事件。此调用展示了如何从外部第三方代码生成 QP 事件。

- (5) QF_tick() 处理是从 µC/OS-II 钩子调用的。请注意，此特定的 µC/OS-II 移植使用“保存和恢复中断状态”策略（µC/OS-II 临界区类型 3）。这意味着即使 µC/OS-II 在中断锁定的情况下调用 OSTimeTickHook()，调用 QF 服务也是安全的。

- (6) 在类似 µC/OS-II 的抢占式内核下，转换到低功耗睡眠模式不需要原子性发生（而在非抢占式“原生”内核中则必须如此）。有关在抢占式内核下空闲处理的讨论，请参阅第 8 章第 8.3.6 节。

## 9.3.4 Linux

将 DPP 移植到 Linux 的代码位于目录 <qp>/qpc/examples \0x806\linux\gnu\dpp\. 该目录包含用于构建应用程序的 Makefile。您可以从控制台执行该应用程序，如图 9.8 所示。应用程序的实时行为取决于特权级别。如果以“超级用户”特权启动应用程序，QF 移植将使用 SCHED_FIFO 实时调度程序，并将活动对象线程的优先级设置为高（参见第 8 章第 8.4 节）。否则，应用程序将在默认的 SCHED_OTHER 调度程序下执行，对于活动对象或“计时器”任务没有明确的优先级概念。

![](img/7492738fd56bd2632c3f3134e0cf0873_505_0.png)

图 9.8: 在 Linux (Redhat 9) 上运行的 DPP 测试应用程序

清单 9.8 显示了 Linux 的 BSP。

```
Listing 9.8 BSP for the DPP application for Linux
(file <qp>/qpc/examples/80x86\\linux\\gnu\\dpp\\bsp.c)

#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

#include <sys/select.h>

....

Q_DEFINE_THIS_FILE
/* Local objects -----------------------------------------------------------*/
static struct termios l_tsav; /* structure with saved terminal attributes */
static uint32_t l_delay; /* limit for the loop counter in busyDelay() */

/*..........................................................................*/
/*! void *idleThread(void *me) { ... the expected P-Thread signature */
static void *idleThread(void *me) {
    for (;;) {
        struct timespec timeout = { 0 }; /* timeout for select() */
        fd_set con; /* FD set representing the console */
        FD_ZERO(&con);
        FD_SET(0, &con);
        timeout.tv_usec = 8000;
        /* sleep for the full tick or until a console input arrives */
        if (0 != select(1, &con, 0, 0, &timeout)) { /* any descriptor set? */
            char ch;
            read(0, &ch, 1);
            if (ch == '\x1B') { /* ESC pressed? */
                QP_Publish(Q_NEW(QEvent, TERMINATE_SIG));
            }
        }
    }
    return (void *)0; /* return success */
}
/* BSP_init(int argc, char *argv[]) { ... */
void BSP_init(int argc, char *argv[]) {
    printf("Dining Philosophers Problem example"
          "\nQEP v" QEP_VERSION "\n",
          QEP_getVersion(),
    QF_getVersion();
    if (argc > 1) {
        l_delay = atol(argv[1]);    /* set the delay from the argument */
    }
/* .................................................................... */
/* startup callback .................................................... */
void QF_onStartup(void) {
    struct termios tio;        /* modified terminal attributes */
    pthread_attr_t attr;
    struct sched_param param;
    ...
(5)    tcgetattr(0, &l_tsav);    /* save the current terminal attributes */
(6)    tcsetattr(0, 0);        /* obtain the current terminal attributes */
    tio.c_lflag &= ~(ICANON | ECHO);    /* disable the canonical mode & echo */
    tcsetattr(0, TCSANOW, &tio);    /* set the new attributes */
/* .................................................................... */
/* SCHED_FIFO corresponds to real-time preemptive priority-based scheduler */
/* NOTE: This scheduling policy requires the superuser privileges */
/* .................................................................... */
    pthread_attr_init(&attr);
    pthread_attr_setschedpolicy(&attr, SCHED_FIFO);
    param.sched_priority = sched_get_priority_min(SCHED_FIFO);
    pthread_attr_setschedparam(&attr, &param);
    pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
(7)    if (pthread_create(&idle, &attr, idleThread, 0) != 0) {
        /* Creating the p-thread with the SCHED_FIFO policy failed. */
        /* Most probably this application has no superuser privileges, */
        /* so we just fall back to the default SCHED_OTHER policy */
        /* and priority 0. */
        pthread_attr_setschedpolicy(&attr, SCHED_OTHER);
        param.sched_priority = 0;
        pthread_attr_setschedparam(&attr, &param);
(8)    Q_ALLEGE(pthread_create(&idle, &attr, idleThread, 0) == 0);
    }
    pthread_attr_destroy(&attr);
}
/* .................................................................... */
/* cleanup callback .................................................... */
void QF_onCleanup(void) {
    printf("^MBye Bye^M");
(9)    tcsetattr(0, TCSANOW, &l_tsav);    /* restore the saved terminal attributes */
    QS_EXIT();        /* perform the QS cleanup */
/* .................................................................... */
void BSP_displayPhilStat(uint8_t n, char const *stat) {
(10)    printf("Philosopher %2d is %s\n", (int)n, stat);
}
/*..........................................................................*/
void BSP_busyDelay(void) {
  uint32_t volatile i = l_delay;
  while (i-- > 0UL) {
  }
}
/*..........................................................................*/
void Q_onAssert(char const Q_ROM * const Q_ROM_VAR file, int line) {
  QFprintf(stderr, "Assertion failed in %s, line %d", file, line);
(11)  QF_stop();
}
```

- (1) Linux 控制台的标准配置不允许异步收集用户按键。终端模式可以更改，但退出时需要恢复。BSP 使用局部变量 l_tsav 保存终端设置。

- (2) BSP 包含一个“原始”POSIX 线程 idleThread()，其主要职责是轮询控制台以获取异步输入，并在用户按下 Esc 键时终止应用程序。

- (3) idleThread() 使用 select() POSIX 调用作为主要阻塞机制。

- (4) idleThread() 在检测到 Esc 键按下时生成并发布 TERMINATE 事件。

- (5) 启动时，终端属性被保存到静态变量 l_tsav 中。

- (6) 关闭终端的规范模式，以允许异步收集按键。

- (7) 空闲线程首先使用实时 SCHED_FIFO 调度策略和最低可能优先级创建。使用 SCHED_FIFO 策略需要“超级用户”特权，如果在没有这些特权的情况下启动应用程序，可能会失败。

- (8) 如果在 SCHED_FIFO 下创建线程失败，则在默认的 SCHED_OTHER 策略下创建线程。这次，线程必须成功创建；否则，应用程序无法继续，因此会触发断言。

- (9) 清理回调函数恢复保存的终端属性。

