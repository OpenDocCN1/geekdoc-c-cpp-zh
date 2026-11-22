

## 清单 3.3 通用状态表事件处理器实现（文件 statebl.c）

```c
#include "statebl.h"
#include <assert.h>

/* StateTable_ctor(StateTable * me,
Tran const * table, uint8_t n_states, uint8_t n_signals,
Tran initial)
{
me->state_table = table;
me->n_states = n_states;
me->n_signals = n_signals;
me->initial = initial;
me->state = n_states; /* initialize state out of range */
/* StateTable_init(StateTable * me) {
(me->initial)(me, (Event *)0); /* top-most initial transition */
assert(me->state < me->n_states); /* the initial tran. must change state */
/* void StateTable_dispatch(StateTable * me, Event const * e) {
void StateTable_dispatch(StateTable * me, Event const * e) {
Tran t;
assert(e->sig < me->n_signals); /* require the signal in range */
t = me->state_table[me->state * me->n_signals + e->sig];
(*t)(me, e); /* execute the transition function */
assert(me->state < me->n_states); /* ensure that state stays in range */
/* void StateTable_empty(StateTable * me, Event const * e) {
void StateTable_empty(StateTable * me, Event const * e) {
(void)me; /* void compiler warning about unused parameter */
(void)e; /* void compiler warning about unused parameter */
}
```

(1) 事件处理器实现使用断言来防止外部定义的状态机执行不正确。此处使用标准断言。有关在 C 和 C++ 中实现可自定义断言的内容，请参见第 6 章第 6.7.3 节。

- (2) 状态表“构造函数”初始化 state_table 指针、表几何结构和初始转换。

- (3) 状态变量最初设置在有效范围之外。

- (4) init() 函数通过转换函数指针调用初始转换。

- (5) 初始转换后，状态变量必须在范围内（另见 (3)）。

- (6) 分派到状态机的事件的信号必须在范围内。

- (7) 对应于当前状态和当前事件的转换函数指针是通过对外部状态表数组进行索引获得的。

- (8) 通过前一步骤获得的转换函数指针调用转换函数。

- (9) 转换后，状态变量必须在范围内。

## 3.4.2 应用程序特定代码

实现的应用程序特定部分提供 (1) 枚举信号和状态，(2) 从 StateTable 派生并包含所有扩展状态变量的状态机结构，(3) 所有转换函数，以及 (4) 用转换函数指针初始化的状态表。清单 3.4 显示了所有这些元素。

```c
Listing 3.4 Time bomb state machine implemented using the state-table technique (file bomb2.c)
#include "statebl.h" /* the generic state table event processor */
(1) enum BombSignals { /* all signals for the Bomb FSM */
    UP_SIG,
    DOWN_SIG,
    ARM_SIG,
    TICK_SIG,
(2)     MAX_SIG /* the number of signals */
};
(3) enum BombStates { /* all states for the Bomb FSM */
    SETTING_STATE,
    TIMING_STATE,
(4)     MAX_STATE /* the number of states */
};
(5) typedef struct TickEvtTag {
(6)     Event super; /* derive from the Event structure */
(7)     uint8_t fine_time;          /* the fine 1/10 s counter */
(8)     } TickEvt;
(9) typedef struct Bomb2Tag {
(10)    StateTable super;           /* derive from the Bomb FSM */
(11)    uint8_t timeout;            /* number of StateTable structure */
(12)    uint8_t defuse;             /* * secret defuse code to disarm the bomb */
(13)    uint8_t code;               /* * currently entered code to disarm the bomb */
(14) } Bomb2;
(15) void Bomb2_ctor(Bomb2 *me, uint8_t defuse); /* the 'constructor' */
(16) void Bomb2_initial (Bomb2 *me);             /* the initial transition function */
    void Bomb2_setting_UP   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_DOWN(Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_ARM  (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_setting_UP   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_DOWN  (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_ARM   (Bomb2 *me, Event const *e); /* transition function */
    void Bomb2_timing_TICK  (Bomb2 *me, Event const *e); /* transition function */
#define INIT_TIMEOUT 10
/* Bomb2_ctor(Bomb2 *me, uint8_t defuse) { */
/* state table for Bomb state machine */
void Bomb2_ctor(Bomb2 *me, uint8_t defuse) {
(16) static const Tran Bomb2_state_table[MAX_STATE][MAX_SIG] = {
    (Tran)&Bomb2_setting_UP, (Tran)&Bomb2_setting_DOWN,
    (Tran)&Bomb2_setting_ARM, &StateTable_empty },
    (Tran)&Bomb2_timing_UP, (Tran)&Bomb2_timing_DOWN,
    (Tran)&Bomb2_timing_ARM, (Tran)&Bomb2_timing_TICK }
};
(17) StateTable_ctor(&me->super,
    &bomb2_state_table[0][0], MAX_STATE, MAX_SIG,
(18)     me->defuse = defuse; /* set the secret defuse code */
/* ... */
(19) void Bomb2_initial (Bomb2 *me) {
(20)     me->timeout = INIT_TIMEOUT;
    TRAN(SETTING_STATE);
/* ... */
void Bomb2_setting_UP(Bomb2 *me, Event const *e) {
(void)e; /* avoid compiler warning about unused parameter */
(21)     if (me->timeout < 60) {
        ++me->timeout;
        BSP_display(me->timeout);
    }
}
/*...........................................................*/
void Bomb2_setting_DOWN(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    if (me->timeout > 1) {
        --me->timeout;
        BSP_display(me->timeout);
    }
}
/*...........................................................*/
void Bomb2_setting_ARM(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code = 0;
    TRAN(TIMING_STATE); /* transition to 'timing' */
}
/*...........................................................*/
void Bomb2_timing_UP(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code <<= 1;
    me->code |= 1;
}
/*...........................................................*/
void Bomb2_timing_DOWN(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    me->code <<= 1;
}
/*...........................................................*/
void Bomb2_timing_ARM(Bomb2 *me, Event const *e) {
    (void)e; /* avoid compiler warning about unused parameter */
    if (me->code == me->defuse) {
        TRAN(SETTING_STATE); /* transition to "setting" */
    }
}
/*...........................................................*/
void Bomb2_timing_TICK(Bomb2 *me, Event const *e) {
    if (((TickEvt const *)e)->fine_time == 0) {
        --me->timeout;
        BSP_display(me->timeout);
        if (me->timeout == 0) {
            BSP_boom(); /* destroy the bomb */
        }
    }
}
```

- (1) 事件信号通常表示为枚举。

- (2) 末尾添加的额外枚举对应信号总数，你需要知道它来调整状态表数组的大小。

- (3) 状态也通常表示为枚举。

- (4) 末尾添加的额外枚举对应信号总数，你需要知道它来调整状态表数组的大小。

- (5) TickEvt 结构表示带有 fine_time 参数的 TICK 事件，该参数在图 3.2(8) 的说明中有描述。

- (6) TickEvt 结构从 Event 结构派生，如第 1 章侧边栏“C 语言中的单继承”中所述。按照惯例，我始终将基础结构成员命名为 super。

- (7) 事件参数在 super 成员之后添加。

- (8) Bomb2 结构表示使用状态表技术实现的定时炸弹状态机。

- (9) Bomb2 结构从 StateTable 结构派生，如第 1 章侧边栏“C 语言中的单继承”中所述。按照惯例，我始终将基础结构成员命名为 super。

- (10-12) 数据成员 timeout、defuse 和 code 是图 3.2 所示状态图中使用的扩展状态变量。

- (13) 状态机“构造函数”仅执行基本初始化，但不触发初始转换。在 C 语言中，你需要在 main() 开头显式调用“构造函数”。

- (14) 初始转换函数执行初始转换的操作（参见图 3.2(1)），并将状态变量初始化为默认状态。

- (15) 转换函数针对每个实现的状态-信号组合指定。例如，Bomb2_setting_UP() 对应“设置”状态中的 UP 转换。

- (16) 状态表数组指定状态机的结构。表在编译时已知并初始化，因此可以声明为 const。表用 Bomb2 转换函数的指针初始化。通常，你需要显式将这些指针强制转换为 Tran 类型的函数，因为它们指的是 StateTable 的 Bomb2 子类，而不是直接指向 StateTable。

- (17) 状态表连同表的维度和初始转换一起传递给 StateTable 事件处理器构造函数。

