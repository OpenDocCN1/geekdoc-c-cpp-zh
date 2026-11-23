# Queue Using linked list

```
struct queueNode_t{
  int value;
  queueNode_t *next;
};
typedef queueNode_t* queuePtr;
#define ERROR_VALUE -99999
```

A node of a queue using linked list looks same as linked list.

# Enqueue

Enqueue into a queue using linked list. Nodes are added to the end of the linked list. Below diagram indicates how a new node is added to the list. The tail is modified every time when a new value is added to the queue. However, the head is also updated in the case when there is no element in the queue and when that first element is added to the queue both head and tail will be pointing to it.

![](bbox=[0.235, 0.505, 0.765, 0.735])