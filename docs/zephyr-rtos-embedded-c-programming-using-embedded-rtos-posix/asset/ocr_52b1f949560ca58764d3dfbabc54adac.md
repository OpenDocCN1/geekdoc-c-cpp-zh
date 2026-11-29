# Thread Structures Pool for Handling Threads Involved in TCP/IP Server Connections

The pool of thread structures for the connection handling threads is defined in tcp.h as a global variable array of struct k_thread type elements; here is the definition:

```
static struct k_thread
tcp4_handler_thread[CONFIG_NET_SAMPLE_NUM_HANDLERS];
static APP_BMEM bool
tcp4_handler_in_use[CONFIG_NET_SAMPLE_NUM_HANDLERS];
```

and the elements in this array are initialized so that for all valid index values

```
tcp4_handler_in_use[i] = false;
```

The code in start_tcp that deals with access permissions when CONFIG_USERSPACE is enabled has the following lines:

```
#if defined(CONFIG_NET_IPV4)
#if defined(CONFIG_USERSPACE)
    k_mem_domain_add_thread(&app_domain, tcp4_thread_id);
    for (i = 0; i < CONFIG_NET_SAMPLE_NUM_HANDLERS; i++) {
        k_mem_domain_add_thread(&app_domain,
                                &tcp4_handler_thread[i]);
        k_thread_access_grant(tcp4_thread_id,
                              &tcp4_handler_thread[i]);
        k_thread_access_grant(tcp4_thread_id,
                              &tcp4_handler_stack[i]);
    }
#endif
```