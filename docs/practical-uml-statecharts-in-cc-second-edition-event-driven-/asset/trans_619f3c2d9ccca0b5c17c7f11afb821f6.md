

## Listing 12.19 抢占式 QK-nano 调度器
(file <qp>/qpn/source/qkn.c)

```
(1) void QK_schedule(void) QK_REENTRANT {
    static uint8_t const Q_ROM Q_ROM_VAR log2lkup[] = {
        0, 1, 2, 2, 3, 3, 3, 3, 4, 4, 4, 4, 4, 4, 4, 4
    };
    static uint8_t const Q_ROM Q_ROM_VAR invPow2lkup[] = {
        0xFF, 0xFE, 0xFD, 0xFB, 0xF7, 0xEF, 0xDF, 0xBF, 0x7F
    };
}
(2) uint8_t p;    /* the new highest-priority active object ready to run */
    /* determine the priority of the highest-priority AO ready to run */
#if (QF_MAX_ACTIVE > 4)
    if ((QF_readySet_ & 0xF0) != 0) {    /* upper nibble used? */
(3)        p = (uint8_t)((Q_ROM_BYTE(log2lkup[QF_readySet_ >> 4]) + 4));
    }
    else {    /* upper nibble of QF_readySet_ is zero */
(4)        p = Q_ROM_BYTE(log2lkup[QF_readySet_]);
    }
}
(5)    if (p > QK_currPrio_) {    /* is the new priority higher than the current? */
(6)        uint8_t pin = QK_currPrio_;    /* save the initial priority */
(7)        do {
(8)            QK_currPrio_ = p;    /* new priority becomes the current priority */
(9)            QF_INT_UNLOCK();    /* unlock interrupts to launch the new task */
            /* dispatch to HSM (execute the RTC step) */
(10)       #ifdef QF_FSM_ACTIVE
            QHsm_dispatch((QHsm *)Q_ROM_PTR(QF_active[p].act));
(11)       #else
            QFsm_dispatch((QFsm *)Q_ROM_PTR(QF_active[p].act));
(12)       #endif
            QF_INT_LOCK();    /* set cb and a again, in case they change over the RTC step */
(13)        QF_pCB_ = &QF_active[p];
(14)        l_act = *(QActive *)Q_ROM_PTR(QF_pCB_->act);
(15)        } while ((--l_act->nUsed) == (uint8_t)0); /* is queue becoming empty? */
            /* clear the ready bit */
(16)        QF_readySet_ &= Q_ROM_BYTE(invPow2lkup[p]);
        } else {
(17)            Q_SIG(l_act) = ((QEvent *)Q_ROM_PTR(QF_pCB_->queue))[l_act->tail].sig;
            #if (Q_PARAM_SIZE != 0)
(18)            Q_PAR(l_act) =
#endif
				((QEvent *)Q_ROM_PTR(QF_pCB_->queue))[l_act->tail].par;
(19)			if (l_act->tail == (uint8_t)0) {					/* wrap around? */
(20)				 l_act->tail = Q_ROM_BYTE(QF_pCB_->end); /* wrap the tail */
				 }
(21)			 --l_act->tail;					 /* always decrement the tail */
			 }
			 /* determine the highest-priority AO ready to run */
(22)		 if (QF_readySet_ != (uint8_t)0) {
			#if (QF_MAX_ACTIVE > 4)
(23)				 if ((QF_readySet_ & 0xF0) != 0) {		 /* upper nibble used? */
(24)					 p = (uint8_t)(Q_ROM_BYTE(log2lkup[QF_readySet_ >> 4]) + 4);
				 }
			#else
				 /* upper nibble of QF_readySet_ is zero */
			#endif
(25)				 p = Q_ROM_BYTE(log2lkup[QF_readySet_]);
			 }
			 else {
(26)				 p = (uint8_t)0;				 /* break out of the loop */
			 }
(27)		 } while (p > pin);					 /* is the new priority higher than initial? */
(28)		 QK_currPrio_ = pin;					 /* restore the initial priority */
(29)	 }
```

- (1) QK-nano 调度器必然是一个可重入函数。调度器总是在中断锁定的情况下被调用，但可能需要在内部解锁中断以启动任务。

- (2) 栈变量 'p' 将保存新的最高优先级活动对象（任务）的优先级，该任务已准备好运行。

> 注意
> 
> 'p' 变量 *必须* 必然分配在栈上，因为每个抢占级别都需要计算一个单独的副本，用于最高优先级的已准备运行的活动对象。编译器绝不应将 'p' 变量放置在静态内存中。出于这个原因，QK_schedule_() 函数在第 (1) 行被声明为“可重入”。

- (3,4) 通过二进制对数查找表，可以快速找到事件队列非空的最高优先级活动对象，其方式与 Listing 12.16(16-18) 中已解释的完全相同。

- (5) QK 调度器只有在新优先级高于当前正在执行任务的保存优先级时，才能启动任务。

> **注意**
> 
> QK-nano 调度器是一个间接递归函数。调度器调用任务函数，这些函数可能向其他任务发布事件，而其他任务又会调用调度器（同步抢占）。调度器也可能被中断服务例程（ISR）抢占，这些 ISR 在退出时也会调用调度器（异步抢占）。然而，这种递归只能在任务优先级持续增加的情况下继续。向较低或相同优先级任务（向自身发布）发布事件会因第 (5) 行的 `if` 语句而停止递归。

- (6) 为了处理抢占，QK-nano 调度器需要提高当前优先级。但是，在这样做之前，当前优先级会被保存到栈变量 `pin` 中。

> **注意**
> 
> `pin` 变量 *必须* 必然分配在栈上，因为每个抢占级别都需要保存其自身的当前优先级副本。编译器绝不应将 `pin` 变量放置在静态内存中。出于这个原因，`QK_schedule_()` 函数在第 (1) 行被声明为“可重入”。

- (7) `do` 循环将继续，只要调度器找到的优先级高于初始优先级 `pin` 的可运行任务。

- (8) 当前 QK-nano 优先级被提升到即将启动的最高优先级任务的级别。

- (9) 中断被解锁以启动新的 RTC 任务。

- (10,11) 当前事件被分发到活动对象状态机。

> **注意**
> 
> 将事件分发到状态机代表活动对象线程的 `run-to-completion step`。请注意，RTC 任务是在中断解锁的情况下执行的。

- (12) 在处理完当前事件后，中断被再次锁定以更新活动对象事件队列的状态。

- (13) 全局指针 QF_PCB_ 被设置为指向位于 ROM 中的活动对象 &QF_active[p] 的控制块。

- (14) 静态活动对象指针 l_act 被设置为指向优先级为 'p' 的活动对象。

> 注意
> 
> l_act 指向的活动对象与在第 10-11 行刚刚完成 RTC 步骤的对象相同。但是，我没有更早设置 l_act，因为当中断被解锁时，局部变量 l_act 可能已经改变。

- (15) 队列中的事件数量被递减，并与零进行比较。

- (16) 如果队列即将变为空，则通过使用 invPow2Lookup[] 查找表进行掩码操作，清除 QF_readySet_ 位图中的相应位。

- (17,18) 下一个事件从尾索引处的环形缓冲区复制到状态机内部的当前事件中。

- (19,20) 检查尾索引是否绕回。

- (21) 尾索引始终被递减。

- (22) 如果仍有活动对象准备运行。

- (23-25) 调度器找出下一个准备运行的最高优先级活动对象。

- (26) 如果 QF_readySet_ 证明为空，QK-nano 内核就没有更多工作要做了。变量 'p' 被设置为零，以便在下一步中终止 do-while 循环。

- (27) 只要 QK-nano 调度器仍然找到优先级高于初始优先级 pin 的可运行任务，while 条件就会循环回到步骤 7。

- (28) 循环终止后，当前 QK-nano 优先级必须恢复到初始级别。

- (29) QK-nano 调度器总是在中断锁定的情况下返回。

## 12.6.4 QK-nano 中的中断处理

QK-nano 通常可以与 C 编译器合成的中断服务例程（ISR）一起工作，大多数嵌入式 C 交叉编译器都支持这种 ISR。然而，与非抢占式 vanilla 内核不同，抢占式 QK-nano 内核必须在进入和退出每个 ISR 时收到通知，以处理潜在的异步抢占。ISR 入口和退出时所需的特定操作取决于 ISR 的中断锁定策略。

当允许中断嵌套时（在 qpn_port.h 中定义了宏 QF_ISR_NEST），QK-nano 中的中断处理与第 10.3.3 节中针对完整版本 QK 描述的完全相同。特别是，中断嵌套计数器 QK_intNest_ 必须在中断入口时递增，在中断退出时递减。只有当中断嵌套计数器为零时，QK-nano 调度器才能被调用，这意味着调用的 ISR 没有嵌套在另一个 ISR 之上。

然而，当不允许中断嵌套时（在 qpn_port.h 中未定义宏 QF_ISR_NEST），QK-nano 允许比完整版本 QK 更简单的中断处理。具体来说，当中断不能嵌套时，您不需要在 ISR 入口时递增中断嵌套计数器（QK_intNest_），也不需要在 ISR 退出时递减它。事实上，当宏 QF_ISR_NEST 未定义时，QK_intNest_ 计数器甚至不可用。这种简化是可能的，因为 QP-nano 使用事件发布函数 QActive_postISR() 的特殊 ISR 版本，该版本不会调用 QK-nano 调度器。因此，无需在 ISR 内部防止同步抢占。Listing 12.20 显示了不允许中断嵌套时的简化中断处理。

```
Listing 12.20 ISR structure when interrupt nesting is not allowed

void interrupt yourISR(void) { /* typically entered with interrupts locked */
    /* QK_ISR_ENTRY() - empty */
    Clear the interrupt source, if necessary
    Execute ISR body, including calling QK-nano services, such as:
    QActive_postISR() or QK_tick()
    Send the EOI instruction to the interrupt controller, if necessary
    QK_SCHEDULE_(); /* QK_ISR_EXIT() */
}
```

