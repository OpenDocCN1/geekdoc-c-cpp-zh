Here is a sample run:

![](bbox=[0.21, 0.09, 0.97, 0.31])

# The queue Template

The design philosophy behind queue is the same as for stack: Keep it simple. The most significant difference is that push inserts elements at one end of the data structure and pop removes them from the other end. In addition to the observer, front, for the element that is about to be popped, queue provides back to allow us to look at the element most recently pushed. Here is a summary of its operations:

| Name | Parameters | Returns | Description |
| :--- | :--- | :--- | :--- |
| empty | | bool | Returns true if there are no elements in the queue. |
| front | | reference | Returns a reference to the value of the front element. |
| back | | reference | Returns a reference to the value of the back element. |
| push | value | | Inserts the value as the back element. |
| pop | | | Removes the front element. |
| size | | int | Returns the number of elements in the queue. |

As with stack, there are two forms of constructor for queue. The default creates an empty queue, and the other form lets us initialize the queue with a copy of the contents of a vector, list, or deque.

Here is a sample program, very similar to the one we showed for stack, illustrating the basic differences between the two types.

![](bbox=[0.21, 0.78, 0.97, 0.92])