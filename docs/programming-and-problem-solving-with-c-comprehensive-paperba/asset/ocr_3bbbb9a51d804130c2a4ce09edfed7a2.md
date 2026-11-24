In this code segment, the traveling pointer `currPtr` is initialized to `head`, the first node in the list. This code segment goes through the nodes, printing the component part of each. When `count == 3`, `currPtr` is equal to `NULL`, and each element has been examined.

Do not confuse this internal traversal with the external traversal that a client would undertake using `ResetList`, `HasNext`, and `GetNextItem`. The preceding code segment illustrates the style of traversal that would be performed by a member function that needs to run through part or all of the list. However, because our linked list won't be fixed in size, we'll use a While loop instead of a For loop.

# Deleting from a Linked List

To delete an existing node from a linked list, we must loop through the nodes until we find the node we want to delete. The postcondition says only that the item is not in the list; there is no precondition. Thus the item may be in the list or it may not be. However, we do know (by the precondition on `Insert`) that the list contains at most one copy of the item. Thus our search needs two ending conditions: The item is found or the end of the list is found.

Here is the loop for the algorithms:

```
Delete(in item)
Set currPtr to dataPtr
WHILE currPtr != NULL AND currPtr->component != item
   Set currPtr to currPtr->link
IF currPtr != NULL
   Delete currPtr
```

If item is in the list, at this point `currPtr->component` equals `item`. To delete the node, we must set the link portion of the node before it to its link field.

![](bbox=[0.222, 0.662, 0.628, 0.818])

But we don't have access to the `link` field of the node before `currPtr`! Therefore, we must keep track of two nodes in this loop: `currPtr` and the node before it. Let's call it `prevPtr`. We must initialize `prevPtr` to `NULL`. Here is the revised algorithm: