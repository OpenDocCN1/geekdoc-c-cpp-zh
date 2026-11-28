Another approach is with modular arithmetic:

```
rear = (rear + 1) % queueSize;
```

This statement uses the % operator to adjust the value in rear to the proper position. Although this approach appears more elegant, the choice of which code to use is yours.

# Detecting Full and Empty Queues with Circular Arrays

In our implementation of a queue using a circular array, we have adopted the convention that the front and rear indices both reference items that are still in the queue, and that the front and rear indices will both be set to –1 to indicate an empty queue. To preserve this convention, the operation for dequeueing an element must set both front and rear to –1 after removing an element from a queue with only one item. The dequeuing operation can test for a queue with only one item by testing whether front is equal to rear. To avoid overflowing the queue, the operation for enqueuing must first check that the queue is not already full before adding another element. We can check to see if the queue is full by testing the expression

```
(rear + 1) % queueSize == front
```

to see if it is true.

There is another way for detecting full and empty queues: A counter variable can be used to keep a count of the number of items currently stored in the queue. With this convention, the counter is incremented with each enqueue operation and decremented with each dequeue operation. The queue is empty when the counter is zero and is full when the counter equals the size allocated for the queue.

Because it might be helpful to keep a count of items in the queue anyway, we will use the second method in our implementation. Accordingly, we introduce the variables

```
unique_ptr<int []> queueArray;
int queueSize;
int front;
int rear;
int numItems;
```

with numItems being the counter variable and queueArray the unique smart pointer to a dynamically allocated array of size queueSize. We adopt the following two conventions:

+   • rear points to the place in the queue holding the item that was last added to the queue.

+   • front points to the place in the queue that used to hold the item that was last removed from the queue.

Because of the convention on where the rear index is pointing to, the enqueue operation must first (circularly) move rear one place to the right before adding a new item num:

```
rear = (rear + 1) % queueSize;
queueArray[rear] = num;
numItems ++;
```

Similarly, because whatever is at front has already been removed, the dequeue operation must first move front before retrieving a queue item.