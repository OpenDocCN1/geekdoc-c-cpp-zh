node before the current one so that we can insert our new node. We use a pointer prevPtr to point to this previous node as we did in the delete operation.

What are the special cases? When the list is empty, than the value to be inserted is less than the first, and when the value to be inserted is greater than the last. Let's check for the empty list before we enter the loop. When the loop exits, there are two cases: If the current pointer is NULL, the node is inserted at the end; otherwise, the node is inserted between the trailing pointer and the current pointer. This method leads to the following algorithm:

# Insert (in: item)

```
Set newNodePtr to new NodeType
Set newNodePtr->component to item

IF dataPtr is NULL    // Empty list
    Set newNodePtr->link to NULL
    Set dataPtr to newNodePtr
    Set lastPtr to newNodePtr
ELSE
    Set currPtr to dataPtr
    Set prevPtr to NULL
    WHILE currPtr != NULL AND currPtr->component < item
        Set prevPtr to currPtr
        Set currPtr to currPtr->link
    Set newNodePtr to currPtr

    IF prevPtr == NULL    // Insert as first node
        dataPtr = newNodePtr
    ELSE
        Set prevPtr to newNodePtr
    IF currPtr == NULL    // Insert as last node
        Set lastPtr to newNodePtr
```

The following function implements our algorithm with these changes incorporated:

```
void SortedList::Insert( ItemType item )
// Post: New node containing item is in its proper place and
//   component members of list nodes are in ascending order
//
{
NodePtr currPtr;    // Moving pointer
NodePtr prevPtr;    // Trailing pointer
NodePtr newNodePtr; // Pointer to new node

newNodePtr = new NodeType;
newNodePtr->component = item;

if (dataPtr == NULL) // Empty list
{
    newNodePtr->component = NULL;
    dataPtr = newNodePtr;
    lastPtr = newNodePtr;
}
```