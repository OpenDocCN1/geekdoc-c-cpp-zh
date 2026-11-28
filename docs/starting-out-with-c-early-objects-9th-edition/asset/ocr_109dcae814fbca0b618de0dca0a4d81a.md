# # 18.4 Introduction to the Queue ADT

**CONCEPT:** A queue is a data structure that stores and retrieves items in a first-in-first-out manner.

# ## Definition

Like a stack, a _queue_ (pronounced “cue”) is a data structure that holds a sequence of elements. A queue, however, provides access to its elements in _first-in-first-out_ (_FIFO_) order. The elements in a queue are processed like customers standing in a grocery checkout line: The first customer in line is the first one served.

# ## Application of Queues

Queue data structures are commonly used in computer operating systems. They are especially important in multiuser/multitasking environments where several users or tasks may be requesting the same resource simultaneously. Printing, for example, is controlled by a queue because only one document may be printed at a time. A queue is used to hold print jobs submitted by users of the system, while the printer services those jobs one at a time.

Communications software also uses queues to hold information received over networks and dial-up connections. Sometimes information is transmitted to a system faster than it can be processed, so it is placed in a queue when it is received.

# ## Static and Dynamic Queues

Queues, like stacks, can be implemented as arrays or linked lists. Dynamic queues offer the same advantages over static queues that dynamic stacks offer over static stacks. In fact, the primary difference between queues and stacks is the way data elements are accessed in each structure.

# ## Queue Operations

A queue has a front and a rear like a checkout line in a grocery store. This is illustrated in Figure 18-8. When an element is added to a queue, it is added to the rear. When an element is removed from a queue, it is removed from the front. The two primary queue operations are enqueuing and dequeuing. To _enqueue_ means to insert an element at the rear of a queue, and to _dequeue_ means to remove an element from the front of a queue. There are several algorithms for implementing these operations. We will begin by looking at the simplest.

# ### Figure 18-8

![](bbox=[0.375, 0.79, 0.625, 0.83])

Suppose we have an empty static integer queue that is capable of holding a maximum of three values. With that queue we execute the following enqueue operations:

```
enqueue(3) ;
enqueue(6) ;
enqueue(9) ;
```