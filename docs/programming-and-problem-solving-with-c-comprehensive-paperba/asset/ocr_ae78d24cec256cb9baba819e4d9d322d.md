![](bbox=[0.23, 0.05, 0.95, 0.14])

similarly there are many places where a bidirectional linked list is overkill. Having said that, be aware that the STL provides only a bidirectional implementation of the list ADT. Instead of a unidirectional list, it provides similar functionality with the set type, which has a much different implementation that we describe later in the chapter.

# Deques

**Deque** A data structure in which insertions and deletions are made at either end.

A deque (pronounced like “deck”) is the bidirectional equivalent to the queue. With it, we can insert and delete elements at either end, as shown in FIGURE 17.8. In fact, the name is a word invented by computer scientists as a contraction of double-ended queue. If you want to simulate a waiting line in which people get frustrated and also leave from the back, a deque would be a good choice. It could also represent a train of railroad cars in a switchyard, where cars can be added and removed from either end of the train.

There is no consensus on the naming of deque operations. C++ uses push_front and push_back for insertion, pop_front and pop_back for deletions, and front and back for accessing the head and tail values. As we see when we look at the STL implementation, the C++ deque is really one huge class that combines a combination of the interfaces for the abstract bidirectional list, the deque, and the array.

Now it’s time to take a look at the STL. We will focus on how it implements the interfaces for these linear ADTs—that is, how we implement the conceptual view of them. Data and control abstraction allow us to write whatever client code is needed to make use of these structures, without concerning ourselves about their internal implementations. We will return to our survey of abstract data structures later in the chapter, when we shift our focus to nonlinear organizations of data.

+   **QUICK CHECK**
+   
+   17.3.1 What is the efficiency trade-off in using a bidirectional list? (pp. 893–894)
+   
+   17.3.2 What is the difference between a queue and a deque data structure? (p. 894)

![](bbox=[0.28, 0.78, 0.9, 0.9])