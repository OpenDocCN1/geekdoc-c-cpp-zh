# ZBus Programming in Practice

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

+   - _name_ - The channel's name.
+   - _type_ - The Message type. It must be a struct or union.
+   - _validator_ - The validator function.
+   - _user_data_ - A pointer to the user data.
+   - _observers_ - The observers list. The sequence indicates the priority of the observer. The first, the highest priority.
+   - _init_val_ - The message initialization.