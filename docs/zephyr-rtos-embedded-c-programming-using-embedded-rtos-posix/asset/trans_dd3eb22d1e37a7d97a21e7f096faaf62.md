

## Zephyr ZBus Hello World示例

本示例位于 samples/subsys/zbus/hello_world。

该示例涉及设置多个线程，并通过 Zbus 通道在它们之间建立通信。此示例的重要性在于它涵盖了大部分 ZBus API 功能，并可轻松适应和修改以用于实际应用。

prj.conf 文件显示了典型 ZBus 应用程序所需的配置。这些配置为：

```
CONFIG_LOG=y
CONFIG_LOG_MODE_MINIMAL=y
CONFIG_BOOT_BANNER=n
CONFIG_MAIN_THREAD_PRIORITY=5
CONFIG_ZBUS=y
CONFIG_ZBUS_LOG_LEVEL_INF=y
CONFIG_ZBUS_CHANNEL_NAME=y
CONFIG_ZBUS_OBSERVER_NAME=y
CONFIG_ZBUS_RUNTIME_OBSERVERS=y
```

CMakeLists.txt 文件非常简单：

```
# SPDX-License-Identifier: Apache-2.0
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(hello_world)
FILE(GLOB app_sources src/*.c)
target_sources(app PRIVATE ${app_sources})
```

该应用程序涉及两种消息，其结构在以下代码片段中显示，该片段还显示了需要包含的头文件和日志模块的声明。

## 第11章 在应用程序开发中理解和使用Zephyr ZBus

```
#include <stdint.h>
#include <zephyr/kernel.h>
#include <zephyr/logging/log.h>
#include <zephyr/zbus/zbus.h>
LOG_MODULE_DECLARE(zbus, CONFIG_ZBUS_LOG_LEVEL);
struct version_msg {
    uint8_t major;
    uint8_t minor;
    uint16_t build;
};
struct acc_msg {
    int x;
    int y;
    int z;
};
```

一种消息类型提供版本和构建信息；另一种消息提供加速度计传感器读数信息。

本示例中涉及的三个通道是：version_chan（用于版本信息）、acc_data_chan（用于加速度计传感器读数信息）以及 simple_chan（这是一个硬通道，因为它带有验证器）。simple_chan 的数据类型为 int。

定义如下代码片段所示：

```
ZBUS_CHAN_DEFINE(version_chan,
    /* Name */
    struct version_msg, /* Message type */
    NULL, /* Validator */
    NULL, /* User data */
    ZBUS_OBSERVERS_EMPTY, /* observers */
    ZBUS_MSG_INIT(.major = 0, .minor = 1,
        .build = 2) /* Initial value major 0,
        minor 1, build 2 */
);
```

```
ZBUS_CHAN_DEFINE(acc_data_chan, /* Name */
 struct acc_msg, /* Message type */
 NULL, /* Validator */
 NULL, /* User data */
 ZBUS_OBSERVERS(foo_lis, bar_sub), /* observers */
 ZBUS_MSG_INIT(.x = 0, .y = 0, .z = 0) /* Initial value */
 );
ZBUS_CHAN_DEFINE(simple_chan, /* Name */
 int, /* Message type */
 simple_chan_validator, /* Validator */
 NULL, /* User data */
 ZBUS_OBSERVERS_EMPTY, /* observers */
 0 /* Initial value is 0 */
 );
```

在此示例中，version_chan 和 simple_chan 没有观察者，而 acc_data_chan 有两个观察者，分别名为 foo_lis（监听器）和 bar_sub（订阅者）。

simple_chan 的验证器非常简单，其目的是演示如何设置和使用验证器。其代码如下：

```
static bool simple_chan_validator(const void *msg, size_t msg_size) {
    ARG_UNUSED(msg_size);
    const int *simple = msg;
    if ((*simple >= 0) && (*simple < 10)) {
        return true;
    }
    return false;
}
```

请注意 ARG_UNUSED 宏的存在，用于抑制编译器警告。

监听器回调函数仅提取一些消息数据并将其记录下来，如下一个代码片段所示：

```
static void listener_callback_example(const struct zbus_channel *chan) {
    const struct acc_msg *acc = zbus_chan_const_msg(chan);
    LOG_INF("From listener -> Acc x=%d, y=%d, z=%d", acc->x, acc->y, acc->z);
}
```

foo_lis 和 bar_sub 定义如下：

```
ZBUS_LISTENER_DEFINE(foo_lis, listener_callback_example);
ZBUS_SUBSCRIBER_DEFINE(bar_sub, 4);
```

可按此示例代码片段设置订阅者任务和运行此任务的线程：

```
static void subscriber_task(void) {
    const struct zbus_channel *chan;
    while (zbus_sub_wait(&bar_sub, &chan, K_FOREVER)) {
        struct acc_msg acc;
        if (&acc_data_chan == chan) {
            zbus_chan_read(&acc_data_chan, &acc, K_MSEC(500));
            LOG_INF("From subscriber -> Acc x=%d, y=%d, z=%d", acc.x, acc.y, acc.z);
        }
    }
}
```

```
K_THREAD_DEFINE(subscriber_task_id, CONFIG_MAIN_STACK_SIZE,
               subscriber_task, NULL, NULL, NULL, 3, 0, 0);
```

订阅者运行一个无限循环，在每次循环迭代中进行阻塞式 zbus_sub_wait 调用，仅当 zbus_sub_wait 返回错误代码时才退出循环。在循环体中，通过调用 zbus_chan_read 检索消息数据以获取数据，然后根据应用程序的要求处理数据并采取相应操作。在此示例中，提取的数据仅输出到日志记录器。

线程本身使用 K_THREAD_DEFINE 宏定义。

该示例包含几个迭代器函数：一个通道迭代器和一个数据迭代器。

以下是 print_channel_data_iterator() 函数的代码：

```
static bool print_channel_data_iterator(const struct zbus_channel *chan, void *user_data) {
    int *count = user_data;
    LOG_INF("%d - Channel %s:", *count, zbus_chan_name(chan));
    LOG_INF(" Message size: %d", zbus_chan_msg_size(chan));
    LOG_INF(" Observers:%s");
    ++(*count);
    struct zbus_channel_observation *observation;
    for (int16_t i = chan->data->observers_start_idx, limit = chan->data->observers_end_idx; i < limit; ++i) {
        STRUCT_SECTION_GET(zbus_channel_observation, i, &observation);
        __ASSERT(observation != NULL, "observation must be not NULL");
        LOG_INF(" - %s", observation->obs->name);
    }
}
struct zbus_observer_node *obs_nd, *tmp;
SYS_SLIST_FOR_EACH_CONTAINER_SAFE(&chan->data->observers, \
    obs_nd, tmp, node) {
    LOG_INF(" - %s", obs_nd->obs->name);
}
return true;
}
```

该函数打印有关通道的信息，从其名称和消息大小开始，接着是字符串 "Observers:"，然后是计数值（后递增），接着是观察该通道的观察者。for 循环执行数组遍历。SYS_SLIST_FOR_EACH_CONTAINER_SAFE 用于 ZBus 观察者。

接下来显示观察器数据迭代器函数：

```
static bool print_observer_data_iterator(const struct zbus_observer *obs, void *user_data) {
    int *count = user_data;
    LOG_INF("%d - %s ", *count,
        obs->type == ZBUS_OBSERVER_LISTENER_TYPE ? "Listener" :
        "Subscriber",
        zbus_obs_name(obs));
    ++(*count);
    return true;
}
```

此函数统计观察者的数量，并打印有关观察器类型（监听器或订阅者）和观察器名称的信息。

应用程序的 main() 函数代码如下：

```
int main(void) {
    int err, value;
    struct acc_msg acc1 = {.x = 1, .y = 1, .z = 1};
    const struct version_msg *v = zbus_chan_const_msg(&version_chan);

    LOG_INF("Sensor sample started raw reading, version %u.%u-%u!", v->major, v->minor, v->build);

    int count = 0;
    LOG_INF("Channel list:");
    zbus_iterate_over_channels_with_user_data(print_channel_data_iterator, &count);

    count = 0;
    LOG_INF("Observers list:");
    zbus_iterate_over_observers_with_user_data(print_observer_data_iterator, &count);
    zbus_chan_pub(&acc_data_chan, &acc1, K_SECONDS(1));
    k_msleep(1000);
    acc1.x = 2;
    acc1.y = 2;
    acc1.z = 2;
    zbus_chan_pub(&acc_data_chan, &acc1, K_SECONDS(1));
    value = 5;
    err = zbus_chan_pub(&simple_chan, &value, K_MSEC(200));
    if (err == 0) {
        LOG_INF("Pub a valid value to a channel with validator successfully.");
    }

    value = 15;
    err = zbus_chan_pub(&simple_chan, &value, K_MSEC(200));
    if (err == -ENOMSG) {
        LOG_INF("Pub an invalid value to a channel validator successfully.");
    }

    return 0;
}
```

应用程序初始化一个 struct acc_msg 变量 acc1。

它还初始化一个指向 version 通道中版本信息的常量指针：

```
const struct version_msg *v = zbus_chan_const_msg(&version_chan);
```

并将详细信息写入日志记录器：

```
LOG_INF("Sensor sample started raw reading, version %u.%u-%u!", v->major, v->minor, v->build);
```

通道和观察者的信息分别通过使用相应的迭代器 print_channel_data_iterator 和 print_observer_data_iterator 提供。

然后将两组（虚拟）加速度计读数发布到加速度计通道 acc_data_chan。

然后通过尝试发布一个有效整数值和一个无效整数值来检查 simple_chan 通道上验证器方法的正确性。

使用 LOG_INF 发送到串行终端的输出如下：

- I: SI: 传感器示例已启动原始读取，版本 0.1-2！
- I: 通道列表：
- I: 0 - 通道 acc_data_chan：
- I: 消息大小：12
- I: 观察者：
- I: - foo_lis
- I: - bar_sub
- I: 1 - 通道 simple_chan：
- I: 消息大小：4
- I: 观察者：
- I: 2 - 通道 version_chan：
- I: 消息大小：4

