# # CHAPTER 17 Linked Lists

# ## TOPICS

+   - 17.1 Introduction to the Linked List ADT
+   - 17.2 Linked List Operations
+   - 17.3 A Linked List Template
+   - 17.4 Recursive Linked List Operations
+   - 17.5 Variations of the Linked List
+   - 17.6 The STL List Container
+   - 17.7 Reliable Software Systems, Inc., Case Study
+   - 17.8 Tying It All Together: More on Graphics and Animation

# ### 17.1 Introduction to the Linked List ADT

CONCEPT: Dynamically allocated data structures may be linked together in memory to form a chain.

A linked list is a series of connected nodes, where each node is a data structure. The nodes of a linked list are usually dynamically allocated, used, and then deleted, allowing the linked list to grow or shrink in size as its data requirements change.

A linked list can grow or shrink in size as needed by adding to a linked list, the program simply allocates another node and inserts it into the linked list. To delete an item from a linked list, the program deletes the node containing that information.

# #### Advantages of Linked Lists over Arrays and Vectors

Although linked lists are more complex to code and manage than arrays, they have some distinct advantages. First, a linked list can easily grow or shrink in size. In fact, the