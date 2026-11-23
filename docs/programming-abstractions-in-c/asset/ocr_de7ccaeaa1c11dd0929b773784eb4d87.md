Important points in this chapter include:

+   • The strategy used to represent a class can have a significant effect on the computational complexity of its operations.

+   • Although an array provides a workable representation for an editor buffer, you can improve its performance by using other representation strategies. Using a pair of stacks, for example, reduces the cost of insertion and deletion at the cost of making it harder to move the cursor a long distance.

+   • You can indicate the order of elements in a sequence by storing a pointer with each value linking it to the one that follows it. In programming, structures designed in this way are called linked lists. The pointers that connect one value to the next are called links, and the individual records used to store the values and link fields together are called cells.

+   • The conventional way to mark the end of a linked list is to store the pointer constant NULL in the link field of the last cell.

+   • If you are inserting and deleting values from a linked list, it is often convenient to allocate an extra dummy cell at the beginning of the list. The advantage of this technique is that the existence of the dummy cell reduces the number of special cases you need to consider in your code.

+   • Insertions and deletions at specified points in a linked list are constant-time operations.

+   • You can iterate through the cells of a linked list by using the following idiom:

```
for (Cell *cp = list; cp != NULL; cp = cp->link) {
 ... code using cp ...
 }
```

+   • Doubly linked lists make it possible to traverse a list efficiently in both directions.

+   • Linked lists tend to be efficient in execution time but inefficient in their use of memory. In some cases, you may be able to design a hybrid strategy that allows you to combine the execution efficiency of linked lists with the space advantages of arrays.

# Review questions

+   1. True or false: The computational complexity of a program depends only on its algorithmic structure, not on the structures used to represent the data.

+   2. What does wsyivyg stand for?