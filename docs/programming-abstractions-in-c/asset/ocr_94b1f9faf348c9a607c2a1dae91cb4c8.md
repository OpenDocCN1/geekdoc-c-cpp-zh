Although it is tempting to think that the `enqueue` and `dequeue` methods will look almost exactly like their `push` and `pop` counterparts in the `Stack` class, you will run into several problems if you simply try to copy the existing code. As is often the case in programming, it makes more sense to begin by drawing diagrams to make sure you understand exactly how the queue should operate before you turn to the implementation.

To get a sense of how this representation of a queue works, imagine that the queue represents a waiting line, similar to one in the simulation from Chapter 5. From time to time, a new customer arrives and is added to the queue. Customers waiting in line are periodically served at the head end of the queue, after which they leave the waiting line entirely. How does the queue data structure respond to each of these operations?

Assuming that the queue is empty at the beginning, its internal structure looks like this:

![](bbox=[0.203, 0.388, 0.642, 0.469])

Suppose now that five customers arrive, indicated by the letters A through E. Those customers are enqueued in order, which gives rise to the following configuration:

![](bbox=[0.203, 0.522, 0.642, 0.603])

The value 0 in the `head` field indicates that the first customer in the queue is stored in position 0 of the array; the value 5 in `tail` indicates that the next customer will be placed in position 5. So far, so good. At this point, suppose that you alternately serve a customer at the beginning of the queue and then add a new customer to the end. For example, customer A is dequeued and customer F arrives, which leads to the following situation:

![](bbox=[0.203, 0.725, 0.642, 0.806])