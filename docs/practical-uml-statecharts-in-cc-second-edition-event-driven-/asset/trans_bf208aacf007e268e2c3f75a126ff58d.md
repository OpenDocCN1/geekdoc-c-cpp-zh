

抽象状态类处理状态中的所有事件，因此成为通用状态处理器操作。如图 3.8 所示，抽象状态类也变得通用，因为它不再依赖于特定的事件签名。此外，每个状态处理器都必须执行事件的显式解复用（基于信号），这通常涉及一层 switch 语句，如 SettingState::dispatch() 操作的注释所示。

> 注意
> 通用 dispatch(Event const *e) 操作是弱类型的，因为它接受通用 Event 超类，并且必须根据信号执行向 Event 子类的显式向下转换。

![](img/7492738fd56bd2632c3f3134e0cf0873_165_0.png)

图 3.8: 带有入口和出口动作的简化 State 设计模式。

## 3.6 QEP FSM 实现

在前面的章节中，我介绍了实现 FSM 的三种最流行的技术。然而，根据我的经验，这些技术在纯粹形式下都并非真正最优。但是，这些技术的某一特定组合反复证明是传统非层级 FSM 最简洁高效的实现。这种技术是我在第 1 章中介绍的 QEP 事件处理器的一部分。QEP FSM 实现是基于对象的，但与 State 模式不同，它不依赖多态，并且在 C 语言中易于实现。

### 3.6.1 通用 QEP 事件处理器

QEP 对基本 FSM 的支持结合了嵌套 switch 语句、状态表和简化 State 设计模式的元素，但也加入了一些原创思想。该设计基于通用事件处理器（QEP），其功能与第 3.4.1 节讨论的状态表事件处理器类似。QEP 设计的新颖之处在于将状态直接映射到处理其所代表状态中所有事件的状态处理器函数。如图 3.9 所示，QEP 事件处理器的核心元素是 QFsm 结构，它通过指向状态处理器函数的指针来跟踪当前状态。QFsm 结构还提供标准状态机接口函数 init() 和 dispatch()。QFsm 结构是抽象的，这意味着它不打算直接实例化，而仅用于派生具体状态机结构，例如 Bomb4。派生的状态机结构添加了其自身的扩展状态变量，例如 timeout、code 和 defuse，以及所有状态处理器函数。

![](img/7492738fd56bd2632c3f3134e0cf0873_166_0.png)

图 3.9: 传统 FSM 的 QEP 事件处理器支持结构。

QEP 事件处理器同时支持简单 FSM 和层级状态机（HSM），我将在第 4 章中讨论后者。尽管基本 FSM 是 HSM 的严格子集，但 QEP 提供了一个独立的 FSM 实现，作为相对于功能齐全的 HSM 的一种优化。您可以将此优化用于代码中对性能敏感的部分，例如中断服务例程或设备驱动程序内部。此外，您可以在资源极度受限的嵌入式系统中使用 FSM，这些系统根本无法容纳功能齐全的 HSM。QEP 对 FSM 的支持通常需要约 120 字节的代码（ROM）。作为比较，对 HSM 的支持在 ARM Cortex-M3 上的层级事件处理器需要约 600 字节的代码空间。FSM 和 HSM 每个状态机在 RAM 中只需要一个函数指针。

清单 3.6 和 3.7 显示了与 FSM 实现相关的 QEP 文件片段。头文件位于目录 <qp>\qpc\include\ 中，实现文件位于目录 <qp>\qpc\qep\source\ 中。

```
Listing 3.6 QEP FSM event processor interface (fragments of the files
qevent.h and qep.h)
===============================================================
(1) /* qevent.h --- -----------------------------------------------*/
(2) typedef struct QEventTag { /* the event structure */
(3) QSignal sig; /* signal of the event */
(4) uint8_t dynamic_; /* dynamic attribute of the event (0 for static */
(5) } QEvent;
===============================================================
(6) /* qep.h --- ---------------------------------------------------*/
(7) typedef uint8_t QState; /* status returned from a state-handler function */
(8) typedef QState (*QStateHandler)( /* pointer to function type definition */
(9) void *me, QEvent const *e); /* argument list */
===============================================================
(10) typedef struct QFSMtag { /* Finite State Machine */
(11) QStateHandler state; /* current active state */
(12) } QFSM;
===============================================================
(13) #define QFSM_ctor(me_, initial_) ((me_)->state = (initial_))
(14) void QFSM_init (QFsm *me, QEvent const *e);
(15) void QFSM_dispatch(QFsm *me, QEvent const *e);
===============================================================
(16) #define Q_RET_HANDLED ((QState)0)
#define Q_RET_IGNORED ((QState)1)
#define Q_RET_TRAN ((QState)2)
===============================================================
(17) #define Q_HANDLED() (Q_RET_HANDLED)
(18) #define Q_IGNORED() (Q_RET_IGNORED)
(19) #define Q_TRAN(target_) \
    (((QFsm *)me)->state = (QStateHandler)(target_), Q_RET_TRAN)
```

```
(17) enum QReservedSignals {
    Q_ENTRY_SIG = 1,    /* signal for coding entry actions */
    Q_EXIT_SIG,         /* signal for coding exit actions */
    Q_INIT_SIG,         /* signal for coding initial transitions */
(18)    Q_USER_SIG      /* first signal that can be used in user applications */
};
```

- (1) 结构 QEvent 表示 QEP 中的事件。可在结构派生过程中添加任意事件参数（另见第 3.2.1 节）。

- (2) 标量数据成员 sig 保存事件上的信号。数据类型 QSignal 是无符号整数，可配置为 1 字节、2 字节或 4 字节宽。

- (3) 字节宽的成员 dynamic_ 由 QF 实时框架用于管理动态分配的事件。QEP 事件处理器不使用此数据成员，您现在可以忽略它。我将在第 6 章和第 7 章中解释动态事件分配。

- (4) 此 typedef 将 QState 定义为一个字节，用于向事件处理器传达事件处理的状态（另见行 (11-13)）。

- (5) 此 typedef 将 QStateHandler 类型定义为指向状态处理器函数的指针，该函数以指向通用状态机的指针和指向 QEvent 的指针作为参数，并返回 QState。此设计的关键在于，状态处理器函数的签名可用于从 QFsm 派生（继承）的结构。

- (6) 结构 QFsm 是派生状态机结构的基础。

- (7) 数据成员 state 是指向状态处理器函数的指针。这是此实现中的状态变量。

- (8) “构造函数”类函数宏将状态变量初始化为定义初始转换的初始伪状态函数。请注意，初始转换在此点并未实际执行。

- (9) 这是通用状态机接口的 init() 函数。调用此函数会触发状态机中的初始转换。

- (10) 这是通用状态机接口的 dispatch() 函数。调用此函数会将一个事件分发到状态机。

- (11-13) 这些常量定义了从状态处理器函数返回到事件处理器的状态。

- (14) 状态处理器函数在处理当前事件时返回宏 Q_HANDLED()。

- (15) 状态处理器函数在忽略（不处理）当前事件时返回宏 Q_IGNORED()。

- (16) Q_TRAN() 宏封装了转换，在此状态机实现技术中，转换包括重新分配状态变量 state。Q_TRAN() 宏使用逗号表达式定义。逗号表达式从左到右求值，而整个表达式的类型和值是最右操作数。在此情况下，最右操作数是操作（转换）的状态，由状态处理器函数返回。此设计的关键在于，Q_TRAN() 宏可用于从 QFsm 派生（继承）的结构，在 C 语言中这需要显式转换（向上转换）到 QFsm 基础结构（另见第 1 章中的侧边栏“C 语言中的单继承”）。

- (17) QEP 事件处理器保留这些最低的几个信号以供内部使用。

- (18) 信号 Q_USER_SIG 是可供用户使用的第一个信号。换句话说，用户信号必须必然以 Q_USER_SIG 从零开始偏移，以避免与保留的 QEP 信号重叠。

### 清单 3.7 QEP FSM 事件处理器实现（文件 qfsm_ini.c 和 qfsm_dis.c）

```
/* file qfsm_ini.c ---------------------------------------------------------- */
#include "qep_port.h"                                                   /* the port of the QEP event processor */
#include "qassert.h"                                                     /* embedded systems-friendly assertions */
void QFsm_init(QFsm *me, QEvent const *e) {
(1)    (*me->state)(me, e);         /* execute the top-most initial transition */
                                 /* enter the target */
(2)    (void) (*me->state)(me, &QEP_reservedEvt_[Q_ENTRY_SIG]);
                                 /* file qfsm_dis.c ---------------------------------------------------------- */
void QFsm_dispatch(QFsm *me, QEvent const *e) {
(3)    QStateHandler s = me->state;         /* save the current state */
```

