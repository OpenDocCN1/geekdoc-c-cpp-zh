```
```c
/* Define queues for exchanging data between App A and App B */
K_MSGQ_DEFINE(shared_queue_incoming);
K_MSGQ_DEFINE(shared_queue_outgoing);
/* Define a thread for the root of application A.
Application B, will re-use the main thread. */
struct k_thread app_a_thread;
K_THREAD_STACK_DEFINE(app_a_stack, APP_A_STACKSIZE);
void main(void) {
    LOG_INF("APP A partition: %p %zu", (void *)app_a_
    partition.start, (size_t)app_a_partition.size);
    LOG_INF("Started partition: %p %zu", (void *)shared_
    partition.start, (size_t)shared_partition.size);
#ifdef Z_LIBC_PARTITION_EXISTS
    LOG_INF("libc partition: %p %zu", (void *)z_libc_
    partition.start,
    (size_t)z_libc_partition.size);
#endif
    sys_heap_init(&shared_pool, shared_pool_mem, HEAP_BYTES);
    /* Spawn supervisor entry for application A */
    k_thread_create(&app_a_thread, app_a_stack, APP_A_
    STACKSIZE, app_a_entry, NULL, NULL, -1,
    K_INHERIT_PERMS, K_NO_WAIT);
    /* Re-use main for app B supervisor mode setup */
    app_b_entry(NULL, NULL, NULL);
}
```
```