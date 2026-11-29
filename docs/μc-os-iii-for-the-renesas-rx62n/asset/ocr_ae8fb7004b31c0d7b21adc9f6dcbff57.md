When either an ISR or a task signals or sends a message to one of the objects that the task is pending on, OSPendMulti() returns, indicating in the OS_PEND_DATA table which object was posted. This is done by only filling in “one” of the .RdyObjPtr entries, the one that corresponds to the object posted as shown in Figure 16-2.

Only one of the entries in the OS_PEND_DATA table will have a .RdyObjPtr with a non-NULL value while all the other entries have the .RdyObjPtr set to NULL. Going back to the case where a task waits on five semaphores and two message queues, if the first message queue is posted while the task is pending on all those objects, the OS_PEND_DATA table will be as shown in Figure 16-5.

| PrevPtr | NextPtr | .TCBPtr | .PendObjPtr | .RdyObjPtr | .RdyMsgPtr | .RdyMsgSize | .RdyTS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |
| 0 | 0 | TCBPtr | &MyQ1 | &MyQ1 | Msg Ptr | Msg Size | Timestamp |
| 0 | 0 | TCBPtr | PendObjPtr | 0 | 0 | 0 | 0 |

Figure 16-5 Message queue #1 posted before timeout expired

# 16-1 SUMMARY

μC/OS-III allows tasks to pend on multiple kernel objects.

OSPendMulti() can only pend on multiple semaphores and message queues, not event flags and mutual-exclusion semaphores.

If the objects are already posted when OSPendMulti() is called, μC/OS-III will specify which of the objects in the list of objects have already been posted.

If none of the objects are posted, OSPendMulti() will place the calling task in the pend list of all the desired objects. OSPendMulti() will return as soon as one of the objects is posted. In this case, OSPendMulti() will indicate which object was posted.

OSPendMulti() is a complex function that has potentially long critical sections.