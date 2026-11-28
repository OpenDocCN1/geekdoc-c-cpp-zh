# # CHAPTER 18 Stacks and Queues

| Topic | Topic |
|---|---|
| 18.1 Introduction to the Stack ADT | 18.6 The STL deque and queue Containers |
| 18.2 Dynamic Stacks | 18.7 Focus on Problem Solving and Program Design: Eliminating Recursion |
| 18.3 The STL stack Container | 18.8 Tying It All Together: Converting Postfix Expressions to Infix |
| 18.4 Introduction to the Queue ADT | |
| 18.5 Dynamic Queues | |

# ## 18.1 Introduction to the Stack ADT

**CONCEPT:** A stack is a data structure that stores and retrieves items in a last-in-first-out manner.

# ### Definition

Like an array or a linked list, a stack is a data structure that holds a sequence of elements. Unlike arrays and lists, however, stacks are *last-in-first-out (LIFO)* structures. This means that when a program retrieves elements from a stack, the last element inserted into the stack is the first one retrieved (and likewise, the first element inserted is the last one retrieved).

When visualizing the way a stack works, think of a stack of plates at the beginning of a cafeteria line. When a cafeteria worker replenishes the supply of plates, the first one he or she puts on the stack is the last one taken off. This is illustrated in Figure 18-1.