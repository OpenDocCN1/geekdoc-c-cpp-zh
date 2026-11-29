```
send_msg.tx_block.data = NULL;
send_msg.tx_target_thread = mbox_
receiver_tid;
k_mbox_put(shd_mbox_ptr, &send_msg, K_FOREVER);
if (send_msg.size < buffer_bytes_used) {
    printk("possible loss of data");
    printk("the receiver retrieved %d
bytes", send_msg.info);
}
pos = (pos + 1)%num_parts;
busy_sending = 0;
}
}
```

In this code, the messages are destined for a specific target thread,
namely, the receiver thread whose thread id is mbox_receiver_tid, and
the data to be sent is copied into a designated buffer, mailbox_send_buffer.
The sending is synchronous as the timeout period is K_FOREVER.

The code for the receiver thread will be something like the following:

```
void receiverTF(struct k_mbox * shd_mbox_ptr,
    struct k_sem * recvSem, void * param) {
    struct k_mbox_msg recv_msg;
    while (1) {
    /* Set up the receive message fields */
    recv_msg.size = 256;
    recv_msg.rx_source_thread = mbox_sender_tid;
    /* Synchronous retrieval of a mail message */
    k_mbox_get(shd_mbox_ptr, &recv_msg,
    mailbox_receive_buffer, K_FOREVER);
    busy_reading = 1;
    /* At this point the info, size, and rx_source_thread
```