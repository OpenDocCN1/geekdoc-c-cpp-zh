where mgmt_request is the request value the handler is being called, iface is a pointer to a struct net_if if the request is meant to be bound to a network interface (NULL otherwise), data is a valid pointer to the data to be used by the handler (NULL otherwise), and len is the length in bytes of the memory pointed to by data.

The user's callback handler function signature is defined as follows:

```
typedef void (*net_mgmt_event_handler_t)(struct net_mgmt_event_callback *cb, uint32_t mgmt_event, struct net_if *iface);
```

where cb is the struct net_mgmt_event_callback owning this handler, mgmt_event is the network event being notified, and iface is a pointer to a struct net_if to which the event belongs to, if that event is an iface event (NULL otherwise).

# Network Management Interface Functions

Zephyr's Network Management API functions include event callback initialization functions, functions to add and delete callback events, an event notification function, functions for waiting synchronously or asynchronously on an event mask, and a function used by the core of the network stack to initialize network event processing.

```
static inline void net_mgmt_init_event_callback( struct net_mgmt_event_callback *cb, net_mgmt_event_handler_t handler, uint32_t mgmt_event_mask)
```

is a helper function to initialize a struct net_mgmt_event_callback. The handler parameter takes are cb, a valid application callback structure pointer; handler, a valid handler function pointer; and mgmt_event_mask, a mask of relevant events for the handler.