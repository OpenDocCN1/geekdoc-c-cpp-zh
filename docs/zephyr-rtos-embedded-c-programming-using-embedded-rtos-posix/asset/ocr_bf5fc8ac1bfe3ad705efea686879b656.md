Having located a “free slot,” the next step is to actually use it for handling the data associated with that TCP connection. Here is the relevant piece of code, inside the function process_tcp() for carrying out the handling for an IPv4 connection.

```
slot = get_free_slot(data);
if (slot < 0) {
    LOG_ERR("Cannot accept more connections");
    close(client);
    return 0;
}
data->tcp.accepted[slot].sock = client;
LOG_INF("TCP (%s): Accepted connection", data->proto);
#if defined(CONFIG_NET_IPV4)
if (client_addr.sin_family == AF_INET) {
    tcp4_handler_in_use[slot] = true;
    k_thread_create(
    &tcp4_handler_thread[slot],
    tcp4_handler_stack[slot],
    K_THREAD_STACK_SIZEOF(tcp4_handler_
    stack[slot]),
    (k_thread_entry_t)handler_data,
    INT_TO_POINTER(slot), data,
    &tcp4_handler_in_use[slot],
    THREAD_PRIORITY,
    IS_ENABLED(CONFIG_USERSPACE) ? K_USER |
    K_INHERIT_PERMS : 0,
    K_NO_WAIT);
if (IS_ENABLED(CONFIG_THREAD_NAME)) {
    char name[MAX_NAME_LEN];
    snprintf(name, sizeof(name),
    "tcp4[%d]", slot);
```