
第8.2节)。如果使用QK抢占式内核，需要包含qk_port.h头文件（参见第10章）。

- (19) 如果从QHsm或QSsm派生QActive，则需要包含qep_port.h头文件（参见第8.1.4节）。由于QHsm基类是默认类，大多数情况下都需要包含qep_port.h。

如果选择用自己的事件处理器替换QEP，则需要包含qevent.h头文件，而非qep_port.h。此外，可能还需要包含<stdint.h>头文件，并定义清单8.2中描述的宏。

- (20) 如果为活动对象使用原生QF事件队列，则需要包含qqueue.h头文件。如果应用程序使用"原生"线程安全队列（参见第7章第7.8.4节）或通过QActive_defer() / QActive_recall()机制进行事件延迟（参见第7章第7.5.4节），则可能还需要包含qevque.h。

- (21) 如果为事件池使用原生QF内存池，则需要包含qmpool.h头文件。如果应用程序使用原生QF内存池分配内存（参见第7章第7.9节），则可能还需要包含qmpool.h。

- (22) 仅在使用原生QF"香草"内核时才需要包含qvanilla.h头文件。请注意，qvanilla.h已包含qqueue.h、qmpool.h和qpset.h，因此无需重复包含。

- (23) 始终需要包含与平台无关的QF头文件qf.h。通常，应将qf.h作为最后包含的头文件，因为它通常依赖于其他头文件。例如，QActive中操作系统相关数据成员的类型定义必须在qf.h中位于QActive类声明之前定义。

## 仅在QF内部使用，而非应用程序中使用的接口

在此行以下，需指定仅在QF内部使用的PAL元素，以便将框架源代码适配到特定平台。这些元素通常不用于应用程序。我采用的命名约定是将此类内部元素以下划线结尾，您应将其视为危险信号，以避免在应用程序代码中使用它们。

## 活动对象事件队列操作

仅在将原生QF活动对象事件队列与传统阻塞式操作系统或RTOS一起使用时，才需要本节。第7章“原生QF活动对象队列”解释了这些宏在QF源代码中使用的上下文。

- (24) 宏QACTIVE_EQUEUE_WAIT_()封装了阻塞原生QF事件队列的机制。请注意，此宏从临界区调用。该宏可能会暂时解锁中断，但在返回之前必须恢复临界区。我在Linux移植（第8.3节）中提供了此宏的示例。

- (25) 宏QACTIVE_EQUEUE_SIGNAL_()封装了向等待事件队列的线程发送信号的机制。请注意，此宏从临界区调用。该宏在返回之前必须退出临界区。我在Linux移植（第8.4节）中提供了此宏的示例。

- (26) 宏QACTIVE_EQUEUE_ONEMPTY_()通知底层内核活动对象事件队列即将变为空。此类通知由第8.2节讨论的协作式“香草”内核以及第10章中介绍的抢占式运行至完成QK内核的QF移植所要求。

## QF事件池操作

仅在将QF移植到外部OS/RTOS时才需要本节。所有独立的QF移植（例如移植到原生“香草”协作内核或QK抢占式内核）均不需要本节。我在第8.3节中提供了使用μC/OS-II RTOS内存分区的本节示例。

- (27) 宏QF_EPOOL_TYPE_指定此移植中使用的事件池的数据类型。

- (28) 宏QF_EPOOL_INIT_()指定事件池对象的初始化函数。

- (29) 宏QF_EPOOL_EVENT_SIZE_()返回给定事件池的块大小。

- (30) 宏QF_EPOOL_GET_()从给定事件池获取内存块。

- (31) 宏QF_EPOOL_PUT_()将内存块回收到给定事件池。

## 8.1.6 qf_port.c源文件

qf_port.c源文件定义了QF移植的平台特定代码。并非所有QF移植都需要此文件。事实上，只有移植到外部RTOS或OS时通常才需要一些“胶水代码”来将框架与外部OS/RTOS连接。特别是，对于简单的“香草”内核，您不需要提供任何此类“胶水代码”，因为它完全可移植且已与QF完全集成（参见第7章第7.11节）。QK抢占式内核可能需要移植，就像任何其他抢占式实时内核一样，但在这种情况下，您将移植QF而非QF（参见第10章）。同样，QK不需要qf_port.c。清单8.4显示了外部RTOS/OS的qf_port.c源文件的一般布局。

```
Listing 8.4 The qf_port.c source file

(1) #include "qf_pkg.h"
(2) #include "qassert.h"

(3) Q_DEFINE_THIS_MODULE(qf_port)
    /* Global objects ....................................................*/
    ...
    /* Local objects .....................................................*/
    ...
    ...
(4) char const Q_ROM * Q_ROM_VAR QF_getPortVersion(void) {
    static const char Q_ROM Q_ROM_VAR version[] = "4.0.00";
    return version;
}
/* ....................................................................*/
(5) void QF_init(void) {
    ...
}
/* ....................................................................*/
(6) void QF_run(void) {
    ...
}
/*..........................................................................*/
(7) void QActive_stop(void) {
    ...
}
/*..........................................................................*/
(8) void QActive_start(QActive *me,
    uint8_t prio,
    QEvent const * const QSto[], uint32_t const tSlo, /* ... */
    void *stkSto, uint32_t const stkSize, /* ... */
    QEvent const *ie) /* ... */
{
    ...
    me->prio = prio; /* ... */
    QF_add(me); /* ... */
    QF_ACTIVE_INIT_(me, ie); /* ... */
    /* Initialize the event queue object ... */
    /* Create and start the thread ... */
}
(14) void QActive_stop(QActive *me) {
    /* Cleanup me->QEQueue or me->osObject */
    /*
     * You need to define QActive_postFIFO(), QActive_postLIFO(), and
     * QActive_get() only if your QF port uses the queue facility from
     * the underlying OS/RTOS.
     */
    void QActive_postFIFO(QActive *me, QEvent const *e) {
    QF_INT_LOCK_KEY_;
    QF_INT_LOCK_();
    if (e->dynamic_ == (uint8_t)0) { /* ... */
    ++((QEvent *)e)->dynamic_; /* ... */
    }
    QF_INT_UNLOCK_();
    /* Post event pointer 'e' to the message queue ... */
    */
    void QActive_postLIFO(QActive *me, QEvent const *e) {
    QF_INT_LOCK_KEY_;
    QF_INT_LOCK_();
    if (e->dynamic_ == (uint8_t)0) { /* ... */
    ++((QEvent *)e)->dynamic_; /* ... */
    }
    QF_INT_UNLOCK_();
    /* Post event pointer 'e' ... */
    */
* accepted the event pointer.
*/
/*==========================================================
QEvent const *QActive_get_(QActive *me) {
/* Get the next event from the active object queue 'me->eQueue'.
* Block indefinitely as long as the queue is empty. Assert no errors
* in the queue operation. Return the event pointer to the caller.
*/
)
```

- (1) qf_port.c源文件被视为QF源代码的一部分，因此需要访问更广泛的“包作用域”QF接口qf_pkg.h，该文件位于<qps>\qc\qf\source\。qf_pkg.h头文件包含qf_port.h，但还定义了一些仅在QF组件内部共享的内部宏和对象。

- (2) 通常，qf_port.c源文件使用QP断言。

- (3) 如第6章第6.7.3节“C和C++中的可自定义断言”中所述，宏Q_DEFINE_THIS_MODULE()定义模块名称，该名称随后在该模块中实现的所有断言中被引用。

- (4) 如果要跟踪此特定QF移植的版本，可以定义函数QF_getPortVersion()，该函数返回版本字符串编号。字符串编号通常放置在ROM中。

- (5) 函数QF_init()处理底层OS/RTOS的特定初始化。

- (6) 函数QF_run()将控制权移交给QF以运行应用程序。QF_run()通常在main()中调用，前提是已初始化QF并使用QActive_start()启动至少一个活动对象。只要QF处于控制状态，QF_run()就不会返回到调用者。

- (7) 函数QF_stop()停止QF框架的执行。此函数的效果可能不是立即生效。例如，如果QF_run()是以这种方式实现的，它可能只是设置一个内部标志以终止QF_run()内部的循环。在设计QF_stop()时，还应确保在控制权移交回之前调用回调QF_onCleanup()。
