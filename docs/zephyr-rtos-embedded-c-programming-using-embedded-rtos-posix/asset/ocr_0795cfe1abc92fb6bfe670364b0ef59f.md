```
ARG_UNUSED(p3);
LOG_DBG("processor thread entered");

/* The sleep call is used, here, to simulate the
processor_thread taking some initialization time. During
this time data coming in from the driver will be buffered
in the incoming queue */
k_sleep(K_MSEC(400));

/* This while loop consumes data blobs from shared_
queue_incoming, does some processing, and then puts the
processed data into shared_queue_outgoing. */
while (process_count < NUM_LOOPS) {
    payload = k_queue_get(&shared_queue_incoming,
                          K_FOREVER);
    /* the following pretends that some complicated/
    time-consuming
    data processing is being done on untrusted data
    which is processed in the sandboxed App B */
    LOG_DBG("processing payload %#xd", process_count);
    k_busy_wait(1000000);
    process_count++;
    LOG_INF("processing payload %#d complete",
            process_count);
    /* The processed data is put into the outgoing queue
    for handling App A's writeback thread. */
    k_queue_alloc_append(&shared_queue_outgoing,
                         payload);
}
LOG_DBG("processor thread exiting");
}
```