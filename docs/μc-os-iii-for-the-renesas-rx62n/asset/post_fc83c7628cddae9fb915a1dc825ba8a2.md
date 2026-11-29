
![](img/ef2060a572efd7e3a5e73acf821080ba_303_0.png)

### Figure 15-5 Bilateral Rendezvous with task message queues

## 15-5 FLOW CONTROL

Task-to-task communication often involves data transfer from one task to another. One task produces data while the other *consumes* it. However, data processing takes time and consumers might not consume data as fast as it is produced. In other words, it is possible for the producer to overflow the message queue if a higher-priority task preempts the consumer. One way to solve this problem is to add flow control in the process as shown in Figure 15-6.

![](img/ef2060a572efd7e3a5e73acf821080ba_303_1.png)

### Figure 15-6 Producer and consumer tasks with flow control

Here, a counting semaphore is used, initialized with the number of allowable messages that can be sent by the consumer. If the consumer cannot queue more than 10 messages, the counting semaphore contains a count of 10.

As shown in the pseudo code of Listing 15-1, the producer must wait on the semaphore before it is allowed to send a message. The consumer waits for messages and, when processed, signals the semaphore.

```
Producer Task:
Pend on Semaphore;
Send message to message queue;

Consumer Task:
Wait for message from message queue;
Signal the semaphore;
```

### Listing 15-1 Producer and consumer flow control

Combining the task message queue and task semaphores (see Chapter 14, “Synchronization” on page 259), it is easy to implement flow control as shown in Figure 15-7. In this case, however, OSTaskSemSet() must be called immediately after creating the task to set the value of the task semaphore to the same value as the maximum number of allowable messages in the task message queue.

![](img/ef2060a572efd7e3a5e73acf821080ba_305_0.png)

### Figure 15-7 Flow control with task semaphore and task message queue

## 15-6 KEEPING THE DATA IN SCOPE

The messages sent typically point to data structures, variables, arrays, tables, etc. However, it is important to realize that the data must remain static until the receiver of the data completes its processing of the data. Once sent, the sender must not touch the sent data. This seems obvious, however it is easy to forget.

One possibility is to use the fixed-size memory partition manager provided with µC/OS-III (see Chapter 17, “Memory Management” on page 331) to dynamically allocate and free memory blocks used to pass the data. Figure 15-8 shows an example. For sake of illustration, assume that a device is sending data bytes to the UART in packets using a protocol. In this case, the first byte of a packet is unique and the end-of-packet byte is also unique.

![](img/ef2060a572efd7e3a5e73acf821080ba_306_0.png)

### Figure 15-8 Using memory partitions for message contents

- F15-8(1) Here, a UART generates an interrupt when characters are received.
- F15-8(2) The pseudo-code in Listing 15-2 shows what the UART ISR code might look like. There are a lot of details omitted for sake of simplicity. The ISR reads the byte received from the UART and sees if it corresponds to a start of packet. If it is, a buffer is obtained from the memory partition.
- F15-8(3) The received byte is then placed in the buffer.
- F15-8(4) If the data received is an end-of-packet byte, simply post the address of the buffer to the message queue so that the task can process the received packet.
- F15-8(5) If the message sent makes the UART task the highest priority task, µC/OS-III will switch to that task at the end of the ISR instead of returning to the interrupted task. The task retrieves the packet from the message queue. Note that the OSQPend() call also returns the number of bytes in the packet and a time stamp indicating when the message was sent.
- F15-8(6) When the task is finished processing the packet, the buffer is returned to the memory partition it came from by calling OSMemPut().

```
void UART_ISR (void)
{
    OS_ERR err;

    RxData = Read byte from UART;       /* See if we need a new buffer */
    if (RxData == Start of Packet) {  /* Yes */
        RxDataPtr = OSMemGet((UART_MEM_POOL,
                                 &err));
        RxDataCtr = 0;
    } else {
        RxDataCtr++;                    /* Update number of bytes received */
    }

    if (RxData == End of Packet byte) { /* See if we got a full packet */
        OSQPost((OS_Q        *)UART_Q,  /* Yes, post to task for processing */
                (void       *)RxDataPtr,
                (OS_MSG_SIZE )RxDataCtr,
                (OS_OPT      )OS_OPT_POST_FIFO,
                (OS_ERR     *)&err));
        RxDataPtr = NULL;               /* Don't point to sent buffer */
        RxDataCtr = 0;
    } else {                            /* Save the byte received */
        *RxDataPtr++ = RxData;
    }
}
```

### Listing 15-2 UART ISR Pseudo-code

## 15-7 USING MESSAGE QUEUES

Table 15-1 shows a summary of message-queue services available from µC/OS-III. Refer to Appendix A, “µC/OS-III API Reference” on page 383 for a full description on their use.

| Function Name | Operation |
|---|---|
| OSQCreate() | Create a message queue. |
| OSQDel() | Delete a message queue. |
| OSQFlush() | Empty the message queue. |
| OSQPend() | Wait for a message. |
| OSQPendAbort() | Abort waiting for a message. |
| OSQPost() | Send a message through a message queue. |

Table 15-2 is a summary of task message queue services available from µC/OS-III. Refer to Appendix A, “µC/OS-III API Reference” on page 383, for a full description of their use.

| Function Name | Operation |
|---|---|
| OSTaskQPend() | Wait for a message. |
| OSTaskQPendAbort() | Abort the wait for a message. |
| OSTaskQPost() | Send a message to a task. |
| OSTaskQFlush() | Empty the message queue. |

Figure 15-9 shows an example of using a message queue when determining the speed of a rotating wheel.

![](img/ef2060a572efd7e3a5e73acf821080ba_309_0.png)

- F15-9(1) The goal is to measure the RPM of a rotating wheel.
- F15-9(2) A sensor is used to detect the passage of a hole in the wheel. In fact, to receive additional resolution, the wheel could contain multiple holes that are equally spaced.
- F15-9(3) A 32-bit input capture register is used to capture the value of a free-running counter when the hole is detected.
- F15-9(4) An interrupt is generated when the hole is detected. The ISR reads the current count of the input capture register and subtracts the value of the previous capture to receive the time it took for one rotation (assuming only a single hole).

```
Delta Counts    = Current Counts – Previous Counts;
Previous Counts = Current Counts;
```

- F15-9(5) The delta counts are sent to a message queue. Since a message is actually a pointer, if the pointer is 32-bits wide on the processor in use, simply cast the 32-bit delta counts to a pointer and send this through the message queue. A safer and more portable approach is to dynamically allocate storage to hold the delta counts using a memory block from µC/OS-III's memory management services (see Chapter 17, “Memory Management” on page 331) and send the address of the allocated memory block.

- F15-9(6) When the message is sent, the RPM measurement task wakes up and computes the RPM as follows:

```
RPM = 60 * Reference Frequency / Delta Counts;
```

The user may specify a timeout on the pend call and the task will wake up if a message is not sent within the timeout period. This allows the user to easily detect that the wheel is not rotating and therefore, the RPM is 0.

- F15-9(7) Along with computing RPM, the task can also compute average RPM, maximum RPM, and whether the speed is above or below thresholds, etc.

A few interesting things are worth noting about the above example. First, the ISR is very short; read the input capture and post the delta counts to the task to accomplish the time-consuming math. Second, with the timeout on the pend, it is easy to detect that the wheel is stopped. Finally, the task can perform additional calculations and can further detect such errors as the wheel spinning too fast or too slow. In fact, the task can notify other tasks about these errors, if needed.

Listing 15-3 shows how to implement the RPM measurement example using µC/OS-III’s message queue services. Some of the code is pseudo-code, while the calls to µC/OS-III services are actual calls with their appropriate arguments.
