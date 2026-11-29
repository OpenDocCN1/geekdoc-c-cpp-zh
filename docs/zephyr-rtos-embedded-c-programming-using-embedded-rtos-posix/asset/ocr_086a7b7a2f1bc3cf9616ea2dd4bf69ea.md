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
```

```
static bool print_observer_data_iterator(const struct zbus_observer *obs, void *user_data) {
    int *count = user_data;
    LOG_INF("%d - %s %s", *count, obs->queue ? "Subscriber" : "Listener", \ zbus_obs_name(obs));
}
```