```
obs_nd, tmp, node) {
    LOG_INF(" - %s", obs_nd->obs->name);
}
return true;
}
```

This function prints out information about a channel starting with its name and the message size, by the string "Observers:", followed by the count value, which is post incremented, and then the observers observing on that channel. The for loop performs an array traversal. The SYS_SLIST_FOR_EACH_CONTAINER_SAFE is used for ZBus observers.

The observer data iterator function is shown next:

```
static bool print_observer_data_iterator(const struct zbus_
observer *obs, void *user_data) {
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
    const struct version_msg *v = zbus_chan_const_msg
    (&version_chan);
}
```