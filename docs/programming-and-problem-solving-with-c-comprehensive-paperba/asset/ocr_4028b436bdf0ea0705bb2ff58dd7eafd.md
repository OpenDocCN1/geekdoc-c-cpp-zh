![](bbox=[0.2, 0.06, 0.68, 0.2])

structures in this chapter, keep in mind that we are looking at their conceptual arrangement. Except for a few cases, we do not describe how the STL implements them.

+   - 17.2.1 What are the two basic operations on a stack? (pp. 889–891)
+   - 17.2.2 Is a queue a LIFO structure or a FIFO structure? (p. 891)
+   - 17.2.3 What aspect of linear data structures dictates their differences? (p. 889)
+   - 17.2.4 What benefit arises when a data structure requires restricted access? (p. 889)
+   - 17.2.5 Describe how a priority queue could be used to implement software for a garage that performs an oil change on cars that are dropped off and given a specific pick-up time. (p. 891)

# 17.3 Bidirectional Linear Structures

Like the linked lists discussed in Chapter 14, queues are unidirectional structures. We traverse our lists from front to back. Elements in queues move from back to front. In a linked implementation, the components of the structures carry a link member that points to the next component. Even though elements in a stack may move down and up, they, too, can be implemented by links that point from the top down. It's more difficult to traverse the elements of these structures against the direction of their chain of links—analogous to petting a cat's fur in the wrong direction.

# Bidirectional Lists

When we want a structure that can be traversed in either direction, an array is a natural choice. But when insertions and deletions in the middle of the data structure are common and random access is not as important, the array is appropriate neither as an ADT nor as an implementation. Instead, we want a list structure that provides for bidirectional traversal. Such a structure is known as a bidirectional list.

> Bidirectional list. A list data structure in which traversals can be made in either direction.

In a linked implementation of the bidirectional list, we augment our list nodes with a second link that points in the opposite direction. We keep external references to the front and the back of the list, and we can step through the nodes by going either forward or backward, as shown in FIGURE 17.7.

With this structure, every insertion and every deletion require twice as many pointer operations, and the nodes have twice as much space allocated to pointer members, so there is an overall loss of efficiency. Thus, even though the bidirectional list is a more general structure with many attractive capabilities, it should be reserved for use only in those cases that need its extra features. Just as you wouldn't trim your houseplants with a chainsaw,