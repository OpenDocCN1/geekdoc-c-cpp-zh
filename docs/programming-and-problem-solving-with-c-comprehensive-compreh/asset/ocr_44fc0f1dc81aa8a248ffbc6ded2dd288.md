+   18.4.1 In writing a recursive algorithm that outputs the values in an array, what would you use as the base case? What would be the general case? (pp. 969–970)
+   18.4.2 What is tail recursion? (p. 971)
+   18.4.3 What does tail recursion often indicate about a problem? (p. 971)

# 18.5 Recursion Using Pointer Variables

The recursive algorithm for printing a one-dimensional array could have been implemented much more easily using iteration. Now we look at two algorithms that cannot be handled more easily with iteration: printing a linked list in reverse order and creating a duplicate copy of a linked list. We call the external pointer to the list listPtr.

# Printing a Dynamic Linked List in Reverse Order

![](bbox=[0.125, 0.555, 0.575, 0.665])

Printing a linked list in order from first to last is easy. We set a running pointer (ptr) equal to listPtr and cycle through the list until ptr becomes NULL.

```
Print List (In: listPtr)

Set ptr to listPtr
WHILE ptr is not NULL
   Print ptr->link
Set ptr to ptr->link
```