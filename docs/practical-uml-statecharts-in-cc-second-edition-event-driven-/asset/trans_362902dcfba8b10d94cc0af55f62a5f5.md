

打印每次模式更改的状态，包括 AlarmClock 容器和 Alarm 组件中的状态。此外，您会收到当前设置的闹钟时间的反馈，以及闹钟时间到达时的通知。屏幕顶部的按键图例说明了如何为应用程序生成事件。另外，请注意，为了让事情快一些，我让这个闹钟每过一秒钟实际时间就快进一分钟加速时间。

示例代码演示了正交组件状态模式的典型代码组织方式，其中组件（Alarm）与容器（AlarmClock）在单独的模块中实现。模块通过共享信号、事件和变量进行耦合（清单 5.5）。特别是，容器活动对象 APP_alarmClock 的指针可供所有组件使用，以便它们可以向 AlarmClock 容器发布事件。

### 清单 5.5 通用信号和事件（文件 clock.h）

```
#ifndef clock_h
#define clock_h

enum AlarmClockSignals (
    TICK_SIG = Q_USER_SIG,    /* time tick event */
    ALARM_SET_SIG,            /* set the alarm */
    ALARM_ON_SIG,             /* turn the alarm on */
    ALARM_OFF_SIG,            /* turn the alarm off */
    ALARM_SIG,                /* turn the alarm on to AlarmClock */
    ALARM_SIG,                /* alarm event from Alarm component to AlarmClock container */
    CLOCK_12H_SIG,            /* set the clock in 12H mode */
    CLOCK_24H_SIG,            /* set the clock in 24H mode */
    TERMINATE_SIG             /* terminate the application */
);
...
typedef struct SetEvtTag {
    QEvent super;             /* derive from QEvent */
    uint8_t digit;
} SetEvt;

typedef struct TimeEvtTag {
    QEvent super;             /* derive from QEvent */
    uint32_t current_time;
} TimeEvt;

extern QActive *APP_alarmClock; /* AlarmClock container active object */

#endif /* clock_h */
```

注意

请注意，APP_alarmClock 指针具有通用类型 QActive*。组件只“知道”容器是一个通用活动对象；它们不知道其特定的数据结构或状态处理函数。这种技术称为不透明指针，值得记住，以减少模块之间的依赖。

清单 5.6 显示了 Alarm 组件的声明（参见图 5.10）。请注意，我实际上不需要在 alarm.h 头文件中公开状态处理函数。相反，我仅作为宏 Alarm_init() 和 Alarm_dispatch() 提供 Alarm 组件的通用接口，以便容器分别初始化和向组件发送事件。这种方法使容器与组件的基类选择相隔离。例如，如果我后来决定让 Alarm 从 QHsm 派生，我只需更改 Alarm_init() 和 Alarm_dispatch() 宏的定义；我完全不需要更改容器代码。请注意，由于 QHsm 和 QHsm 接口之间的兼容性，这些宏在 C++ 实现中是不必要的，容器状态处理函数始终以相同的方式向 Alarm 组件发送事件，即通过调用 me->alarm_dispatch()。

### 清单 5.6 Alarm 组件声明（文件 alarm.h）

```
#ifndef alarm_h
#define alarm_h
typedef struct AlarmTag {      /* the HSM version of the Alarm component */
   QFsm super;                /* derive from QFsm */
   uint32_t alarm_time;
} Alarm;
void Alarm_ctor(Alarm *me);
#define Alarm_init(me_)        QFsm_init   ((QFsm *) me_), (QEvent *)0)
#define Alarm_dispatch(me_, e_) QFsm_dispatch((QFsm *) me_, e_)
#endif /* alarm_h */
```

清单 5.7 显示了 Alarm 组件状态机的实现。

### 清单 5.7 Alarm 状态机定义（文件 alarm.c）

```
(1) #include "alarm.h"
(2) #include "clock.h"
    /* FSM state-handler functions */
(3) QState Alarm_initial (Alarm *me, QEvent const *e);
    QState Alarm_off   (Alarm *me, QEvent const *e);
    QState Alarm_on    (Alarm *me, QEvent const *e);
/*..........................................................................*/
(4) void Alarm_ctor(Alarm *me) {
    QActive_ctor(&me->super, (QStateHandler)&Alarm_initial);
    /* HSM definition......................................................*/
    QState Alarm_initial(Alarm *me, QEvent const *e) {
        (void)e; /* avoid compiler warning about unused parameter */
        me->alarm_time = 12*60;
        return Q_TRAN(&Alarm_off);
    }
    /*..........................................................................*/
    QState Alarm_off(Alarm *me, QEvent const *e) {
        switch (e->sig) {
        case Q_ENTRY_SIG: {
            /* upon entry, the alarm is kept in decimal format */
            me->alarm_time = (me->alarm_time/60)*100 + me->alarm_time%60;
            printf("*** Alarm OFF %02ld:%02ld\n",
                   me->alarm_time/100, me->alarm_time%100);
            return Q_HANDLED();
        }
        case Q_EXIT_SIG: {
            /* upon exit, the alarm is converted to binary format */
            me->alarm_time = (me->alarm_time/100)*60 + me->alarm_time%100;
            return Q_HANDLED();
        }
        case ALARM_SET_SIG: {
            return Q_TRAN(&Alarm_on);
        }
        case ALARM_SET_SIG: {
            /* while setting, the alarm is kept in decimal format */
            uint32_t alarm = ((SetEvt const *)e)->digit % 10000;
            if ((alarm / 100 < 24) && (alarm % 100 < 60)) { /*alarm in range?*/
                me->alarm_time = alarm;
            }
            else { /* alarm out of range -- start over */
                me->alarm_time = 0;
            }
        }
        printf("*** Alarm SET %02ld:%02ld\n",
               me->alarm_time/100, me->alarm_time%100);
        return Q_HANDLED();
    }
    return Q_IGNORED();
}
/*........................................................................*/
QState Alarm_on(Alarm *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("*** ALARM ON %02d:%02d\n",
                me->alarm_time/60, me->alarm_time%60);
        return Q_HANDLED();
    }
    case ALARM_SET_SIG: {
        printf("*** Cannot set Alarm when it is ON\n");
        return Q_HANDLED();
    }
    case ALARM_OFF_SIG: {
        return Q_TRAN(&Alarm_off);
    }
    case TIME_SIG: {
        if (((TimeEvt *)e)->current_time == me->alarm_time) {
            printf("***ALARM!!!\n");
            /* asynchronously post the event to the container AO */
            QActive_postFIFO(APP_alarmClock, Q_NEW(QEvent, ALARM_SIG));
        }
        return Q_HANDLED();
    }
    }
    return Q_IGNORED();
}
```

- (1,2) Alarm 组件需要 alarm.h 接口和 clock.h 容器接口。
- (3) 非分层状态处理函数与分层状态处理函数具有相同的签名（参见第 3 章第 3.6 节）。
- (4) Alarm 构造函数必须调用其基类的构造函数。
- (5) 进入“off”状态时，闹钟时间将转换为十进制格式，其中 12:05 对应十进制 1205。
- (6) 退出“off”状态时，闹钟时间将转换回二进制格式，其中 12:05 对应 12 * 60 + 5 = 725。

> 入口和退出动作提供的保证初始化和清理确保时间转换始终会发生，无论“off”状态以何种方式进入或退出。特别是，在“off”状态中，闹钟时间始终以十进制格式表示，而在“off”状态之外则以二进制格式表示。

- (7) Alarm 组件持续从 AlarmClock 容器接收 TIME 事件。AlarmClock 方便地提供 current_time 事件参数，Alarm 组件可以直接将其与其 me->alarm_time 扩展状态变量进行比较。
- (8) 当 Alarm 组件检测到闹钟时间时，它通过向容器发布事件来通知容器。这里我使用指向容器活动对象的全局指针 APP_alarmClock。一种常用的替代方法是将容器指针存储在每个组件内部。

### 清单 5.8 AlarmClock 状态机定义（文件 clock.c）

```
#include "qp_port.h"
#include "bsp.h"
(1) #include "alarm.h"
(2) #include "clock.h"
/*..........................................................................*/
typedef struct AlarmClockTag { /* the AlarmClock active object */
QActive super; /* derive from QActive */
(3) uint32_t current_time; /* the current time in seconds */
QTimeEvt timeEvt; /* time event generator (generates time ticks) */
(4) Alarm alarm; /* * Alarm orthogonal component * */
} AlarmClock;
void AlarmClock_ctor(AlarmClock *me); /* default ctor */
/* hierarchical state machine ... */
QState AlarmClock_initial (AlarmClock *me, QEvent const *e);
QState AlarmClock_timekeeping(AlarmClock *me, QEvent const *e);
QState AlarmClock_model2hr (AlarmClock *me, QEvent const *e);
QState AlarmClock_mode24hr (AlarmClock *me, QEvent const *e);
QState AlarmClock_final (AlarmClock *me, QEvent const *e);
/*..........................................................................*/
```

