# 15-7 USING MESSAGE QUEUES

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