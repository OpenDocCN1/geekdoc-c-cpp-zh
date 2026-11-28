the same type. Assuming that each node will store a single data item of type double, we can declare the following type to hold the node:

```
struct ListNode
{
    double value;
    ListNode *next;
};
```

Here ListNode is the type of a node to be stored in the list, the structure member value is the data portion of the node, and the structure member next, declared as a pointer to ListNode, is the successor pointer that points to the next node.

The ListNode structure has an interesting property: It contains a pointer to a data structure of the same type and thus can be said to be a type that contains a reference to itself. Such types are called self-referential data types, or self-referential data structures.

Having declared a data type to represent a node, we can define an initially empty linked list by defining a pointer to be used as the list head and initializing its value to nullptr:

```
ListNode *head = nullptr;
```

We can now create a linked list that consists of a single node storing 12.5 as follows:

```
head = new ListNode; // allocate new node
head->value = 12.5; // store the value
head->next = nullptr; // signify end of list
```

Now let's see how we can create a new node, store 13.5 in it, and make it the second node in the list. We can use a second pointer to point to a newly allocated node into which the 13.5 will be stored:

```
ListNode *secondPtr = new ListNode;
secondPtr->value = 13.5;
secondPtr->next = nullptr; // second node is end of list
head->next = secondPtr; // first node points to second
```

Note that we have now made the second node the end of the list by setting its successor pointer, secondPtr->next, to nullptr, and we have changed the successor pointer of the list head to point to the second node. Program 17-1 illustrates the creation of a simple linked list.

# Program 17-1

```
// This program illustrates the creation
// of linked lists.
#include <iostream>
using namespace std;

struct ListNode
{
    double value;
    ListNode *next;
};
```