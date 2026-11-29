void k_msgq_purge(struct k_msgq *msgq) performs a purge on the message queue by discarding all the unreceived messages in the message queue. At the same time any threads that were blocking and waiting to send a message to the message queue are unblocked. The put calls associated with these unblocked threads will return an ENOMSG error code.

Other API methods include the following: uint32_t k_msgq_num_free_get(struct k_msgq *msgq) for inquiring about the available free space in the message queue.

void k_msgq_get_attrs(struct k_msgq *msgq, struct k_msgq_attrs *attrs) to inquire about the message queue's attributes.

uint32_t k_msgq_num_used_get(struct k_msgq *msgq) to inquire about the number of messages in the message queue, and a method for freeing up the memory associated with the message queue ring buffer.

int k_msgq_cleanup(struct k_msgq *msgq), which releases the allocated buffer for a queue and the memory allocated for the ring buffer.

# Message Queue Example

This example involves a scenario where pressing one button triggers the writing of a message to a message queue and pressing a different button triggers the retrieval of a message from that message queue.

The messages contain information used by the recipient of the message.

A message data item contains two fields: one identifying the LED to flash and the other specifying the number of times that LED is to be flashed. The flash period in this example is set to a constant value, 200 msecs in this case. The message items are selected at random from a collection of possible messages that are generated during startup. The thread that retrieves a message item will not only flash the target LED for the specified number of times but will also set a busy flag while it is executing a flashing sequence.