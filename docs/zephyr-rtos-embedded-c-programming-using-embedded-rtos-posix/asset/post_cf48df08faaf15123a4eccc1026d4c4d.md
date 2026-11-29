
## Zephyr ZBus Hello World

This example can be found at samples/subsys/zbus/hello_world.

It involves setting up several threads and setting up communications between them by means of Zbus channels. The importance of this example is that it covers most of the ZBus API functionality and can be readily adapted and modified for real-world applications.

The prj.conf file shows the configuration required for a typical ZBus application. These are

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

The CMakeLists.txt file is fairly simple:

```
# SPDX-License-Identifier: Apache-2.0
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(hello_world)
FILE(GLOB app_sources src/*.c)
target_sources(app PRIVATE ${app_sources})
```

The application involves two kinds of messages whose structures are shown in the following code snippet, which also shows the header files that need to be included and the declaration of the logging module.

## CHAPTER 11 UNDERSTANDING AND USING THE ZEPHYR ZBUS IN APPLICATION DEVELOPMENT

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

One of the message types provides version and build information; the other message provides accelerometer sensor reading information.

The three channels involved in this example are version_chan for use with version information, acc_data_chan for use with accelerometer sensor reading information, and simple_chan, which is a hard channel because it has a validator. The data type for simple_chan is int.

These are defined as shown in the next code snippet:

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

In this example, version_chan and simple_chan have no observers, and acc_data_chan has two observers named foo_lis, a listener, and bar_sub, a subscriber.

The validator for simple_chan is very simple as its purpose is to demonstrate how to set up and use a validator. Here is the code for it:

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

Note the presence of the ARG_UNUSED macro to suppress compiler warnings.

The listener callback function simply extracts some message data and logs it, as the next code snippet shows:

```
static void listener_callback_example(const struct zbus_channel *chan) {
    const struct acc_msg *acc = zbus_chan_const_msg(chan);
    LOG_INF("From listener -> Acc x=%d, y=%d, z=%d", acc->x, acc->y, acc->z);
}
```

foo_lis and bar_sub are defined as shown here:

```
ZBUS_LISTENER_DEFINE(foo_lis, listener_callback_example);
ZBUS_SUBSCRIBER_DEFINE(bar_sub, 4);
```

A subscriber task and a thread running this task can be set up as shown in this example code snippet:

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

The subscriber runs an infinite loop involving making a blocking zbus_sub_wait call on each iteration of the loop and only exiting the loop when zbus_sub_wait returns with an error code. In the body of the loop, the message data is retrieved by calling zbus_chan_read to obtain the data and then processing the data and acting on it as required by the application. In this example, the extracted data is simply output to a logger.

The thread itself is defined using the K_THREAD_DEFINE macro.

The example includes a couple of iterator functions: a channel iterator and a data iterator.

This is the code for the print_channel_data_iterator() function:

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

This function prints out information about a channel starting with its name and the message size, by the string "Observers:", followed by the count value, which is post incremented, and then the observers observing on that channel. The for loop performs an array traversal. The SYS_SLIST_FOR_EACH_CONTAINER_SAFE is used for ZBus observers.

The observer data iterator function is shown next:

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

This counts the number of observers and also prints out information about the type of observer (listener or subscriber) and the observer name.

The application's main() function code is as follows:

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

The application initializes a struct acc_msg variable acc1.

It also initializes a constant pointer to the version information in the version channel:

```
const struct version_msg *v = zbus_chan_const_msg(&version_chan);
```

and writes the details out to the logger:

```
LOG_INF("Sensor sample started raw reading, version %u.%u-%u!", v->major, v->minor, v->build);
```

Information about the channels and observers is provided by using the corresponding iterators print_channel_data_iterator and print_observer_data_iterator, respectively.

Two sets of (dummy) accelerometer readings are then published to the accelerometer channel acc_data_chan.

The correctness of the validator method on the simple_chan channel is then checked by attempting to publish a valid integer value and then an invalid integer value.

The output sent using LOG_INF to a serial terminal is as follows:

- I: SI: Sensor sample started raw reading, version 0.1-2!
- I: Channel list:
- I: 0 - Channel acc_data_chan:
- I: Message size: 12
- I: Observers:
- I: - foo_lis
- I: - bar_sub
- I: 1 - Channel simple_chan:
- I: Message size: 4
- I: Observers:
- I: 2 - Channel version_chan:
- I: Message size: 4
