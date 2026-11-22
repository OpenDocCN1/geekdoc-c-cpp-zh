

## 5.5 向历史转换

### 5.5.1 意图

从复合状态转出，但记住最近活动的子状态，以便以后可以返回该子状态。

### 5.5.2 问题

在高级复合状态中定义的状态转换通常处理需要立即关注的事件；但是，处理完这些事件后，系统应返回给定复合状态的最近子状态。

例如，考虑一个简单的烤面包机。通常，烤面包机在门关闭的情况下运行。但是，用户随时可以打开门来检查食物或清洁烤箱。打开门是一种中断；出于安全原因，它需要关闭加热器并点亮内部灯。但是，关闭门后，烤面包机应恢复打开门之前正在进行的操作。问题是：打开门之前，烤面包机正在做什么？状态机必须记住打开门之前活动的最近状态配置，以便在再次关闭门后恢复它。

UML 状态图通过两种历史伪状态来解决这种情况：浅历史和深历史（参见第 2 章第 2.3.12 节）。这个烤面包机示例需要深历史机制（在图 5.12 中表示为带圈的 H* 图标）。QEP 事件处理器不会自动为所有状态支持历史机制，因为这会带来额外的内存和性能开销。但是，为选定的状态添加此类支持很容易。

### 5.5.3 解决方案

图 5.12 说明了该解决方案，即将“doorClosed”状态最近活动的叶子子类型存储在专用数据成员 doorClosed_history（在图 5.12 中缩写为 history）中。随后，“doorOpen”状态的向历史转换（转换到带圈的 H*）使用该属性作为转换的目标。

![](img/7492738fd56bd2632c3f3134e0cf0873_279_0.png)

图 5.12：向历史状态模式。

### 5.5.4 示例代码

向历史状态模式的示例代码位于目录 <pp>\<pc>\examples\80x86\dos\tcpp11\1\history\ 中。您可以通过双击 dbg\ 子目录中的文件 HISTORY.EXE 来运行应用程序。图 5.13 显示了 HISTORY.EXE 应用程序生成的输出。该应用程序在动作发生时打印它们。屏幕顶部的按键图例描述了如何为应用程序生成事件。例如，您可以通过键入 o 打开门，通过键入 c 关闭门。

![](img/7492738fd56bd2632c3f3134e0cf0873_279_1.png)

图 5.13：由 HISTORY.EXE 生成的带注释的输出。

清单 5.9 显示了向历史模式的实现。

### 清单 5.9 向历史示例代码（文件 history.c）

```c
(1) #include "qep_port.h";

/*..........................................................................*/
enum ToasterOvenSignals {
    OPEN_SIG = Q_USER_SIG,
    CLOSE_SIG,
    TOAST_SIG,
    BAKE_SIG,
    OFF_SIG,
    TERMINATE_SIG    /* terminate the application */
};
/*..........................................................................*/
typedef struct ToasterOvenTag {
    QHsm super;                                     /* derive from QHsm */
    QStateHandler doorClosed_history; /* history of the doorClosed state */
} ToasterOven;

(2) void ToasterOven_ctor(ToasterOven *me); /* default ctor */
QState ToasterOven_initial (ToasterOven *me, QEvent const *e);
QState ToasterOven_doorOpen  (ToasterOven *me, QEvent const *e);
QState ToasterOven_heating   (ToasterOven *me, QEvent const *e);
QState ToasterOven_baking    (ToasterOven *me, QEvent const *e);
QState ToasterOven_toasting  (ToasterOven *me, QEvent const *e);
QState ToasterOven_off       (ToasterOven *me, QEvent const *e);
QState ToasterOven_doorClosed(ToasterOven *me, QEvent const *e);
QState ToasterOven_final     (ToasterOven *me, QEvent const *e);

/*..........................................................................*/
void ToasterOven_ctor(ToasterOven *me) {    /* default ctor */
    QHsm_ctor(&me->super, (QStateHandler)&ToasterOven_initial);
}

/* MSM definition --------------------------------------------*/
QState ToasterOven_initial(ToasterOven *me, QEvent const *e) {
    (void)e;    /* avoid compiler warning about unused parameter */
    me->doorClosed_history = (QStateHandler)&ToasterOven_off;
    return Q_TRAN(&ToasterOven_doorClosed);
}

/*..........................................................................*/
QState ToasterOven_final (ToasterOven *me, QEvent const *e) {
    (void)me;    /* avoid compiler warning about unused parameter */
    switch (e->sig) {
    case Q_ENTRY_SIG: {
        printf("--> final\nBye! Bye!\n");
        exit(0);
    }
    return Q_HANDLED();
    }
    return Q_SUPER(&QHsm_top);
}

/*******************************/
QState ToasterOven_doorClosed(ToasterOven *me, QEvent const *e) {
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("door-closed");
      return Q_HANDLED();
    }
    case Q_INIT_SIG: {
      return Q_TRAN(&ToasterOven_off);
    }
    case OPEN_SIG: {
      return Q_TRAN(&ToasterOven_doorOpen);
    }
    case TOAST_SIG: {
      return Q_TRAN(&ToasterOven_toasting);
    }
    case BAKE_SIG: {
      return Q_TRAN(&ToasterOven_baking);
    }
    case OFF_SIG: {
      return Q_TRAN(&ToasterOven_off);
    }
    case TERMINATE_SIG: {
      return Q_TRAN(&ToasterOven_final);
    }
  }
  return Q_SUPER(&QHsm_top);
}
/*******************************/
QState ToasterOven_off(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter *e */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("toaster-off");
      me->doorClosed_history = (QStateHandler)&ToasterOven_off;
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_doorClosed);
}
/*******************************/
QState ToasterOven_heating(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter *e */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("heater=On");
      return Q_HANDLED();
    }
    case Q_EXIT_SIG: {
      printf("heater-off;");
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_doorClosed);
}
/***********************************************************/
QState ToasterOven_toasting(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("toasting;");
      me->doorClosed_history = (QStateHandler)&ToasterOven_toasting;
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_heating);
}
/***********************************************************/
QState ToasterOven_baking(ToasterOven *me, QEvent const *e) {
  (void)me; /* avoid compiler warning about unused parameter */
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("baking;");
      me->doorClosed_history = (QStateHandler)&ToasterOven_baking;
      return Q_HANDLED();
    }
  }
  return Q_SUPER(&ToasterOven_heating);
}
/***********************************************************/
QState ToasterOven_doorOpen(ToasterOven *me, QEvent const *e) {
  switch (e->sig) {
    case Q_ENTRY_SIG: {
      printf("door-open, lamp-On;");
      return Q_HANDLED();
    }
    case Q_EXIT_SIG: {
      printf("lamp-off;");
      return Q_HANDLED();
    }
    case CLOSE_SIG: {
      return Q_TRAN(me->doorClosed_history); /* transition to HISTORY */
    }
  }
  return Q_SUPER(&QHsm_top);
}
```

- (1) 每个 QEP 应用程序都需要包含 qep_port.h（参见第 4 章第 4.8 节），
- (2) ToasterOven 状态机将“doorClosed”状态的历史声明为数据成员。
- (3) doorClosed_history 变量在最顶层的初始转换中根据图 5.12 的图表进行初始化。
- (4-6) “doorClosed”状态的所有叶子子状态的入口动作都会在 doorClosed_history 变量中记录进入这些子状态的历史。叶子子状态是没有进一步子状态的子状态（参见第 2 章第 2.3.8 节）。
- (7) 向历史转换是使用标准宏 Q_TRAN() 实现的，其中转换的目标是 doorClosed_history 变量。

### 5.5.5 后果

向历史状态模式具有以下后果：

- 它要求为每个复合状态提供一个单独的 QStateHandler 指针，指向状态处理器函数（历史变量），以存储该状态的历史。
- 向历史伪状态（包括深历史和浅历史）使用常规 Q_TRAN() 宏进行编码，其中目标指定为历史变量。
- 实现深历史伪状态（参见第 2 章第 2.3.12 节）要求在相应复合状态的每个叶子子状态的入口动作中显式设置历史变量。
- 实现浅历史伪状态（参见第 2 章第 2.3.12 节）要求在所需级别的每个退出动作中显式设置历史变量。例如，图 5.12 中“doorClosed”状态的浅历史要求在从“toasting”退出的动作中将 doorClosed_history 设置为 &ToasterOven_toasting，在从“baking”退出的动作中将其设置为 &ToasterOven_baking，依此类推，适用于“doorClosed”的所有直接子状态。

