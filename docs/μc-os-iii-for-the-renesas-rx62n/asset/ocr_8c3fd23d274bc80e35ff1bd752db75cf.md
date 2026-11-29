F17-4(5) The error handler task (on the right) normally pends on the message queue. This task will not execute until a message is sent to it.

F17-4(6) When a message is received, the error handler task reads the contents of the message and performs necessary action(s). As indicated, once sent, the sender will not do anything else with the message.

F17-4(7) Once the error handler task is finished processing the message, it simply returns the memory block to the memory partition. The sender and receiver therefore need to know about the memory partition or, the sender can pass the address of the memory partition as part of the message and the error handler task will know where to return the memory block.

Sometimes it is useful to have a task wait for a memory block in case a partition runs out of blocks. µC/OS-III does not support pending on partitions, but it is possible to support this requirement by adding a counting semaphore (see Chapter 13, “Resource Management” on page 217) to guard the memory partition. This is illustrated in Figure 17-5.

![](bbox=[0.156, 0.536, 0.796, 0.876])

Figure 17-5 Using a Memory Partition - blocking