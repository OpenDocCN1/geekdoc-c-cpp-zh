![](bbox=[0.18, 0.06, 0.73, 0.43])

# FIGURE 18.5 Execution of RevPrint

# Copying a Dynamic Linked List

When working with linked lists, we sometimes need to create a duplicate copy (sometimes called a *clone*) of a linked list. For example, in Chapter 14, we wrote a copy-constructor for the `List` class. This copy-constructor creates a new class object that is a copy of another class object, including its dynamic linked list.

Suppose that we want to write a value-returning function that receives the external pointer to a linked list (`ListPtr`), makes a clone of the linked list, and returns the external pointer to the new list as the function value. A typical call to the function would be the following:

```
NodePtr listPtr;
NodePtr newListPtr;
.
.
.
newListPtr = PtrToCopy(listPtr);
```

Using iteration to copy a linked list is rather complicated. The following algorithm is essentially the same as the one used in the `List` copy-constructor.