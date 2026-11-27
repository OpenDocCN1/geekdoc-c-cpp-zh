# CHAPTER 18 Stacks and Queues

# TOPICS

+   18.1 Introduction to the Stack ADT
+   18.2 Dynamic Stacks
+   18.3 The STL stack Container
+   18.4 Introduction to the Queue ADT
+   18.5 Dynamic Queues
+   18.6 The STL queue and priority Containers
+   18.7 Focus on Problem Solving and Program Design: Eliminating Recursion
+   18.8 Focus on Problem Solving and Connecting Postfix Expressions to Infix

# 18.1 Introduction to the Stack ADT

CONCEPT: A stack is a data structure that stores and retrieves items in a last-in-first-out manner.

# Definition

Like an array or a linked list, a stack is a data structure that holds a sequence of elements. Unlike arrays and lists, however, you can only access a stack's data in a last-in-first-out (LIFO) manner. This means that the last item inserted into the stack is the last element removed from the stack. The last element inserted into the stack is the first one removed from the stack (hence the last element inserted is the last one removed).

When visualizing the way a stack works, think of a stack of plates at the beginning of a cafeteria line. When a cafeteria worker puts a clean plate on top of the stack, that is one he or she puts on the stack is the last one taken off. This is illustrated in Figure 18-1.

Figure 18-1