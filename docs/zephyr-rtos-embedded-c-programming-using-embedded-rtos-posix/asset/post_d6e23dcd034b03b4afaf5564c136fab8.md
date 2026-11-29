
#if defined(CONFIG_ZBUS_MSG_SUBSCRIBER)
struct k_fifo *const message_fifo;
#endif /* CONFIG_ZBUS_MSG_SUBSCRIBER */
/* };
};
```

In this structure:

- name is the observer name.
- enabled is the enabled flag that indicates whether the observer is receiving notifications or not.
- queue is the observer message queue, which, in effect, turns the observer into a subscriber.
- callback is the function pointer to the observer callback function.
- message_fifo is the fifo for a message subscriber.

The actual details of the structure are dependent on the outcome of the preprocessing stage and will depend on whether CONFIG_ZBUS_OBSERVER_NAME and CONFIG_ZBUS_MSG_SUBSCRIBER have been #defined.

The following code snippets from the Zephyr documentation show how these helper macros can be used:

```
ZBUS_LISTENER_DEFINE(my_listener, listener_callback_example);
ZBUS_SUBSCRIBER_DEFINE(my_subscriber, 4);
void subscriber_task(void) {
    const struct zbus_channel *chan;
    while (!zbus_sub_wait(&my_subscriber, &chan, K_FOREVER)) {
        struct acc_msg acc = {0};
        if (&acc_chan == chan) {
            // Indirect message access
            zbus_chan_read(&acc_chan, &acc, K_NO_WAIT);
            LOG_DBG("From subscriber -> Acc x=%d, y=%d, z=%d",
                 acc.x, acc.y, acc.z);
        }
    }
}
```

The subscriber task is associated with a thread that must be defined appropriately, for example:

```
K_THREAD_DEFINE(subscriber_task_id, 512, subscriber_task, \
NULL, NULL, 3, 0, 0);
```

The subscriber task uses the ZBus API function

```
int zbus_sub_wait(const struct zbus_observer *sub,
const struct zbus_channel **chan, k_timeout_t timeout)
```

to wait for a channel notification. The arguments are the subscriber reference (sub), the channel notification reference (chan), and a timeout, which can be either K_NO_WAIT or K_FOREVER or an explicit timeout value.

The possible return values are as follows:

- 0 – Notification received.
- -ENOMSG – Returned without waiting.
- -EAGAIN – Waiting period timed out.
- -EINVAL – The observer is not a subscriber.
- -EFAULT – A parameter is incorrect, or the function context is invalid (e.g., inside an ISR). The function only returns this value when CONFIG_ZBUS_ASSERT_MOCK is enabled.

## Hard Channels and Message Validation

A hard channel is a channel that only allows valid messages to be published. This requirement is enforced by providing a Validator function. The following code snippet in the Zephyr documentation demonstrates the implementation of a channel that will only publish move messages whose values are equal to 0.

The following code defines and initializes a hard channel and its dependencies. Only valid messages can be published to a hard channel. This is possible because a Validator function is passed to the channel's definition. In this example, only messages with move equal to 0, 1, or -1 are valid.

```
struct control_msg {
    int move;
};

bool control_validator(const void* msg, size_t msg_size) {
    const struct control_msg* cm = msg;
    bool is_valid = (cm->move == -1) || (cm->move == 0) || (cm->move == 1);
    return is_valid;
}

static int message_count = 0;
ZBUS_CHAN_DEFINE(control_chan,
    struct control_msg,
    control_validator,
    &message_count,
    ZBUS_OBSERVERS_EMPTY,
    ZBUS_MSG_INIT(.move = 0) /* Initial value {.move=0} */
);
```

## Overview of ZBus Features and Their Uses

The key ZBus API functions (operations) include functions for

- Publishing to a channel
- Reading from a channel
- Forcing channel notification
- Declaring channels and observers
- Iterating over channels and observers
- Claiming and finishing a channel
- Runtime observer registration

### Publishing and Reading to and from a Channel

Publishing to a channel uses the function zbus_chan_pub:

```c
int zbus_chan_pub (const struct zbus_channel *chan, const void
*msg, k_timeout_t timeout)
```

and reading from a channel uses the function zbus_chan_read:

```c
int zbus_chan_read (const struct zbus_channel *chan, void *msg,
k_timeout_t timeout)
```

For both functions, chan is the channel reference, and timeout is a timeout that can be either K_NO_WAIT or K_FOREVER or an explicit timeout value.

The possible return values are 0 on success or an error value, which can be one of the following:

- -ENOMEM – Returned without waiting.
- -EAGAIN – Waiting period timed out.
- -EINVAL – The observer is not a subscriber.
- -EFAULT – A parameter is incorrect, or the function context is invalid (e.g., inside an ISR). The function only returns this value when CONFIG_ZBUS_ASSERT_MOCK is enabled.

In the case of zbus_chan_pub, the parameter msg is a reference to where the publish function copies the channel's message data from, whereas in the case of zbus_chan_read, the parameter msg is a reference to where the message read is copied to.

## Claiming and Finishing a Channel

The user_data pointer in the zbus_channel structure can be used to associate metadata (extra information) with a ZBus channel. Working with this metadata in a multithreading context requires the ability to access this data safely. To this end, the API functions zbus_chan_claim() and zbus_chan_finish() have been provided. Once a channel has been claimed, the actions associated with that channel will not be available. For the actions to become available again, the finish operation needs to be performed on that channel.

The Zephyr document provides an example snippet showing how channel claiming and finishing might be used in a scenario involving counting how many times the channels exchange messages. In this scenario, the user_data is a 32-bit integer. A code snippet such as the following would, typically, be part of the listener code:

```
if (!zbus_chan_claim(&acc_chan, K_MSEC(200))) {
    int *message_counting = (int *) zbus_chan_user_data(acc_chan);
    *message_counting += 1;
    zbus_chan_finish(&acc_chan);
}
```

Because claiming and finishing are operations that can block, they should not be used in ISRs.

## Ensuring a Message Will Not Be Changed During a Notification

Listeners can access the receiving channel message directly as they have a mutex lock for it. To access the message without changing it, the zbus_chan_const_msg function should be used instead of zbus_chan_read. The reason for doing so is that the channel passed as an argument to the listener function is a constant pointer to the channel, the intention being that the message itself will be kept unchanged during the notification process.

The following code snippet shows this:

```
void listener_callback_example(const struct zbus_channel
*chan) {
    const struct acc_msg *acc;
    if (&acc_chan == chan) {
        acc = zbus_chan_const_msg(chan); // Use this
        LOG_DBG("From listener -> Acc x=%d, y=%d,
        z=%d", acc->x, acc->y, acc->z);
    }
}
```

## Iterating over Channels and Observers

Because the use of the ZBus envisages multiple channels and multiple observers, the need for a convenient mechanism to iterate over such collections of channels and of observers is obvious. Zephyr’s solution to this is Iterable Sections and its associated API.

An iterable area is a block of memory containing a number of equally sized data structures that can be iterated over using the STRUCT_SECTION_FOREACH macro.

When setting an iterable section, background linker processing is necessary. As part of the compilation process, the linker has to be instructed to place the iterable structure in a contiguous memory segment using one of the linker macros such as ITERABLE_SECTION_RAM or ITERABLE_SECTION_ROM. Custom linker snippets can be declared using one of the zephyr_linker_sources() CMake functions, providing the appropriate section identifier, namely, DATA_SECTIONS for RAM structures and SECTIONS for ROM-based structures.

The ZBus subsystem provides an implementation of Iterable Sections for channels and observers and supporting API functions such as zbus_iterate_over_channels(), zbus_iterate_over_channels_with_user_data(), zbus_iterate_over_observers(), and zbus_iterate_over_observers_with_user_data(). This makes it possible to call a procedure over all the declared channels, with a procedure parameter of type pointer to a zbus_channel. The execution sequence proceeds in the alphabetical name order of the channels.

ZBus implements a similar feature for zbus_observer.

The following code snippet shows a typical implementation pattern for iterating over channels and observers. It involves implementing suitable “iterator” functions that can be used to collect and extract information during the iteration process and then applying these functions.
