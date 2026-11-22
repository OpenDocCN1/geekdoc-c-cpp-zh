

```
MISSILE_FIRE_SIG,            /* sent by Ship to the Missile to fire */
DESTROYED_MINE_SIG,          /* from Missile to Ship when Missile destroyed Mine */
EXPLOSION_SIG,               /* from any exploding object to render the explosion */
MINE_PLANT_SIG,              /* from Tunnel to the Mine to plant it */
MINE_DISABLED_SIG,           /* from Mine to Tunnel when it becomes disabled */
MINE_RECYCLE_SIG,            /* sent by Tunnel to Mine to recycle the mine */
SCORE_SIG,                   /* from Ship to Tunnel to adjust game level based on score */
/* insert other signals here ... */
/* the last signal (keep always last) */
(4)   Num_SIG
};
(5) typedef struct ObjectPosEvtTag {
(6)   QEvent super;            /* extend the QEvent class */
(7)   uint8_t x;               /* the x-position of the object */
(8)   uint8_t y;               /* new y-position of the object */
} ObjectPosEvt;
typedef struct ObjectImageEvtTag {
    QEvent super;              /* extend the QEvent class */
    uint8_t x;                 /* the x-position of the object */
    int8_t y;                  /* the y-position of the object */
    uint8_t bmp;               /* the bitmap ID representing the object */
} ObjectImageEvt;
typedef struct MineEvtTag {
    QEvent super;              /* extend the QEvent class */
    uint8_t id;                /* the ID of the Mine */
} MineEvt;
typedef struct ScoreEvtTag {
    QEvent super;              /* extend the QEvent class */
    uint16_t score;            /* the current score */
} ScoreEvt;
/* opaque pointers to active objects in the application */
(9) extern QActive * const AO_Tunnel;
(10) extern QActive * const AO_Ship;
(11) extern QActive * const AO_Missile;
/* active objects' "constructors" */
(12) void Tunnel_ctor(void);
(13) void Ship_ctor(void);
(14) void Missile_ctor(void);
```

(1) 在 QP 中，事件信号只是枚举常量。将所有信号放在单个枚举中尤其方便，可以避免不同信号数值之间意外重叠。

(2) 应用程序级信号不从零开始，而是由常量 Q_USER_SIG 偏移。这是因为 QP 保留了最低的几个信号供内部使用，并提供常量 Q_USER_SIG 作为偏移量，用户级信号可从此开始。另请注意，按照惯例，我为所有信号附加后缀 _SIG，以便轻松区分信号和其他常量。我在状态图中省略后缀 _SIG 以减少混乱。

(3) 常量 MAX_PUB_SIG 将已发布信号与其余信号分隔开。发布-订阅事件传递机制会消耗一些 RAM，其大小与已发布信号的数量成正比。我通过向 QP 提供已发布信号的下限（MAX_PUB_SIG）而不是应用程序中使用的所有信号的最大值来节省一些 RAM。（另请参见清单 1.1(9)。）

(4) 最后一个枚举 MAX_SIG 指示应用程序中使用的所有信号的最大值。

(5) 事件结构 ObjectPosEvt 定义了一类事件，用于在事件参数中传递对象在显示器上的位置。

(6) 结构 ObjectPosEvt 派生自基础结构 QEvent，如侧边栏“C 语言中的单一继承”中所述。

(7,8) 结构 ObjectPosEvt 添加了参数 x 和 y，它们是对象在显示器上的坐标。

### 注意

在本书中，我使用以下标准精确宽度整数类型（WG14/N843 C99 标准，第 7.18.1.1 节）[ISO/IEC 9899:TC2]：

| 精确大小 | 无符号 | 有符号 |
|---|---|---|
| 8 位 | uint8_t | int8_t |
| 16 位 | uint16_t | int16_t |
| 32 位 | uint32_t | int32_t |

如果您的（预标准）编译器不提供 <stdint.h> 头文件，您可以始终使用标准 C 数据类型（如 signed/unsigned char、short、int 和 long）来 typedef 精确宽度整数类型。

(9-11) 这些全局指针表示应用程序中的活动对象，并用于直接向活动对象发布事件。由于指针可在编译时初始化，我喜欢将它们声明为 `const`，以便将其放置在 ROM 中。活动对象指针是“不透明”的，因为它们无法访问整个活动对象，只能访问从 `QActive` 结构继承的部分。我将在下一节中详细说明这一点。

(12-14) 这些函数执行系统中活动对象的早期初始化。它们扮演静态“构造函数”的角色，在 C 语言中需要显式调用，通常在 `main()` 开头处调用。（另请参见清单 1.1 (10-12)。）

## 1.6.1 生成、发布和分发事件

QF 框架支持两种异步事件交换类型：

- 1. 通过函数 `QActive_postFIFO()` 和 `QActive_postLIFO()` 支持的简单直接事件发布机制，其中事件的生产者直接将事件发布到消费者活动对象的事件队列中。

- 2. 通过函数 `QF_publish()` 和 `QActive_subscribe()` 支持的更复杂的发布-订阅事件传递机制，其中事件的生产者将它们“发布”到框架，然后框架将事件传递给所有已“订阅”这些事件的活动对象。

在 QF 中，系统的任何部分（不一定只是活动对象）都可以生成事件。例如，中断服务例程 (ISR) 或设备驱动程序也可以生成事件。另一方面，只有活动对象可以消耗事件，因为只有活动对象拥有事件队列。

### 注意

QF 还提供“原生”线程安全事件队列（`struct QEQueue`），它们也可以消耗事件。这些“原生”线程安全队列不能阻塞，旨在将事件传递给 ISR 或设备驱动程序。有关更多详细信息，请参阅第 7 章。

QF 中事件管理最重要的特征是，框架仅传递事件指针，而非事件本身。QF 永远不会按值复制事件（“零复制”策略）；即使在发布事件（通常涉及将同一事件多播到多个订阅者）的情况下也是如此。实际事件实例要么是在编译时静态分配的常量事件，要么是在运行时从框架管理的某个事件池中分配的动态事件。清单 1.3 提供了从 Stellaris 板“Fly 'n' Shoot”版本的 ISR 中发布静态事件和发布动态事件的示例（文件 <qpp>/qpc/examples\cortex-m3\vanilla\iar\game-ev-lm3s811\bsp.c）。在第 1.7.3 节中，您将看到状态机代码中来自活动对象的其他事件发布示例。

```
Listing 1.3 Generating, posting, and publishing events from the ISRs
in bsp.c for the Stellaris board

(1) void ISR_SysTick(void) {
(2)     static QEvent const tickEvt = { TIME_TICK_SIG, 0 };
(3)     QF_publish(tickEvt); /* publish the tick event to all subscribers */
(4)     QF_tick(); /* process all armed time events */
(5)     /* ... */
(6)     void ISR_ADC(void) {
(7)         static uint32_t adcLPS = 0;
(8)         static uint32_t wheel = 0;
(9)         unsigned long tmp;
(10)        ADCIntClear(ADC_BASE, 3);
(11)        ADCSequenceDataGet(ADC_BASE, 3, &tmp); /* read the data from the ADC */
        /* last order low-pass filter: time constant = 2^n samples */
        /* TP = (1/2^n)/(1-((2^n - 1)/(2^n))), */
        /* e.g., n=1, y(k) = y(k-1) + x(k)/8 */
        /* y(k) = (y(k-1)*7 + x(k))/8 => y = (x - y)/8 */
        adcLPS += (((int)tmp - (int)adcLPS + 4) >> 3); /* Low-Pass-Filter */
        /* compute the next position of the wheel */
        tmp = (((1 << 10) - adcLPS) * (BSP_SCREEN_HEIGHT - 2)) >> 10;
        if (tmp != wheel) {
            ObjectPosEvt *OsEvt = Q_NEW(ObjectPosEvt, PLAYER_SHIP_MOVE_SIG);
            OsEvt->x = (uint8_t)GAME_SHIP_X; /* x-position is fixed */
            OsEvt->y = (uint8_t)tmp;
            QACTIVE_POST_FIFO(AO_Ship, (QEvent*)OsEvt); /* post to the Ship AO */
            wheel = tmp; /* save the last position of the wheel */
        }
    }
} ...
```

