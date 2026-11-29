Think of the queue like this.

![](bbox=[0.17, 0.13, 0.94, 0.29])

The queue itself is a list of elements – and I keep pointers to the first element and the last element in the list.

![](bbox=[0.17, 0.38, 0.94, 0.53])

When I have a new item that I want to add to the list (here that’s *Element 5*), I add it to the end of the queue. That is called enqueuing. This now becomes the last element.
When I want to take an item from the list I take the first item. The item at the start of the queue (here that’s *Element 0*). That is called dequeuing.

![](bbox=[0.15, 0.76, 0.94, 0.88])

This is a bit like a line of people waiting to go into a cinema.
Person 0 is the first to arrive so Person 0 is at the beginning of the line, that is at the beginning of the queue.