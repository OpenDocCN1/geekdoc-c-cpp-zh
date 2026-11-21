# # OSQPostFront()

```
INT8U OSQPostFront(OS_EVENT *pevent, void *msg);
```

| Chapter | File | Called from | Code enabled by |
|---|---|---|---|
| 11 | OS_Q.C | Task or ISR | OS_Q_EN && OS_Q_POST_FRONT_EN |

OSQPostFront() sends a message to a task through a queue. OSQPostFront() behaves very much like OSQPost(). except that the message is inserted at the front of the queue. This means that OSQPostFront() makes the message queue behave like a last-in first-out (LIFO) queue instead of a first-in first-out (FIFO) queue. The message is a pointer-sized variable, and its use is application specific. If the message queue is full, an error code is returned to the caller. OSQPostFront() immediately returns to its caller, and the message is not placed in the queue. If any tasks are waiting for a message at the queue, the highest priority task receives the message. If the task waiting for the message has a higher priority than the task sending the message, the higher priority task is resumed, and the task sending the message is suspended; that is, a context switch occurs.

# ## Arguments

+   * **pevent** is a pointer to the queue into which the message is deposited. This pointer is returned to your application when the queue is created [see `OSQCreate()`].
+   * **msg** is the actual message sent to the task. `msg` is a pointer-sized variable and is application specific. You must never post a NULL pointer.

# ## Returned Value

OSQPostFront() returns one of these error codes:

+   * **OS_NO_ERR** if the message is deposited in the queue.
+   * **OS_Q_FULL** if the queue is already full.
+   * **OS_ERR_EVENT_TYPE** if `pevent` is not pointing to a message queue.
+   * **OS_ERR_PEVENT_NULL** if `pevent` is a NULL pointer.
+   * **OS_ERR_POST_NULL_PTR** if you are posting a NULL pointer. By convention. a NULL pointer is not supposed to point to anything valid.

# ## Notes/Warnings

+   1. Queues must be created before they are used.
+   2. You must never post a NULL pointer.