How do you think searching it would compare to searching a linked list with the same keys?

+   a. 25, 45, 15, 10, 60, 55, 12
+   b. 25, 15, 10, 45, 12, 60, 55
+   c. 25, 12, 10, 15, 55, 60, 45
+   d. 10, 12, 15, 25, 45, 55, 60

4. What would be displayed by an inorder traversal of each tree in Question 3?

# Programming

+   1. Write function tree_inorder that is called in Fig. 13.41.

# 13.9 Common Programming Errors

Remember that the indirect selection operator -> is correctly used to reference a component of a structure that is accessed through a pointer, so
var->component
is valid only if var is of a pointer-to-structure type.

There are a number of run-time errors that can occur when you are traversing linked data structures with pointers. The most common error is an attempt to follow a NULL pointer. This error can happen easily when traversing a list in a loop whose repetition condition does not explicitly check for the NULL. Any attempt to follow a pointer in an undefined variable will usually cause a run-time error as well.

Problems with heap management can also cause run-time errors. If your program gets stuck in an infinite loop while you are creating a dynamic data structure, it is possible for your program to consume all memory cells on the storage heap. This situation will lead to a heap overflow or stack overflow run-time error message.

Make sure your program does not attempt to reference a list node after the node is returned to the heap. Also, be careful to return a storage block to the heap before losing all pointers to it.

Because displaying the value of a pointer variable is not very informative, it can be difficult to debug programs that manipulate pointers. To trace the execution of such a program, you must display an information component that uniquely identifies a list element instead of displaying the pointer value itself.

When you are writing driver programs to test and debug list operators, it is often helpful to create a sample linked structure using the technique shown in Section 13.3. Use a sequence of calls to malloc and temporary pointer variables to allocate the individual nodes. Next, use assignment statements to define the data and pointer components of the structures.