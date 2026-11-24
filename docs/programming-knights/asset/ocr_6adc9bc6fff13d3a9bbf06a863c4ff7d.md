# 17.3 Linked List: Functions

# Printing all the terms in a linked list

Instead of looking at how a list can be built, let’s first focus on writing some functions that operate on linked lists. The most basic type of function that can be written for any data structure is one that simply goes through the whole structure and prints out each value stored in the structure. We will example how to do this task for linked lists in two separate ways:

+   1) Printing the values from within the function the linked list is defined
+   2) Printing the values from a separate function that is called

In the following code segment, we use a helping pointer, help_ptr, to “go through the list, so that we don’t lose the front of the list.”

```
struct node *help_ptr;
help_ptr = my_list;

while (help_ptr != NULL) {
    printf("%d ", help_ptr->value);
    help_ptr = help_ptr->next;
}
```

At the very beginning of our code, both help_ptr and my_list are pointing at the same place:

![](bbox=[0.22, 0.56, 0.75, 0.65])

But, after printing out 3 we move help_ptr to the following node with the statement:

```
help_ptr = help_ptr->next;
```

This is the standard statement used to move a pointer to the next item in a linked list. Now, our picture looks like this:

![](bbox=[0.22, 0.79, 0.75, 0.88])