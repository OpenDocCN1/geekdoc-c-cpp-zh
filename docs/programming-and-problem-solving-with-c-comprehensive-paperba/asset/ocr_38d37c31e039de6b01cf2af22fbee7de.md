As a walk-through example to check our algorithm, let's delete the node whose component is 20. The structure is shown below, with the nodes labeled as they are when the While statement is reached.

![](bbox=[0.22, 0.15, 0.75, 0.33])

```
while (currPtr != NULL
&& currPtr->component != item)    currPtr is not NULL and
10 is not equal to 20, so the loop body is entered.
prevPtr = currPtr;                The trailing pointer points to the first node.
currPtr = currPtr->link;          The current pointer points to the second node.
while (currPtr != NULL
&& currPtr->component != item)    currPtr is not NULL but 20 equals
20, so the loop is exited.
if (currPtr != NULL)              currPtr is not NULL so the item is found.
if (currPtr == dataPtr)           currPtr is not equal to dataPtr so the item is not
in the first node.
prevPtr->link = currPtr->link;    The node with the item is unlinked.
if (currPtr == lastPtr)           The item is not in the last node.
delete currPtr;                   The node is deallocated.
length--;                         The length of the list is decremented.
```

If the value to be deleted is in the first node, the node is unlinked by setting dataPtr to the link field of the first node. If the value to be deleted is in the last node, lastPtr is reset to the current last node (prevPtr).

# Resetting the List

This function initializes currentPos for a traversal. The constructor sets it originally; this function must reset it to point to the head of the list: dataPtr.

```
void List::ResetList()
{
    currentPos = dataPtr;
}
```