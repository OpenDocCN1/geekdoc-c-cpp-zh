# Linked-list representation of queues

The queue class also has a simple representation using list structure. To illustrate the basic approach, the elements of the queue are stored in a list beginning at the head of the queue and ending at the tail. To allow both enqueue and dequeue to run in constant time, the Queue object must keep a pointer to both ends of the queue. The private instance variables are therefore defined as shown in the revised version of queuepriv.h shown in Figure 14-9. The ASCII data diagram that appears in the comments is likely to convey more information to the implementer than the surrounding text. Such diagrams are difficult to produce, but they offer enormous value to the reader.

Given a modern word processor and a drawing program, it is possible to produce much more detailed diagrams than you can make using ASCII characters alone. If you are designing data structures for a large and complex system, it probably makes sense to create these diagrams and include them as part of the extended documentation of a package, ideally on a web page. Here, for example, is a somewhat more readable picture of a queue containing the customers A, B, and C:

![](bbox=[0.382, 0.423, 0.783, 0.502])

The code for the linked-list implementation of queues appears in Figure 14-10. On the whole, the code is reasonably straightforward, particularly if you use the linked-list implementation of stacks as a model. The diagram of the internal structure provides the essential insights you need to understand how to implement each of the queue operations. The enqueue operation, for example, adds a new cell after the one marked by the tail pointer and then updates the tail pointer so that it continues to indicate the end of the list. The dequeue operation consists of removing the cell addressed by the head pointer and returning the value in that cell.

The only place where the implementation gets tricky is in the representation of the empty queue. The most straightforward approach is to indicate an empty queue by storing NULL in the head pointer, as follows:

![](bbox=[0.403, 0.729, 0.503, 0.785])