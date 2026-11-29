```
/* on reaching here the info, size, and tx_
target_thread
fields will have been updated */

/* can then check whether the message data was
fully received */
if (send_msg.size < buffer_bytes_used) {
    printf("possible loss of data");
    printf("the receiver retrieved %d bytes", send_
msg.info);
}
}
}
```

# Receiving a Mailbox Message

The sequence of steps to be taken in order for a thread to receive a mailbox message is straightforward:

+   - First, the thread creates a message descriptor for the message it wishes to receive.
+   - It then uses the mailbox receive APIs to retrieve the message.
+   - The mailbox tries to satisfy the request by searching its send queue, and then in the case where a suitable message is present in the mailbox, it will take the message from the first compatible thread found.