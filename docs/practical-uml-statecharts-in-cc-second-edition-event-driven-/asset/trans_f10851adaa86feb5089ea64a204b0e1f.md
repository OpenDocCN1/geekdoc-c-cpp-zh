

从事件队列中提取事件，只要队列为空，就能高效地阻塞循环。对于从队列中获得的每个事件，事件循环都会调用与活动对象关联的 dispatch() 函数。dispatch() 函数既执行事件的分发，也执行事件的处理，类似于传统事件驱动架构中的事件处理器函数。

![](img/7492738fd56bd2632c3f3134e0cf0873_300_0.png)

## 6.3.1 System Structure

事件队列、事件循环以及状态机的事件处理器都是通用的，因此属于通用实时框架的一部分。应用程序由特定的状态机实现组成，框架通过 dispatch() 状态机操作间接调用这些实现。

Figure 6.6 shows the relationship between the application, the real-time framework, and the real-time kernel or RTOS. I use the QF real-time framework as an example, but the general structure is typical for any other framework of this type. The design is layered, with an RTOS at the bottom providing the foundation for multitasking and basic services like message queues and deterministic memory partitions for storing

![](img/7492738fd56bd2632c3f3134e0cf0873_301_0.png)

Figure 6.6: Package diagram illustrating the relationship among the real-time framework, the kernel/RTOS, and the application.

events. Based on these services, the QF real-time framework supplies the QActive class for derivation of active objects. The QActive class in turn derives from the QHsm base class, which means that active objects are state machines and inherit the dispatch() operation defined in the QHsm base class (see Chapter 4). Additionally, QActive contains a thread of execution and an event queue, typically based on the message queue of the underlying RTOS. An application extends the real-time framework by deriving active objects from the QActive base class and deriving events with parameters from the QEvent class.

> **NOTE**
> 
> 大多数框架高度依赖面向对象的类和继承概念，作为扩展和定制框架的关键技术。如果您使用 C 语言编程且这些概念对您来说是新的，请参阅第 1 中的侧边栏“C 中的单继承”。在第 7 中，您将看到 QF 实时框架及其派生的应用程序可以相当自然地用标准、可移植的 C 语言实现。

应用程序通过框架 API（由球插座 UML 表示法指示）使用 QF 通信和定时服务；然而，应用程序通常不需要直接访问 RTOS API。因此，实时框架可以充当 RTOS 抽象层。框架有效地将应用程序与底层 RTOS 隔离。更改框架所基于的 RTOS 需要对框架进行移植，但不会影响应用程序。我将在第 8 中演示此方面，其中我将讨论 QF 的移植。

## 6.3.2 Asynchronous Communication

如图 6.5(A) 所示，活动对象仅通过其事件队列接收事件。所有事件都以 *异步* 方式传送，这意味着事件生产者只是将事件发布到接收方活动对象的事件队列中，而不会排队等待事件的实际处理。

系统不对来自中断的外部事件和源自活动对象的内部事件做区分。如图 6.5(A) 所示，活动对象可以将事件发布到任何其他活动对象，包括自身。所有事件都得到统一处理，无论其来源如何。

## 6.3.3 Run-to-Completion

每个活动对象以运行至完成 (RTC) 方式处理事件，这由活动对象的事件循环结构保证。如图 6.5(B) 所示，`dispatch()` 操作必须必然完成并返回到事件循环，之后才能从队列中提取下一个事件。RTC 事件处理是状态机正确执行的基本要求。

在活动对象的情况下，每个对象都有自己的执行线程，因此非常重要的一点是清楚地区分 RTC 概念与线程抢占概念 [OMG 07]。特别是，RTC 并不意味着活动对象线程必须独占 CPU，直到 RTC 步骤完成。在抢占式多任务内核下，RTC 步骤可以被在同一 CPU 上执行的另一个线程抢占。这由底层多任务内核的调度策略决定，而非由活动对象计算模型决定。当挂起的线程再次分配到 CPU 时间时，它将从抢占点恢复事件处理，并最终完成事件处理。只要抢占线程和被抢占线程不共享任何资源，就不存在并发风险。

## 6.3.4 Encapsulation

也许活动对象最重要的特征（活动对象实际上也正是由此得名）是其严格的 *封装*。封装意味着活动对象不共享数据或任何其他资源。图 6.5(A) 通过在每个活动对象周围绘制一个厚实的不透明封装外壳，并将内部状态机显示为灰色（因为它们实际上不应从外部可见）来说明这一点。

如前一节所述，不共享任何资源（封装）允许活动对象相互自由抢占，而无需担心损坏内存或其他资源。与外部世界以及活动对象之间唯一允许的通信方式是异步事件交换。事件交换和排队完全由实时框架控制，或许会借助底层多任务内核的帮助，并且保证是线程安全的。

尽管封装传统上与面向对象编程 (OOP) 联系在一起，但它实际上早于 OOP，并且不需要面向对象语言或任何花哨的工具。封装不是一个抽象的理论概念，而只是一种基于信息隐藏概念的有纪律的系统设计方式。经验丰富的软件开发人员已经学会了对共享（全局）数据和各种互斥机制（如信号量）保持极度警惕。相反，他们将数据绑定到任务，并仅允许任务通过消息传递进行通信。例如，嵌入式系统老兵 Jack Ganssle 提供了以下建议 [Ganssle 98]。

> "新手用户常常忽略复杂消息传递机制的重要性，而这些机制是所有商业操作系统的标准组成部分。队列和邮箱让任务能够安全地通信……操作系统的通信资源让你可以干净利落地传递消息，无需担心被其他任务损坏。正确实现的代码让你能够生成面向对象编程 (OOP) 第一条原则的实时类比：封装。保持任务的所有数据都在本地，绑定到代码本身，并对系统其余部分隐藏。" ——Jack Ganssle

虽然可以肯定的是，消息队列、临界区、信号量或条件变量等操作系统机制可用于构建实时框架，但应用程序员不需要直接使用这些常常令人棘手的机制。封装让程序员可以在无需考虑多任务处理的情况下实现活动对象的内部结构。例如，应用程序员不需要知道如何正确使用信号量，甚至不需要知道它是什么。不过，只要活动对象是封装的，活动对象系统就可以安全地执行，充分利用多任务处理的所有优势，例如对事件的最佳响应和良好的 CPU 利用率。

