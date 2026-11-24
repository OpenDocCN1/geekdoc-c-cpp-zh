
```
Delete(In: item) Revised
Set currPtr to dataPtr
Set prevPtr to NULL
WHILE currPtr != NULL AND currPtr->component != item
   Set prevPtr to currPtr
   Set currPtr to currPtr->link
IF currPtr != NULL
   Set prevPtr->link to currPtr->link
   Delete currPtr
```

Are there any end conditions that we missed? If the node to be deleted is the first node, we must update dataPtr. If the node to be deleted is the last node, we must update lastPtr. If the node to be deleted is the only node in the list, both dataPtr and lastPtr must be updated. These tests must be done before the deletion is made.

```
...
IF currPtr != NULL      // Item is found
   IF currPtr == dataPtr   // Item is in first node
      Set dataPtr to currPtr->link   // delete first node
   ELSE
      Set prevPtr->link to currPtr->link   // delete item
   IF currPtr == lastPtr   // Item is in last node
      Set lastPtr to prevPtr   // reset lastPtr
   Delete currPtr      // deallocate currPtr
```

```
void List::Delete(ItemType item)
{
   NodePtr prevPtr = NULL;      // Trailing pointer
   NodePtr currPtr = dataPtr;   // Loop control pointer
   while (currPtr != NULL && currPtr->component != item)
   {
      prevPtr = currPtr;
      currPtr = currPtr->link;
   }
   if (currPtr != NULL)
   {      // item is found
      if (currPtr == dataPtr)      // item is in first node
         dataPtr = currPtr->link;   // item is in first node
      else
         prevPtr->link = currPtr->link;
      if (currPtr == lastPtr)      // item is in last node
         lastPtr = prevPtr;
      delete currPtr;
      length--;
   }
}
```

As a walk-through example to check our algorithm, let's delete the node whose component is 20. The structure is shown below, with the nodes labeled as they are when the While statement is reached.

![](img/072322c3be4443731901ac3fb2a79d1a_767_0.png)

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

## Resetting the List

This function initializes currentPos for a traversal. The constructor sets it originally; this function must reset it to point to the head of the list: dataPtr.

```
void List::ResetList()
{
    currentPos = dataPtr;
}
```

## Getting the Next Item

This algorithm is identical to the one in the array-based list implementation. We return the contents of the node pointed to by `currentPtr` and then set `currentPtr` to point to the next node. We don't have to worry about dereferencing the NULL pointer, because the precondition for the function states that there is another item to be returned.

```
ItemType List::GetNextItem()
{
    ItemType item;
    item = currentPos->component;
    currentPos = currentPos->link;
    return item;
}
```

Now we have finished looking at all the action responsibilities, leaving only the knowledge responsibilities to examine. Three of these are so straightforward that we show the code with no explanation: GetLength, IsEmpty, and HasNext.

```
int List::GetLength() const
{
    return length;
}
```

```
bool List::IsEmpty() const
{
    return (dataPtr == NULL);
}
```

```
bool List::HasNext() const
{
    return (currentPos != NULL);
}
```

## Testing for the Full Linked List

Theoretically, a linked list cannot be full. However, there is a possibility that the list might be so long that the heap runs out of memory to supply to the new operator. We show how to handle this situation in Chapter 16 when we cover exceptions. Until then, we just let function IsFull return false.

```
bool List::IsFull() const
{
    return false;
}
```

## Searching the List

We actually looked at this algorithm when we were searching the list for an item to delete. In fact, we can use the first part of the code directly. However, because we are not deleting a component, we do not need the pointer to the previous node.

```
bool List::IsThere() const
{
    NodePtr currPtr = dataPtr;    // Loop control pointer
    while (currPtr != NULL && currPtr->component != item)
        currPtr = currPtr->link;

    if (currPtr == NULL)
        return true;
    else
        return false;
}
```

Now we need to collect these functions in an implementation file and write a driver to test them. As this is an alternative implementation of a class, we can use the same driver that we used to test the array-based list implementation.

Here is the specification file:

```
// SPECIFICATION FILE (list.h)
// This file gives the specification of a list abstract data type.
// The list components are not assumed to be in order by value.
********************************************************************
typedef int ItemType;       // Type of each component
struct NodeType;          // Forward declaration
class List
{
public:
    List();
    // Constructor
    // Post: Empty list has been created

    // Action responsibilities
    void Insert(ItemType item);
    // Pre:  List is not full and item is not in the list
    // Post: item is in the list and length has been incremented
    void Delete(ItemType item);
    // Post: item is not in the list

    void ResetList();
    // Pre:  List has been initialized.
    // Post: Current position is reset to the first item in the list
    ItemType GetNextItem();
    // Assumptions:  No transformers are called during the iteration.
    //             There is an item to be returned; that is, HasNext is true when
    //             this method is invoked.
    // Pre:  ResetList has been called if this is not the first iteration.
    // Post: Returns item at the current position.

    // Knowledge responsibility
    int GetLength() const;
    // Post: Returns the length of the list
    bool IsEmpty() const;
    // Post: Returns true if list is empty; false otherwise
    bool IsFull() const;
    // Post: Returns true if list if full; false otherwise
    bool IsThere(ItemType item) const;
    // Post: Returns true if item is in the list and false otherwise
    bool HasNext() const;
    // Post: Returns true if there is another item to be returned;
    //       false otherwise

private:
    NodeType* dataPtr;      // Pointer to the first node in the list
    int length;
    NodeType* currentPos;   // Pointer to the current position
                            // in a traversal
    NodeType* lastPtr;      // Pointer to the last node in the list
};
```

Here is the implementation file:

```
//********************************************************************
//  IMPLEMENTATION FILE (List.cpp)
//  This file implements the List class member functions
//  List representation: A linked list with head and tail
//  pointers, a length field, and a current position pointer.
//********************************************************************

#include "list.h"
#include <iostream>
#include <cstddef>        // For NULL

using namespace std;

typedef NodeType* NodePtr;

struct NodeType
{
   ItemType component;
   NodePtr link;
};

List::List()
//  Post: dataPtr == NULL
{
   dataPtr = NULL;
   currentPos = dataPtr;
   length = 0;
   lastPtr = NULL;
}

//********************************************************************

void List::Insert(ItemType item)
//  Post: New node containing item is at the end of the linked list
//        and lastPtr points to the new node
{
   NodePtr newNodePtr = new NodeType;
   newNodePtr->component = item;
   newNodePtr->link = NULL;
   if (lastPtr == NULL)
      dataPtr = newNodePtr;
   else
      lastPtr->link = newNodePtr;
   lastPtr = newNodePtr;
   length++;
}
