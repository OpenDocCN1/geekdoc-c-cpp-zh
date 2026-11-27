# Figure 18-13

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| rear | 4 | | | | | | | | | |
| front | | | | | | | | | | |

So what is the code for wrapping the rear index when it reaches the opposite end of the array? One straightforward approach is to use an if statement such as

```
if (rear == QUEUESIZE - 1)
    rear = 0;
else
    rear++;
```

Another approach is with modular arithmetic:

```
rear = (rear + 1) % QUEUESIZE;
```

This statement causes the % operator to adjust the value in rear to the proper position. Although this approach appears more elegant, the choice of which code to use is yours.

# Detecting Full and Empty Queues with Circular Arrays

In our implementation of a queue using a circular array, we have adopted the convention that an empty queue is one in which both the front and rear indices will both be set to -1. Indices front and rear will both be set to -1 to indicate an empty queue. To test whether the queue is full, we must determine whether an element must set both front and rear to -1 after removing an element from a queue with only one item by testing whether front is equal to rear. To avoid confusing the condition for an empty queue, the enqueuing must first check that the queue is not already full before adding another element. We can check to see if the queue is full by testing the expression