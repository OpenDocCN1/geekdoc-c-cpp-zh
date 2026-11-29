```
/* On reaching this section of code the
info, size, and rx_source_thread fields will
have been updated */

/* Check that all the message data was received */
if (recv_msg.info != recv_msg.size) {
    printf("Some data lost ");
    printf("sender tried to send %d bytes",
    recv_msg.info);
}

/* process the received data */
...
}
}
```

The next code snippet illustrates a scenario where the retrieval of the message data takes place at some later point in time.

The receiving thread indicates its intention of retrieving the message data at some later point in time by specifying a message buffer location of NULL and a size indicating the maximum amount of data it is willing to retrieve later.

In this case, the mailbox will not copy any message data sent as part of the receive operation but will update the message descriptor of the receiving thread to indicate how many data bytes are available for retrieval.

The response scenario involving the receiving thread can be one of the following:

+   • If the message descriptor size is zero, then either the sender's message contained no data or the receiving thread did not want to receive any data. In this case, the receiving thread does not need to take any further action, as the mailbox will have already completed data retrieval and deleted the message.