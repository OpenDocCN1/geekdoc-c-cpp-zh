# Insert(100)

We do not repeat the first part of the search, but pick up the walk-through where prevPtr is pointing to the node whose component is 50, and currPtr is pointing to the node whose component is 90.

```
while (currPtr != NULL &&
currPtr->component < item)
prevPtr = currPtr;
currPtr = currPtr->link;
```

Because 90 is less than 100, this expression is true and the loop body is repeated. The pointer variables are advanced.

![](bbox=[0.082, 0.252, 0.532, 0.452])

```
while (currPtr != NULL &&
currPtr->component < item)
newNodePtr->link = currPtr;
```

Because currPtr equals NULL, the expression is false and the loop body is not repeated. NULL is copied into the link member of *newNodePtr.

```
if (prevPtr == NULL)
prevPtr->link = newNodePtr;
if (currPtr == NULL)
lastPtr = newNodePtr;
```

Because the node is not inserted as the first component, the else-clause is executed. The node is inserted at the end, so lastPtr is updated.

![](bbox=[0.082, 0.652, 0.552, 0.798])

# Deleting from a Linked List

To delete an existing node from a linked list, we have to loop through the nodes until we find the node we want to delete. In fact, the function written for the unordered list would work just fine here. However, we can determine that the item is not present when we pass a value that is greater than the one we are deleting. Thus the While expression needs an additional test (which we show as shaded).