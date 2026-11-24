```
```cpp
// IMPLEMENTATION FILE (list.cpp)
// This file implements the List class member functions
// List representation: A linked list with head and tail
// pointers, a length field, and a current position pointer.
//******************************************************************
#include "List.h"
#include <iostream>
#include <cstddef>    // For NULL

using namespace std;

typedef NodeType* NodePtr;
struct NodeType
{
    ItemType component;
    NodePtr link;
};

List::List()
// Post: dataPtr == NULL
{
    dataPtr = NULL;
    currentPos = dataPtr;
    length = 0;
    lastPtr = NULL;
}

//******************************************************************

void List::Insert(ItemType item)
// Post: New node containing item is at the end of the linked list
//       and lastPtr points to the new node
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

//******************************************************************
```
```