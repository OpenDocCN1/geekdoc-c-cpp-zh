

- (15) 我在状态机中添加了对函数 BSP_busyDelay() 的调用，以人为延长 RTC 处理时间。函数 BSP_busyDelay() 在计数循环中忙等待，而你可以从命令行或通过调试器调整此循环的迭代次数。这种技术让我能够增加各种抢占的概率，从而帮助我使用 DPP 应用程序对各种 QP 端口进行压力测试。

- (16,18,19) Table 状态机大量使用断言来监控 DPP 应用程序的正确执行。例如，在第 (19) 行，刚吃完饭的哲学家的两把叉子必须都被使用。

- (17) 向屏幕输出是一项 BSP（板级支持包）操作。不同的 BSP 以不同方式实现此操作，但 Table 状态机的代码无需更改。

- (20,21) Table 主动对象可能在单个 RTC 步骤中发布两个事件。

- (22) 在接收到 TERMINATE 事件后，Table 主动对象调用 QF_stop() 来停止 QF 并返回到底层操作系统。

哲学家主动对象并未带来本质上新的技术，因此我在此不重复 philo.c 文件的清单。我想提到的关于哲学家的唯一有趣方面是，所有五个哲学家主动对象都是同一主动对象类的实例。哲学家状态机也使用少量断言来根据问题规范监控应用程序的正确执行。

## 9.2.5 步骤 5：初始化和启动应用程序

大部分系统初始化和应用程序启动都可以以与平台无关的方式编写。换句话说，你可以为许多 QP 端口的 DPP 应用程序使用基本相同的 main() 函数。

通常，你从 main() 启动所有主动对象。QActive_start() 函数的签名迫使你在启动时对每个主动对象做出几个重要决定。首先，你需要决定主动对象的相对优先级。其次，你需要决定为每个主动对象预分配的事件队列的大小。队列的正确大小实际上与优先级相关，我将在即将到来的第 9.4 节中讨论这一点。第三，在某些 QF 端口中，你需要为每个主动对象提供单独的堆栈，这也需要充分配置。最后，你需要决定启动主动对象的顺序。

当你使用 OS 或 RTOS 时，启动主动对象的顺序变得重要，在这种系统中，生成的线程会立即开始运行，可能会抢占你用来启动应用程序的 `main()` 线程。例如，如果新创建的主动对象尝试将事件直接发布到尚未创建的另一个主动对象，这可能会导致问题。这种情况在 DPP 中不会发生，但如果这对你来说是个问题，你可以尝试在所有主动对象启动之前锁定调度器。然后你可以在 `QF_onStartup()` 回调中解锁调度器，该回调在 QF 接管控制权之前立即调用。某些 RTOS（例如，µC/OS-II）允许你推迟多任务的启动，直到启动主动对象之后。另一种替代方案是从其他主动对象内部启动主动对象，但这种设计会增加耦合，因为充当启动垫的主动对象必须知道要启动的所有主动对象的优先级、队列大小和堆栈大小。

清单 9.3 初始化和启动 DPP 应用程序（文件 main.c）

```c
#include "qp_port.h"
#include "dpp.h"
#include "bsp.h"

/* Local-scope objects -------------------------------------------------------*/
(1) static QEvent const *l_tableQueueSto[N_PHILO];
(2) static QEvent const *l_philoQueueSto[N_PHILO][N_PHILO];
(3) static QSubscrSto l_subscrSto[MAX_PUB_SIG];

(4) static union SmallEvent {
(5)     void *min_size;
        TableEvt te;
(6) } /* other event types to go into this pool */
(7) l_smlPoolSto[2*N_PHILO]; /* storage for the small event pool */

/*..........................................................................*/
int main(int argc, char *argv[]) {
    uint8_t n;

(8)   Philo_ctor();    /* instantiate all Philosopher active objects */
(9)   Table_ctor();    /* instantiate the Table active object */

(10)  BSP_init(argc, argv);    /* initialize the Board Support Package */

(11)  QF_init();    /* initialize the framework and the underlying RT kernel */

(12)  QF_psInit(l_subscrSto, Q_DIM(l_subscrSto)); /* init publish-subscribe */
(13)   QF_poolInit(l_smallPoolSto, sizeof(l_smallPoolSto), sizeof(l_smallPoolSto[0]));   /* initialize event pools... */
(14)   for (n = 0U; n < N_PHILO; ++n) {   /* start the active objects... */
       QActive_start(AO_Philo[n], (uint8_t)(n + 1),
           l_smallQueueSto[n], Q_DIM(l_smallQueueSto[n]),   /* no private stack */
           (QEvent *)0);
   }
(15)   QActive_start(AO_Table, (uint8_t)(N_PHILO + 1),
       l_tableQueueSto, Q_DIM(l_tableQueueSto),   /* no private stack */
       (QEvent *)0);
(16)   QF_run();    /* run the QF application */
       return 0;
   }
```

- (1,2) 所有事件队列的内存缓冲区都是静态分配的。
- (3) 订阅者列表的内存空间也是静态分配的。MAX_PUB_SIG 枚举在此处很有用。
- (4) 联合体 SmallEvent 包含由“小”事件池服务的所有事件。
- (5) 联合体包含一个指针大小的成员，以确保联合体的大小至少如此之大。
- (6) 你添加所有希望从此事件池服务的事件。
- (7) “小”事件池的内存缓冲区是静态分配的。
- (8,9) main() 函数首先调用所有静态“构造函数”（参见清单 9.1 (7-8)）。在 C++ 中不需要此步骤。
- (10) 目标开发板已初始化。
- (11) QF 与底层 OS/RTOS 一起初始化。
- (12) 发布-订阅机制已初始化。如果你的应用程序不使用发布-订阅，则不需要调用 QF_psInit()。
- (13) 通过最多调用三次 QF_poolInit() 可以初始化最多三个事件池。后续调用必须按照事件池块大小递增的顺序进行。如果你的应用程序不使用动态事件，则不需要调用 `QF_poolInit()`。
- (14,15) 所有主动对象都使用“不透明”的主动对象指针启动（参见清单 9.1(9-10)）。在这个特定示例中，主动对象在没有私有堆栈的情况下启动。但是，某些 RTOS（例如 µC/OS-II）要求为所有主动对象预分配堆栈。
- (16) 控制权移交给 QF 以运行应用程序。`QF_run()` 可能永远不会返回。

## 9.2.6 步骤 6：优雅地终止应用程序

在嵌入式系统中，终止应用程序通常不是一个大问题，因为嵌入式程序几乎从不需要优雅地终止。典型嵌入式系统的工作永远不会完成，大多数嵌入式软件会一直运行，直到断电为止，以先发生者为准。

**注意**

你仍然需要仔细设计和测试由 CPU 异常或断言违规触发的嵌入式系统故障安全机制。但是，这种情况代表灾难性关机，随后可能会重置。本节的主题是优雅终止，它是正常应用程序生命周期的一部分。

但是，在桌面程序中，或者当嵌入式应用程序运行在通用操作系统（如 Linux、Windows 或 DOS）之上时，QP 应用程序的关闭变得重要。问题是，要*优雅地*终止，应用程序必须清理其生命周期内分配的所有资源。这种关闭始终是特定于应用程序的，无法在框架级别普遍预编程。

DPP 应用程序使用以下机制进行关闭：当用户决定终止应用程序时，会发布全局 TERMINATE 事件。在 DPP 中，只有 Table 主动对象订阅此事件（清单 9.2(13)），但一般来说，所有在退出前需要清理任何内容的主动对象都应该订阅 TERMINATE 事件。最后一个订阅者，通常是优先级最低的

