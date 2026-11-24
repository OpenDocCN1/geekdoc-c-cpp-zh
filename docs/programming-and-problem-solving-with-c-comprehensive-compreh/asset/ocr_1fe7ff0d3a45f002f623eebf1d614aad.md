+   - 17.4.2 Which list operation returns an iterator that points just beyond the last element? (pp. 904–906)
+   - 17.4.3 Which STL algorithm would you use to search a deque for a value? (pp. 918–919)
+   - 17.4.4 The STL stack and queue containers both have pop operations. How do they differ? (pp. 906–909)
+   - 17.4.5 What are the two main sections of the STL library? (p. 895)
+   - 17.4.6 What is a C++ STL container? (p. 895)
+   - 17.4.7 What is an important aspect of iterators with respect to the content in their associated container? (p. 897)
+   - 17.4.8 What does the vector template implement? (p. 898)
+   - 17.4.9 What is the primary reason why you might use a vector over the built-in C++ array? (p. 898)
+   - 17.4.10 What is the difference between a vector’s size and capacity? (p. 903)

# 17.5 Nonlinear Structures

Early in the chapter, we noted that all of the structured types we had seen were linear in nature. That’s still true: Vectors, lists, stacks, queues, deques, and priority queues all arrange their elements one after another, either by indexing with an integral value or by following links. In this section, we open the door to some other arrangements. If you were surprised by how many different variations could be created within the limitations of a linear arrangement, it should be clear that when we remove this restriction, the number of possibilities grows tremendously. Here we can touch on only a few nonlinear arrangements.

We start with one of the simplest, in which elements have links that branch out in different directions. This branching behavior gives the structure its name: tree. In particular, we focus on the case where each node has just two branches and, therefore, is called a binary tree.

# Binary Trees

We can expand the concept of a linked list to structures containing nodes with more than one forward link field. One of these structures is known as a binary tree (FIGURE 17.11). Such a tree is referenced by an external pointer to a