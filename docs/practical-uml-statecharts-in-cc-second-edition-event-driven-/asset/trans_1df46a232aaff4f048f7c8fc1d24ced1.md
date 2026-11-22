

```c
void AlarmClock_ctor(AlarmClock *me) {
    QActive_ctor(me, (QStateHandler)&AlarmClock_initial); /* default ctor */
    AlarmCtor(&me->alarm); /* orthogonal component ctor */
    QTimeEvt_ctor(&me->timeEvt, TICK_SIG); /* private time event ctor */
}
/* HSN definition */
QState AlarmClock_initial(AlarmClock *me, QEvent const *e) {
    (void)me; /* avoid the compiler warning about unused parameter */
    me->current_time = 0;
    Alarm_init(&me->alarm); /* the initial transition in the component */
    return Q_TRAN(&AlarmClock_timekeeping);
}
/* AlarmClock_final(AlarmClock *me, QEvent const *e) {
    (void)me; /* avoid the compiler warning about unused parameter */
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        print("-> final\nBye!Bye!\n");
        BSP_exit(); /* terminate the application */
        return Q_HANDLED();
    }
    return Q_SUPER(&QHsm_top);
}
/* AlarmClock_timekeeping(AlarmClock *me, QEvent const *e) {
QState AlarmClock_timekeeping(AlarmClock *me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        QTimeEvt_fireEvery(&me->timeEvt, /* periodic timeout every second */
            (QActive *)me, BSP_TICKS_PER_SEC);
        return Q_HANDLED();
    }
    case Q_EXIT_SIG: {
        QTimeEvt_disarm(&me->timeEvt);
        return Q_HANDLED();
    }
    case Q_INIT_SIG: {
        return Q_TRAN(&AlarmClock_mode24hr);
    }
    case CLOCK_12H_SIG: {
        return Q_TRAN(&AlarmClock_mode12hr);
    }
    case CLOCK_24H_SIG: {
        return Q_TRAN(&AlarmClock_mode24hr);
    }
    case ALARM_SIG: {
        print("Wake up!\n");
        return Q_HANDLED();
    }
case ALARM_SET_SIG:
case ALARM_ON_SIG:
case ALARM_OFF_SIG: {
    /* synchronously dispatch to the orthogonal component */
    Alarm_dispatch(me->alarm, e);
    return Q_HANDLED();
}
case TERMINATE_SIG: {
    return Q_TRAN(&AlarmClock_final);
}
}
return Q_SUPER(&QHsm_top);
/* State AlarmClock_mode24hr(AlarmClock *me, QEvent const *e) ........... */
QState AlarmClock_mode24hr(AlarmClock * const me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        print("*** 24-hour mode\n");
        return Q_HANDLED();
    }
    case TICK_SIG: { /* temporary synchronous event for the component */
        TimeEvt pe;
        if (me->current_time == 24*60) { /* roll over in 24-hr mode? */
            me->current_time = 0;
        }
        print("%02d:%02d\n",
            me->current_time/60, me->current_time%60);
        ((QEvent *)&pe)->sig = TICK_SIG;
        pe.current_time = me->current_time;
        /* synchronously dispatch to the orthogonal component */
        Alarm_dispatch(me->alarm, (QEvent *)&pe);
        return Q_HANDLED();
    }
    }
    return Q_SUPER(&AlarmClock_timekeeping);
}
/* .................................................................... */
QState AlarmClock_mode12hr(AlarmClock * const me, QEvent const *e) {
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        print("*** 12-hour mode\n");
        return Q_HANDLED();
    }
    case TICK_SIG: { /* temporary synchronous event for the component */
        uint32_t h; /* temporary variable to hold hour */
        TimeEvt pe;
        if (++me->current_time == 12*60) { /* roll over in 12-hr mode? */
            me->current_time = 0;
        }
        h = me->current_time/60;
        print("%02d:%02d %s\n", (h % 12) ? (h % 12) : 12,
            me->current_time % 60, (h / 12) ? "PM" : "AM");
        ((QEvent *)&pe)->sig = TICK_SIG;
        pe.current_time = me->current_time;

        /* synchronously dispatch to the orthogonal component */
        Alarm_dispatch(me->alarm, (QEvent *)&pe);
        return Q_HANDLED();
    }
    }
    return Q_SUPER(&AlarmClock_timekeeping);
}
```

- (1.2) AlarmClock 容器包含其自身的接口 clock.h 以及其所使用的组件的所有接口。

- (3) AlarmClock 状态机派生自 QF 类 QActive，该类结合了 HSM、事件队列和执行线程。QActive 类实际上派生自 QHsm，这意味着 AlarmClock 也间接派生自 QHsm。

- (4) 容器在物理上聚合所有组件。

- (5) 容器必须显式实例化组件（在 C 中）。

- (6) 容器负责在其最顶层的初始转换中初始化组件。

- (7) 容器负责将感兴趣的事件分发给组件。在此行中，容器仅分发当前事件 e。

> NOTE
> 
> 容器的线程在 dispatch() 函数返回之前不会推进。换句话说，组件状态机在容器的线程中执行其 RTC 步骤。这种事件处理类型称为同步。

- (8) 要同步分发给组件的临时 TimeEvt 对象可以分配在栈上。请注意，'pe' 变量表示整个 TimeEvt 实例，而不仅仅是一个指针。

- (9,10) 容器即时合成 TimeEvt 对象并提供当前时间。

- (11) 临时事件直接分发给组件。

## 5.4.5 后果

正交组件状态模式有以下后果。

- 它将独立的行为岛屿分区到独立的状态机对象中。这种分区比正交区域更深入，因为对象既有不同的行为，也有不同的数据。

- 分区引入了容器-组件（也称为父子或主从）关系。容器实现主要功能，并将其他（次要）功能委托给组件。容器和组件都是状态机。

- 组件通常可以与不同的容器一起重用，甚至在同一个容器内重用（容器可以实例化多个给定类型的组件）。

- 容器与组件共享其执行线程。

- 容器通过直接向组件分发事件来与组件通信。组件通过向容器发布事件来通知容器，绝不通过直接事件分发。

- 组件通常使用提醒状态模式来通知容器（即，通知事件专门为内部通信而发明，与外部无关）。如果存在多个给定类型的组件，通知事件必须标识源组件（组件在通知事件的参数中传递其 ID 编号）。

- 容器和组件可以共享数据。通常，数据是容器的数据成员（以允许不同容器的多个实例）。容器通常将友元权限授予选定的组件。

- 容器对其组件负全部责任。特别是，它必须显式触发所有组件^8 中的初始转换，并显式向组件分发事件。如果容器在某些状态中“忘记”向某些组件分发事件，可能会出现错误。

- 容器对向组件分发事件拥有完全控制权。它可以选择不分发与组件无关的事件。它还可以即时更改事件类型，并向组件提供一些附加信息。

- 容器可以动态启动和停止组件（例如，在容器状态机的某些状态中）。

- 状态机的组合不限于仅一层。组件可以拥有状态机子组件；也就是说，组件可以作为较低级别子组件的容器。这种组件递归可以任意深。

## 5.4.6 已知用途

正交组件状态模式在 GUI 系统中很流行。例如，对话框是以对话框控件（按钮、复选框、滑块等）形式聚合组件的容器。对话框和对话框控件都是具有状态行为的事件驱动对象（例如，按钮具有“按下”和“释放”状态）。GUI 也递归使用该模式。例如，自定义对话框可以是标准文件选择或颜色选择对话框的容器，而这些对话框又包含按钮、复选框等等。

最后一个例子指出了正交组件状态模式相对于正交区域的主要优势。与正交区域不同，您可以在一个应用程序中以及跨多个应用程序中多次重用反应式组件。

8 在 C 中，容器还必须通过调用它们的“构造函数”显式实例化所有组件。

