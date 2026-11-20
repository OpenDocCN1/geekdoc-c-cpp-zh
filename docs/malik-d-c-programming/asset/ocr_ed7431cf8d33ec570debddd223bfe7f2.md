Case 3: The node with the given info is somewhere in the list. If the node to be deleted is the last node, then we must adjust the pointer last.

Case 4: The list does not contain a node with the given info.

If list is empty, we can simply print a message indicating that the list is empty. If list is not empty, we search the list for the node with the given info and, if such a node is found, we delete this node. After deleting the node, count is decremented by 1. In pseudocode, the algorithm is:

```
if list is empty
    Output (cannot delete from an empty list);
else
    {
    if the first node is the node with the given info
        adjust the head pointer, that is, first, and deallocate
        the memory;
    else
        {
        search the list for the node with the given info
        if such a node is found, delete it and adjust the
        values of last (if necessary) and count.
        }
    }
```

Case 1: The list is empty.

If the list is empty, output an error message as shown in the pseudocode.

Case 2: The list is not empty. The node to be deleted is the first node.

This case has two scenarios: list has only one node, and list has more than one node. Consider the list with one node, as shown in Figure 16-22.

![](bbox=[0.203, 0.646, 0.896, 0.772])

FIGURE 16-22 list with one node

Suppose that we want to delete 37. After deletion, the list becomes empty. Therefore, after deletion, both first and last are set to nullptr, and count is set to 0.

Now consider the list of more than one node, as shown in Figure 16-23.