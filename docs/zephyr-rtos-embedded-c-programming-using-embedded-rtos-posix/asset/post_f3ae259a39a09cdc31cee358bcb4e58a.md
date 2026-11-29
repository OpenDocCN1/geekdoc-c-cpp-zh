
![](img/d57cdf0231fa18401eb26c3ffefbcaf5_545_0.png)

Figure 11-3. Example ZBus usage scenario

In this scenario, when the timer is triggered, it pushes an action to a workqueue that publishes to the Start trigger channel. This is the standard way of getting an interrupt handler to send something to the ZBus. The sensor thread, which is subscribed to the Start trigger channel, will start retrieving the sensor data when notified. The event dispatcher will execute the blink callback because it listens to the Start trigger channel. Once the sensor data is ready, the sensor thread publishes it to the Sensor data channel.

The core thread, which is a Sensor data channel subscriber, retrieves and processes the sensor data that was sent over the ZBus and stores it in its internal sample buffer. This process is repeated till the sample buffer becomes full. At this point, the core thread aggregates the stored sample information, packages it up, and publishes it to the Payload channel. The LoRa thread, as a subscriber to the Payload channel, receives this message and transmits it. Once it has finished transmitting, the LoRa thread publishes a suitable event as this callback is a listener on the Transmission done channel.

The power of the ZBus comes from the flexible way in which it can be used. For example, instead of using a timer interrupt to trigger the sequence of events described, the code could be modified to use a button press interrupt. Changing the transmission medium from LoRa to Bluetooth Low Energy (BLE) would only require replacing the LoRa thread with an analogous BLE thread.

## The ZBus and Code Reusability

Suppose a given module has a set of well-defined behaviors and only uses ZBus channels as opposed to hardware channels. Such a module can readily be reused in other applications. If the new application implements the interfaces (set of channels) that the module needs to work with, then this new application can be made to work together with that module.

## Limitations of the ZBus

The ZBus is better suited to some problems than to others, and it is important to be aware of the limitations of the ZBus. For example, ZBus benchmarking will reveal that the ZBus is not well suited for sending a high-speed stream (megabits per second or higher) of bytes from one thread to another. That particular requirement might be better met by using a Pipe kernel object. Limitations to take into account include those concerning message delivery guarantees and those concerning message delivery sequence guarantees.

## ZBus Message Delivery Guarantees and Message Delivery Rates

Although ZBus will always deliver messages to listeners, this will not necessarily be the case for subscribers. This is because a subscriber will be sent a notification, and the reading of the message will depend on the way the subscriber has been implemented.

Heuristics to use to increase the delivery rate include the following:

- Making the listeners fast and, where necessary, offloading more time-consuming processing by submitting that work to a workqueue
- Assigning producer threads a high priority to avoid losses
- Ensuring there are sufficient CPU resources available for observers to consume the data produced in a timely manner
- Considering the use of message queues or pipes for fast transfer of streams of bytes

## ZBus Message Delivery Sequence Guarantees

Listeners, being synchronous observers, will follow the channel definition sequence as their notification and message consumption sequence. Subscribers, on the other hand, which behave asynchronously, although they will receive notifications in the channel definition sequence, will consume the data when they run next. As a result, the priority assigned to the subscribers will serve to define the reaction sequence.

In ZBus applications, all listeners (whether static or dynamic) will receive a given message before any of the subscribers receive the notification for that message. The rule for the sequence of delivery is that the order, from first to last, will be (SRLSRS)

- Static listeners, then
- Runtime listeners, then
- Static subscribers, and finally
- Runtime subscribers

## ZBus Programming in Practice

This involves defining ZBus channels, ZBus messages, necessary callback functions, subscribers, and listeners. As with most “things Zephyr,” the practical details involve getting to grips with the various ZBus Framework macros, data structures, and the ZBus API. These are overviewed in this section.

The message is defined by some application-dependent data structure. For example, a data structure for accelerometer sensor reading might be something like the following:

```
struct acc_msg {
    int x;
    int y;
    int z;
};
```

The ZBus framework makes extensive use of macros, which help to hide many lower-level code details. The ZBUS_CHAN_DEFINE macro is used to define a channel.

```
ZBUS_CHAN_DEFINE(_name, _type, _validator, _user_data, _observers, _init_val)
```

The parameters have the following meanings:

- _name_ - The channel's name.
- _type_ - The Message type. It must be a struct or union.
- _validator_ - The validator function.
- _user_data_ - A pointer to the user data.
- _observers_ - The observers list. The sequence indicates the priority of the observer. The first, the highest priority.
- _init_val_ - The message initialization.

and the following code snippet illustrates how to use it:

```
```c
ZBUS_CHAN_DEFINE(acc_chan,
        struct acc_msg,
        NULL,
        NULL,
        ZBUS_OBSERVERS(my_listener, my_subscriber), /* observers */
        ZBUS_MSG_INIT(.x = 0, .y = 0, .z = 0)      /* Initial value {0} */
);
```
```

In fact, every ZBus channel has a zbus_channel structure associated with it, which contains the information required to control the channel access and usage.

```
```c
struct zbus_channel {
    const char *const name;
    void *const message;
    const size_t message_size;
    void *const user_data;
    bool (*const validator)(const void *msg, size_t msg_size);
    struct zbus_channel_data *const data;
};
```
```

- name - The Channel name
- message_size - The size of the channel's message
- user_data - Data that can be used to extend the ZBus features, however, the channel must first be claimed before using this field
- message - A reference to the message that points to the actual shared memory region where the message is
- validator - A function pointer to the message validator function that will carry out validation before actually publishing the message
- An invalid message will not be published.
- If this field is empty, then every message will be considered valid.
- mutex - A pointer to the access control mutex, which is used to avoid race conditions when accessing the channel
- observers - The channel observer list, which can be empty or contain listeners and subscribers mixed in any sequence

The following code snippet shows how a callback can be implemented:

```
void listener_callback_example (const struct zbus_channel *chan)
{
    const struct acc_msg *acc;
    if (&acc_chan == chan) {
        acc = zbus_chan_const_msg(chan);
        LOG_DBG("From listener -> Acc x=%d, y=%d, z=%d", acc->x, acc->y, acc->z);
    }
}
```

After acc = zbus_chan_const_msg(chan);, acc points directly to the message.

In the preceding example, the fields in the message data structure are accessed here, acc->x, acc->y, acc->z, and then used as arguments to LOG_DBG.

Zephyr provides the following utility macros for defining listeners and subscribers.

ZBUS_LISTENER_DEFINE for defining listeners and ZBUS_SUBSCRIBER_DEFINE for defining subscribers.

ZBUS_SUBSCRIBER_DEFINE(_name, _queue_size) defines and initializes a subscriber.

It defines a subscriber type of observer and the message queue where the subscriber will asynchronously receive the notification, by initializing the struct zbus_observer instance that defines the subscriber.

_name is the subscriber name.

_queue_size is the size of the notification queue.

ZBUS_LISTENER_DEFINE(_name, _cb) defines and initializes a listener, providing the callback function to use when the listener is notified, by initializing the struct zbus_observer instance that defines the observer.

_name is the listener's name.

_cb is the callback function.

The struct zbus_observer structure source code is full of Doxygen documentation, which can be conditionally included by defining DOXYGEN. This documentation code, associated with conditional includes #if defined(__DOXYGEN__), is edited out in most of the code snippets that follow.

```
struct zbus_observer {
#if defined(CONFIG_ZBUS_OBSERVER_NAME)
const char *const name;
#endif
enum zbus_observer_type type;
bool enabled;
union {
    struct k_msgq *const queue;
    void (*const callback)(const struct zbus_channel *chan);
}
```
