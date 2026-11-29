

```
static bool print_channel_data_iterator(const struct zbus_channel *chan, void *user_data) {
    int *count = user_data;
    LOG_INF("%d - Channel %s:", *count, zbus_chan_name(chan));
    LOG_INF(" Message size: %d", zbus_chan_msg_size(chan));
    LOG_INF(" Observers:");
    ++(*count);
    struct zbus_channel_observation *observation;
    for (int16_t i = *chan->observers_start_idx, limit = *chan->observers_end_idx; i < limit; ++i) {
        STRUCT_SECTION_GET(zbus_channel_observation, i, &observation);
        LOG_INF(" - %s", observation->obs->name);
    }
    struct zbus_observer_node *obs_nd, *tmp;
    SYS_SLIST_FOR_EACH_CONTAINER_SAFE(chan->observers, obs_nd, tmp, node) {
        LOG_INF(" - %s", obs_nd->obs->name);
    }
    return true;
}

static bool print_observer_data_iterator(const struct zbus_observer *obs, void *user_data) {
    int *count = user_data;
    LOG_INF("%d - %s %s", *count, obs->queue ? "Subscriber" : "Listener", zbus_obs_name(obs));
    ++(*count);
    return true;
}

int main(void) {
    int count = 0;
    LOG_INF("Channel list:");
    zbus_iterate_over_channels_with_user_data(print_channel_data_iterator, &count);
    count = 0;
    LOG_INF("Observers list:");
    zbus_iterate_over_observers_with_user_data(print_observer_data_iterator, &count);
    return 0;
}
```

Running the preceding code will produce output such as the following:

```
D: Channel list:
D: 0 - Channel acc_chan:
D:     Message size: 12
D:     Observers:
D:         - my_listener
D:         - my_subscriber
D: 1 - Channel version_chan:
D:     Message size: 4
D:     Observers:
D: Observers list:
D: 0 - Listener my_listener
D: 1 - Subscriber my_subscriber
```

## 虚拟分布式事件分发器（VDED）概述

虚拟分布式事件分发器（VDED）实现了负责将通知/消息发送到观察者的总线逻辑。VDED 逻辑在发布动作内部运行，与发布动作处于相同的线程上下文中。由于它可能会阻塞，VDED 不能在中断服务例程（ISR）内部运行，因此，ISR 应该仅间接访问通道，使用诸如工作队列之类的延迟处理机制。

分发事件时涉及的 VDED 步骤序列符合以下模式：

- 获取通道互斥锁。
- 通过直接的原始 memcpy() 将要分发的新消息接收到通道中。
- 执行监听器回调方法。
- 将消息的副本发送给每个消息订阅者，并按照订阅者在通道观察者列表中出现的相同顺序，将通道的引用推送到每个订阅者的通知消息队列中。
- 由于通道仍处于锁定状态，监听器可以使用 zbus_chan_const_msg() 函数直接对常量消息引用执行非复制快速访问。
- 最后，发布函数解锁通道。

## VDED 执行场景演练

以下示例来自 Zephyr 文档，说明了一个基本的 VDED 执行场景。即使对于这样相对简单的场景，实现所有底层代码也需要投入大量精力和代码测试。值得注意的是，Zephyr RTOS 代码在发布前会经过相当严格的测试。

考虑一个由四个线程组成的场景，按升序优先级排列为 S1、MS2、MS1 和 T1（最高优先级）；两个监听器 L1 和 L2；以及一个单通道 A。在此场景中，L1、L2、MS1、MS2 和 S1 观察通道 A。优先级顺序为 T1 > MS1 > MS2 > S1，T1 具有最高优先级。

图 11-4 显示了上述情况。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_562_0.png)

**图 11-4.** 虚拟分布式事件分发器（VDED）场景示例

假设通道 A 定义如下（仅用于说明目的）：

```
ZBUS_CHAN_DEFINE(a_chan,
    struct a_msg,
    NULL,
    NULL,
    ZBUS_OBSERVERS(L1, L2, MS1, MS2, S1),
    ZBUS_MSG_INIT(0)
);
/* Name */
/* Message type */
/* Validator */
/* User Data */
/* observers */
/* Initial value {0} */
```

图 11-5 说明了此特定场景的 VDED 执行情况。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_563_0.png)

**图 11-5.** 虚拟分布式事件分发器（VDED）场景时序示例

涉及的步骤（操作）如下：

- a – T1 启动，并在某个时刻向通道 A 发布。
- b – 发布（VDED）进程开始。
- VDED 锁定通道 A 的互斥锁。
- c – VDED 将 T1 消息复制到通道 A 消息中。
- d, e – VDED 按顺序执行 L1 和 L2。
- 在监听器内部，通常会调用 zbus_chan_const_msg() 函数，该函数直接访问通道 A 的消息，无需复制。
- f, g – VDED 复制消息并按顺序将其发送到 MS1 和 MS2。
- 这些线程在接收到通知后立即准备好执行。
- 但是，它们进入挂起状态，因为它们的优先级低于 T1。
- h – VDED 将通知消息推送到 S1 的队列中。
- 该线程在接收到通知后立即准备好执行。
- 但是，它进入挂起状态，因为它无法访问通道，此时通道仍处于锁定状态。
- i – VDED 通过解锁通道 A 完成发布操作。
- MS1 离开挂起状态并开始执行。
- j – MS1 完成执行。
- MS2 离开挂起状态并开始执行。
- k – MS2 完成执行。
- S1 离开挂起状态并开始执行。
- l, m, n – 由于通道 A 不再处于锁定状态，S1 离开挂起状态。
- S1 开始执行。
- 由于 S1 从通道 A 接收到了通知，它执行通道读取（使用锁定、内存复制、解锁序列），然后继续执行。
- o – S1 完成其工作负载。

在以下 VDED 执行场景中，优先级顺序现在为 T1 < MS1 < MS2 < S1。

图 11-6 说明了此场景，涉及的步骤序列如下所示。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_565_0.png)

图 11-6. 优先级更改后的虚拟分布式事件分发器（VDED）场景时序示例

- a - T1 启动，并在某个时刻向通道 A 发布。
- b - 发布（VDED）进程开始，VDED 锁定通道 A 的互斥锁。
- c - VDED 将 T1 消息复制到通道 A 消息元素中。
- d, e - VDED 按该顺序执行监听器 L1 和 L2。
- 通常，监听器调用 zbus_chan_const_msg() 直接访问消息，而无需复制它。
- f - VDED 复制消息并将其发送到 MS1。
- MS1 抢占 T1 并开始工作。
- 当 MS1 完成后，T1 可以继续执行。
- g - VDED 复制消息并将其发送到 MS2。
- MS2 抢占 T1 并开始工作。
- 之后 T1 可以执行。
- h - VDED 将通知消息推送到 S1 的队列中。
- 该线程在接收到通知后准备好执行，但进入挂起状态，因为此时通道仍处于锁定状态。
- 此时，T1 线程的优先级被提升（互斥锁的优先级继承机制）到最高挂起线程（即因通道 A 不可用而阻塞的线程）的优先级。在此例中，即为 S1 的优先级。
- 这应该使得 T1 能够及时完成 VDED 执行，而不会被优先级低于参与线程的线程抢占。
- i – VDED 通过解锁通道 A 完成发布。
- j, k, l – 由于通道 A 未锁定，S1 离开挂起状态。
- S1 现在可以运行并开始执行。
- 由于它从通道 A 接收到了通知，它将执行通道读取（使用锁定、内存复制、解锁序列）并继续执行以完成手头的工作。

## 浏览部分选定的 Zephyr ZBus 示例

Zephyr 仓库包含多个示例，演示了在 Zephyr RTOS 应用程序中使用 ZBus 的各种方式。在文档中，这些示例的描述涉及在 QEMU 模拟器中运行代码。它们也可以使用 Renode 并在各种目标开发板上运行。

在本节中，探索的 Zephyr 仓库 ZBus 示例是在 nRF52840 DK 开发板上运行的。

最后一节探讨了一个涉及传感器、执行器和 Wi-Fi 网络控制器的原型控制器应用程序。它使用 nRF70002 DK，并展示了 Zephyr Wi-Fi 章节中的一些示例可能如何扩展或重构以利用 ZBus 框架。

