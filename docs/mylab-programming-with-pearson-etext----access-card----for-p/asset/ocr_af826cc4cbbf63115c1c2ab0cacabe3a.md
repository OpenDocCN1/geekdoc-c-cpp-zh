# # SELF-TEST EXERCISES

+   10. Give the definition of the member function push of the class Stack described in Display 13.17.

+   11. Give the definition of the copy constructor for the class Stack described in Display 13.17.

# ## Queues

A stack is a last-in/first-out data structure. Another common data structure is a queue, which handles data in a first-in/first-out (FIFO) fashion. A queue behaves exactly the same as a line of people waiting for a bank teller or other service. The people are served in the order they enter the line (the queue). The operation of a queue is diagrammed in Display 13.20.

A queue can be implemented with a linked list in a manner that is similar to our implementation of the Stack class. However, a queue needs a pointer at both the head of the list and at the other end of the linked list, since action takes place in both locations. It is easier to remove a node from the head of a linked list than from the other end of the linked list. So, our implementation will remove a node from the head of the list (which we will now call the front of the list) and we will add nodes to the other end of the list, which we will now call the back of the list (or the back of the queue).

> > **Queue**
> > A queue is a first-in/first-out data structure; that is, the data items are removed from the queue in the same order that they were added to the queue.

# ### DISPLAY 13.20 A Queue

![](bbox=[0.131, 0.67, 0.762, 0.93])