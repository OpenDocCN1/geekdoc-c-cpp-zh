(rear + 1) % queuesize == front
to see if it is true.

There is another way for detecting full and empty queues: A counter variable can be used to keep track of the number of items currently stored in the queue. With this convention, the counter is incremented with each enqueue operation and decremented with each dequeue operation. The queue is empty when the counter equals zero, and is full when the counter equals the size allocated for the queue.

Because it might be helpful to keep a count of items in the queue anyway, we will use the second method in our implementation. Accordingly, we introduce the variables

```
int *queueary;
int queuesize;
int rear;
int front;
int numitems;
```

with numitems being the counter variable, and queueary being the pointer to a dynamically allocated array of size queuesize. We adopt the following two conventions: The place in the queue that points to the place in the queue holding the item that was last added to the queue.
queue points to the place in the queue that used to hold the item that was last removed from the queue.

Because of the convention on where the rear index is pointing to, the enqueue operation must first (circularly) move rear one place to the right before adding a new item num.

```
rear = (rear + 1) % queuesize;
queueary[rear] = num;
numitems++;
```

Similarly, because whatever is at front has already been removed, the dequeue operation must first move front before retrieving a queue item.