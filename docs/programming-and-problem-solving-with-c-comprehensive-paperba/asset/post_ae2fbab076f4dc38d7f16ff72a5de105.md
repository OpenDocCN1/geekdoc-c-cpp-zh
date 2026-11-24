
## Testing and Debugging Hints

- 1. When accessing a container, remember that the values returned by `end` and `rend` point outside of the structure.
- 2. An iterator must be dereferenced to obtain the value it points to.
- 3. When declaring an iterator, remember that it must be qualified by the type that it will point to—for example, `list<string>::iterator`.
- 4. Forward iterators are incremented to advance them and decremented to move them backward. Reverse iterators move backward when they are incremented.
- 5. Whenever the underlying structure of a container changes, its iterators become invalid. Accessing an invalid iterator after an insertion or deletion operation will cause errors.
- 6. Whenever you are deleting elements from a container, make sure that you check whether it is empty.
- 7. Keep in mind that not all algorithms work with all containers. Check the documentation carefully.
- 8. Remember to copy the top element of a stack or queue before you pop it.
- 9. Choose a container that has the functionality you need. Additional capability often comes at a cost in performance.
- 10. Many of the containers require that user-defined element types support some subset of the relational operators. Be sure that your classes provide this support.

## Summary

In this chapter, we explored the realm of data structures beyond arrays and singly linked lists. Along the way we encountered vectors, bidirectional lists, stacks, queues, priority queues, deques, trees, graphs, hash tables, sets, and maps. The programming universe is full of other data structures, to the point that the options can sometimes feel overwhelming. Always keep in mind that there are two sides to every data structure. The abstract side is the interface that we use to clearly and conveniently solve a problem. The implementation side is chosen for efficiency of operation. It is usually possible to wrap an implementation within an interface in such a manner that we obtain the best of both worlds. In the end, almost any choice of data structure will be a compromise in one way or another, so the best strategy is to choose the abstract structure that best fits the problem, and then to determine whether the same or another structure provides the most effective implementation.

The stack is a structure in which we insert and delete elements at one end. It is useful when we need to recall information in the order that is the reverse of how it was inserted. We thus say that a stack is a “last-in, first-out” (LIFO) structure. The queue is another linear structure, but in this case elements are added at one end (the back) and removed from the other end (the front). Therefore, a queue is a “first-in, first-out” (FIFO) structure. Queues are often used in simulations of real-world waiting lines. A priority queue inserts information according to a given ordering, keeping the data sorted and returning it in order.

Linear structures that have links running in both directions are said to be bidirectional. We can traverse a bidirectional list from back to front as easily as we can go from front to back. A second form of bidirectional structure is the double-ended queue, or deque. With it, we can insert or remove elements at either end.

A binary tree is a branching data structure that has a root node with left and right subtrees. Each of the subtrees has a pair of links to its own subtrees, and so on. Nodes that have two `NULL` links are called leaves. A node with non-`NULL` links is said to be a parent, and the nodes directly below it are called its children. By arranging the values in a binary tree so that every left child's value is less than its parent's value, and every right child's value is greater than its parent's value, we create a binary search tree. Finding a value in a binary search tree containing N values takes log2(N) steps. An in-order traversal of the tree will visit all of the elements in order; a binary tree may also be traversed in pre-order or post-order. Additional links enable us to build arbitrarily complex networks of nodes, called graphs.

Hashing is a technique that computes an index for storing and retrieving values in a structure in roughly constant time. The keys to effective hashing are developing a good hash function and having enough extra space in the structure to minimize collisions. A chained hash table uses an array of linked lists, where a collision results in a node being added to the list associated with the array element where the collision occurred.

Binary search trees and hash tables are often used to implement associative lookup, in which an arbitrarily complex key value may be used like an index to access associated data. The set is a structure that stores unique values associatively, enabling us to determine whether a given value is present in the set. A map extends the idea of a set by pairing another value with the key so that we can retrieve it once the key has been located.

The C++ Standard Template Library provides templated classes and functions that represent many common data structures. Once you understand the principles behind the STL, working with data structures becomes much easier. However, it is important to be aware of the underlying properties of the STL classes so that you can choose the ones that are most appropriate for a given problem.

## Quick Check Answers

- 17.1.1 In problem solving, we want a structure that naturally fits the problem. In implementation, efficiency is also a concern.
- 17.1.2 Its abstract form (interface) and its implementation.
- 17.2.1 push and pop
- 17.2.2 FIFO.
- 17.2.3 How they are accessed.
- 17.2.4 A simpler interface.
- 17.2.5 The cars could be ordered by priority where priority is set-up time. The car at the front of the priority queue would be the one that will be picked up the earliest.
- 17.3.1 A bidirectional iterator allows movement in both directions through a container.
- 17.3.2 The iterator operations for insert and delete, however, it provides more flexibility than a unidirectional list.
- 17.3.2 The deque data structure allows us to insert and delete elements from either end of a queue.
- 17.4.1 queue<float> nums;
- 17.4.2 end()
- 17.4.3 find
- 17.4.4 The stack remove() the element at the back; the queue pop removes the element from the front.
- 17.4.5 The stack and algorithm remove_if() generally remove elements that holds an arbitrary number of elements.
- 17.4.7 The iterator will be valid only as long as the container object does not change.
- 17.4.8 A C++ array,
- 17.4.9 The vector doesn’t need to have a fixed size.
- 17.4.10 The size indicates the number of elements contained in the vector and the capacity is the maximum number of elements the vector may hold.
- 17.5.1 Left subtree, right subtree, root.
- 17.5.2 The condition in which the hash function maps two values to the same index is called a collision.
- 17.5.3 A data structure whose nodes contain links to a left and right child.
- 17.5.4 A binary search tree has an additional property that when traversed in order, the elements are visited in ascending order.
- 17.5.5 The root node.
- 17.5.6 Hashing.
- 17.5.7 The hash function would return the value 0 if the grade is less than 59, 1 if the grade is between 60 and 69, 2 if the grade is between 70 and 79, 3 if the grade is between 80 and 89, and 4 if the grade is between 90 and 100.
- 17.6.1 A data structure that associates values within it not by their indexes, but by a key value.
- 17.6.2 Because only the key values where as a map associates a second value with each key.
- 17.6.3 The () operator.
- 17.6.4 Each key-value pair and allows us to look up values using their associated keys.
- 17.6.5 matches["answer"] = 42;

## Exam Preparation Exercises

- 1. Given the following operations on a stack:

  push(5), push(4), push(3), pop(), push(2), push(1), pop(), pop()

  a. How many elements are on the stack?
  b. What is the value at the top of the stack?

- 2. Given the following operations on a queue:

  push(5), push(4), push(3), pop(), push(2), push(1), pop(), pop()
