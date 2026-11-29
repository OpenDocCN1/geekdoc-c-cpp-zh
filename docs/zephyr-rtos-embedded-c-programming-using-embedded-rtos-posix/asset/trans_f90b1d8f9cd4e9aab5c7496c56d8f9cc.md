

```c
fork2 = fork(my_id);
} else {
    fork1 = fork(my_id);
    fork2 = fork(my_id + 1);
}

while (1) {
    int32_t delay;
    print_phil_state(my_id, " STARVING ", 0);
    take(fork1);
    print_phil_state(my_id, " HOLDING ONE FORK ", 0);
    take(fork2);
    delay = get_random_delay(my_id, 25);
    print_phil_state(my_id, " EATING [ %s%d ms ]", delay);
    k_msleep(delay);
    drop(fork2);
    print_phil_state(my_id, " DROPPED ONE FORK ", 0);
    drop(fork1);
    delay = get_random_delay(my_id, 25);
    print_phil_state(my_id, " THINKING [ %s%d ms ]", delay);
    k_msleep(delay);
}
}
```

（全局）叉子数组可以静态或动态创建。根据哲学家的 ID 分配两个叉子给哲学家。叉子项的创建方式如下：

```c
static void init_objects(void) {
#if !STATIC_OBJS
for (int i = 0; i < NUM_PHIL; i++) {
    fork_init(fork(i));
}

#endif
}
```

可以尝试各种线程优先级策略。例如，可以设置如下配置：六位哲学家，其中两个哲学家线程为协作线程（优先级 -2/-1），其余四个为抢占式线程（优先级 0-3），如下代码片段所示：

```c
static void start_threads(void) {
    for (int i = 0; i < NUM_PHIL; i++) {
        int prio = new_prio(i);
        k_thread_create(&threads[i], &stacks[i][0], STACK_SIZE, philosopher, INT_TO_POINTER(i), NULL, NULL,
        prio, K_USER, K_FOREVER);
#ifdef CONFIG_THREAD_NAME
        char tname[CONFIG_THREAD_MAX_NAME_LEN];
        snprintf(tname, CONFIG_THREAD_MAX_NAME_LEN,
            "Philosopher %d", i);
        k_thread_name_set(&threads[i], tname);
#endif /* CONFIG_THREAD_NAME */
        k_object_access_grant(fork(i), &threads[i]);
        k_object_access_grant(fork((i + 1) % NUM_PHIL),
            &threads[i]);
        k_thread_start(&threads[i]);
    }
}
```

前面的代码片段使用了函数 `k_object_access_grant()`。这是必要的，因为用户线程不能直接操作内核对象（如互斥量或信号量）来通过系统调用操作内核对象。要对内核对象执行系统调用，系统调用处理函数会检查内核对象地址是否有效，以及调用线程是否具有操作它所需的权限。有关系统调用和内核对象的更多信息，请参阅 Zephyr 文档 [6]。

`main()` 函数的代码非常简单：

```c
void main(void) {
    display_demo_description();
#if CONFIG_TIMESLICING
    k_sched_time_slice_set(5000, 0);
#endif
    init_objects();
    start_threads();
#ifdef CONFIG_COVERAGE
    /* Wait a few seconds before main() exit, giving the
       sample the opportunity to
       dump some output before coverage data gets emitted */
    k_sleep(K_MSEC(5000));
#endif
}
```

构建并运行应用程序后，控制台窗口中应显示类似以下内容：

### 演示描述

--------------------------------

哲学家就餐问题（一个经典的多线程同步问题）的一个解决方案实现。

此特定实现演示了使用不同优先级的多个可抢占和协作线程，以及动态互斥量和线程睡眠。

```
Philosopher 0 [P: 3] STARVING
Philosopher 1 [P: 2] THINKING [ 375 ms ]
Philosopher 2 [P: 1] HOLDING ONE FORK
*** Booting Zephyr OS build v2.7.0-rc2-7-god538447144c ***
Philosopher 4 [C:-1] THINKING [ 650 ms ]
Philosopher 5 [C:-2] EATING [ 775 ms ]
Philosopher 0 [P: 3] EATING [ 750 ms ]
```

哲学家就餐问题的重要性在于，它说明了想象力和“思想场景”在探索多线程应用程序开发中的力量。

作为练习，尝试更改哲学家就餐问题的“行为。”以便在运行代码时，可能会出现死锁。

## 生产者和消费者与多线程

生产者-消费者问题在多任务应用程序中经常出现。生产者-消费者问题家族的最初描述归功于 Edsger Dijkstra，他描述了这些问题的一些初始解决方案。我们在哲学家就餐问题的背景下已经接触过 Edsger Dijkstra。不太多人了解他，但他曾被描述为“扛着计算机科学走路的人”[6]。

在生产者-消费者场景中，生产者和消费者是两个共享共同缓冲区或队列的独立线程。生产者生成某种数据并将其推入缓冲区，而消费者则从共享缓冲区提取数据并对其进行处理（即消费数据）。生产者-消费者实现必须了解并能够处理各种问题。生产者和消费者不得同时尝试更新共享队列，因为这可能导致数据丢失，或数据处于不一致状态。在生产和消费数据的速率不匹配的情况下，可能会出现诸如生产者需要担心溢出有限大小（有界）队列的可能性，或者消费者消费数据的速度快于生产速度，在队列为空时必须暂停等情况。现实世界场景中，涉及多个生产者和多个消费者使用同一共享缓冲区的情况非常常见。

## Zephyr RTOS 生产者-消费者示例

本节将探讨基本的 Zephyr RTOS 消费者-生产者示例 [8]。该示例是一个“多部分示例”，涵盖了简单“生产者-消费者”示例中未涉及的许多方面。

本示例中的场景涉及一个“示例驱动程序”，它从某个源接收传入数据，并在每次接收到数据项时生成一个带有指向接收数据的指针的中断。

数据由应用程序代码处理，然后将转换（处理后）的数据发送回驱动程序。图 4-9 说明了从设备移动和处理数据、对其进行转换，然后将转换后的数据写回设备的过程。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_187_0.png)

### 图 4-9. Zephyr 生产者-消费者示例消息处理流

示例代码中使用了许多 Zephyr 特性。使用的特性包括使用具有自身内存域的逻辑应用程序、创建和分配内核系统内存堆（`sys_heap`，其中堆被分配到其自身的内存分区），以及配置和使用线程资源池。在应用程序中，消息队列（`k_msgq`）用于驱动程序与生产者应用程序之间的数据传输，内核队列（`k_queue`）用于应用程序线程之间的数据交换。

`prod_consumer` 示例涉及两个应用程序：应用程序 A 和应用程序 B。

应用程序 A 与驱动程序交互并缓冲传入数据，应用程序 B 处理数据。该场景假设涉及的数据是不可信且可能具有恶意的，因此应用程序 B 与其他所有内容隔离（沙箱化），并拥有两个用于发送/接收数据项的队列。

应用程序代码的“类伪代码”描述说明了生产者-消费者示例的基本方面，以帮助更好地理解以下各种代码片段。

### 应用程序 A 的伪代码

- 为应用程序 A 定义一个堆。
- 为应用程序 A 定义一个内存分区。
- 为驱动程序回调与应用程序监视器线程之间的 IPC 定义一个消息队列。
- 创建一个线程入口点函数，该函数将获取应用程序 B 处理的数据并将其写回虚拟设备驱动程序。
- 定义一个 ISR 级回调函数（注意此函数在监督模式下运行），该函数将把数据从设备移动到将执行数据处理的用户模式工作线程。示例中使用消息队列，因为它在缓冲这些数据时会自动执行数据复制。

应用程序 A 和应用程序 B 使用的共享内存通过以下方式设置：

- 定义一个应用程序内存分区
- 定义一个要放置到此共享内存中的内存池
- 定义队列用于在应用程序 A 和应用程序 B 之间共享数据

### 应用程序 B 的伪代码

- 为应用程序 B 定义一个堆。
- 为应用程序 B 定义一个内存分区。
- 定义一个处理器线程函数，该函数将从传入共享队列获取数据，对该数据进行一些处理，并将处理后的数据放入传出共享队列。

