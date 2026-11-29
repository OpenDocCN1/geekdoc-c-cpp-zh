Note the presence of the ARG_UNUSED macro to suppress compiler warnings.

The listener callback function simply extracts some message data and logs it, as the next code snippet shows:

```
static void listener_callback_example(const struct zbus_channel
*chan) {
    const struct acc_msg *acc = zbus_chan_const_msg(chan);
    LOG_INF("From listener -> Acc x=%d, y=%d, z=%d", acc->x,
acc->y, acc->z);
}
```

foo_lis and bar_sub are defined as shown here:

```
ZBUS_LISTENER_DEFINE (foo_lis, listener_callback_example);
ZBUS_SUBSCRIBER_DEFINE (bar_sub, 4);
```

A subscriber task and a thread running this task can be set up as shown
in this example code snippet:

```
static void subscriber_task(void) {
    const struct zbus_channel *chan;
    while (1zbus_sub_wait(&bar_sub, &chan, K_FOREVER)) {
        struct acc_msg acc;
        if (&acc_data_chan == chan) {
            zbus_chan_read(&acc_data_chan, &acc, K_MSEC(500));
            LOG_INF("From subscriber -> Acc x=%d, y=%d, z=%d",
acc.x, acc.y, acc.z);
        }
    }
}
```

```
K_THREAD_DEFINE (subscriber_task_id, CONFIG_MAIN_STACK_SIZE,
\               subscriber_task, NULL, NULL, NULL, 3, 0, 0);
```