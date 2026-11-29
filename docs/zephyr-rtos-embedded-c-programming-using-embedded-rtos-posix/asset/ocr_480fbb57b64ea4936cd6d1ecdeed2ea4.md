void net_mgmt_add_event_callback(struct net_mgmt_event_callback *cb) is the function to add a user callback, and void net_mgmt_del_event_callback(struct net_mgmt_event_callback *cb) is the function to delete a user callback.

Events are notified using the function

```
void net_mgmt_event_notify_with_info(uint32_t mgmt_event,
struct net_if *iface,
const void *info,
size_t length)
```

In connection with the notify function, info and length are disabled if CONFIG_NET_MGMT_EVENT_INFO is not defined.

The function for waiting synchronously on an event is

```
int net_mgmt_event_wait(uint32_t mgmt_event_mask, uint32_t
*raised_event, struct net_if **iface, const void **info, size_t
*info_length, k_timeout_t timeout)
```

where mgmt_event_mask is a mask of events to wait on, raised_event is a pointer on a uint32_t, which is where the raised event is stored (it can be NULL if that information is not of interest), iface is a pointer to a placeholder for the interface from which the event originated, info is a valid pointer in the use case where the user wishes to get the information associated with the event (NULL otherwise), info_length is the size of the info memory area (only valid if the info is not NULL), and timeout is a timeout delay (a timeout of K_FOREVER means waiting indefinitely). The return values are 0 on success, a negative error code otherwise. -ETIMEDOUT is returned if a timeout occurred.

```
int net_mgmt_event_wait_on_iface(struct net_if *iface,
uint32_t mgmt_event_mask, uint32_t *raised_event,
const void **info, size_t *info_length, k_timeout_t timeout)
```