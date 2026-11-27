
Program 17-4 demonstrates the function by first building a list of three nodes, and then deleting them one by one.

## Program 17-4

```cpp
// This program demonstrates the deleteNode member function.
#include <iostream>
#include "NumberList.h"
using namespace std;

int main()
{
  // Define a NumberList object.
  NumberList list;

  // Build the list with some values.
  list.appendNode(2.5);
  list.appendNode(7.9);
  list.appendNode(12.6);

  // Display the list.
  cout << "Here are the initial values:\n";
  list.displayList();
  cout << endl;

  // Delete the middle node.
  cout << "Now deleting the node in the middle.\n";
  list.deleteNode(7.9);

  // Display the list.
  cout << "Here are the nodes left.\n";
  list.displayList();
  cout << endl;

  // Delete the last node.
  cout << "Now deleting the last node.\n";
  list.deleteNode(12.6);

  // Display the list.
  cout << "Here are the nodes left.\n";
  list.displayList();
  cout << endl;

  // Delete the only node left in the list.
  cout << "Now deleting the only remaining node.\n";
  list.deleteNode(2.5);

  // Display the list.
  cout << "Here are the nodes left.\n";
  list.displayList();
  return 0;
}
```

## Program 17-4 (continued)

## Program Output

```
Here are the initial values:
2.5
7.9
12.6

Now deleting the node in the middle.
Here are the nodes left.
2.5
12.6

Now deleting the last node.
Here are the nodes left.
2.5

Now deleting the only remaining node.
Here are the nodes left.
```

To illustrate how deleteNode works, we will step through the first call which deletes the node containing 7.9 as its value. This node is in the middle of the list.

In the deleteNode function, look at the else part of the second if statement. This is lines 138 through 139. This is where the function will perform its action since the list is not empty, and the first node does not contain the value 7.9. Just like insertNode, this function uses nodePtr and previousNode to traverse the list. The while loop in lines 145 through 149 terminates when the value 7.9 is located. At this point, the list and the other pointers will be in the state depicted in Figure 17-16.

## Figure 17-16

![](img/cb50af9c16179642c9b2f83307a76847_1047_0.png)

Next, the following statement in line 156 executes:

```
previousNode->next = nodePtr->next;
```

This statement causes the links in the list to bypass the node that nodePtr points to. Although the node still exists in memory, this removes it from the list, as illustrated in Figure 17-17.

## Figure 17-17

![](img/cb50af9c16179642c9b2f83307a76847_1048_0.png)

The statement in line 157 uses the delete operator to complete the total deletion of the node.

## Destroying the List

It's important for the class's destructor to release all the memory used by the list. It does so by stepping through the list, deleting one node at a time. The code is shown here:

```
167 NumberList::~NumberList()
168 {
169 ListNode *nodePtr; // To traverse the list
170 ListNode *nextNode; // To point to the next node
171
172 // Position nodePtr at the head of the list.
173 nodePtr = head;
174
175 // While nodePtr is not at the end of the list...
176 while (nodePtr != NULL)
177 {
178 // Save a pointer to the next node.
179 nextNode = nodePtr->next;
180
181 // Delete the current node.
182 delete nodePtr;
183
184 // Position nodePtr at the next node.
185 nodePtr = nextNode;
186 }
187 }
```

Notice the use of nextNode instead of previousNode. The nextNode pointer is used to hold the position of the next node in the list, so that it will be available after the node pointed to by nodePtr is deleted.

## Checkpoint

- 17.8 What are the two steps involved in deleting a node from a linked list?
- 17.9 When deleting a node, why can’t you just use the delete operator to remove it from memory? Why must you take the steps you listed in response to Question 17.8?
- 17.10 In a program that uses several linked lists, what might eventually happen if the class destructor does not destroy its linked list?

## 17.3 A Linked List Template

**CONCEPT:** A template can be easily created to store linked lists of any type.

The limitation of the NumberList class is that it can only hold double values. The class can easily be converted to a template that will accept any data type, as shown in the following code. (This file is stored in the Student Source Code Folder Chapter 17\ LinkedList Template Version 1.)

## Contents of LinkedList.h (Version 1)

```cpp
// A class template for holding a linked list.
#ifndef LINKEDLIST_H
#define LINKEDLIST_H
#include <iostream>    // For cout and NULL
using namespace std;

template <class T>
class LinkedList
{
private:
   // Declare a structure for the list.
   struct ListNode
   {
      T value;           // The value in this node
      struct ListNode *next;  // To point to the next node
   };

   ListNode *head;      // List head pointer

public:
   // Constructor
   NumberList()
   { head = NULL; }

   // Destructor
   ~NumberList();
}

//******************************************************************
// appendNode appends a node containing the value *
// passed into newValue, to the end of the list. *
//******************************************************************

template <class T>
void LinkedList<T>::appendNode(T newValue)
{
    ListNode *newNode; // To point to a new node
    ListNode *nodePtr; // To move through the list

    // Allocate a new node and store num there.
    newNode = new ListNode;
    newNode->value = newValue;
    newNode->next = NULL;

    // If there are no nodes in the list
    // make newNode the first node.
    if (!head)
        head = newNode;
    else // Otherwise, insert newNode at end.
    {
        // Initialize nodePtr to head of list.
        nodePtr = head;

        // Find the last node in the list.
        while (nodePtr->next)
            nodePtr = nodePtr->next;

        // Insert newNode as the last node.
        nodePtr->next = newNode;
    }
}

//******************************************************************
// displayList shows the value *
// stored in each node of the linked list *
// pointed to by head. *
//******************************************************************

template <class T>
void LinkedList<T>::displayList()
{
    ListNode *nodePtr; // To move through the list

    // Position nodePtr at the head of the list.
    nodePtr = head;

    // While nodePtr points to a node, traverse
    // the list.
    while (nodePtr)
    {
        // display the value in this node.
        cout << nodePtr->value << endl;

        // Move to the next node.
        nodePtr = nodePtr->next;
    }
}

//***************************************************************
// The insertNode function inserts a node with *
// value copied to its value member.           *
//***************************************************************

template <class T>
void LinkedList<T>::insertNode(T newValue)
{
    ListNode *newNode;      // A new node
    ListNode *nodePtr;      // To traverse the list
    ListNode *previousNode = NULL; // The previous node

    // Allocate a new node and store num there.
    newNode = new ListNode;
    newNode->value = newValue;

    // If there are no nodes in the list
    // make newNode the first node.
    if (!head)
    {
        head = newNode;
        newNode->next = NULL;
    }
    else // Otherwise, insert newNode.
    {
        // Position nodePtr at the head of list.
        nodePtr = head;

        // Initialize previousNode to NULL.
        previousNode = NULL;

        // Skip all nodes whose value is less than num.
        while (nodePtr != NULL && nodePtr->value < newValue)
        {
            previousNode = nodePtr;
            nodePtr = nodePtr->next;
        }
    }

    // If the new node is to be the first in the list,
    // insert it before all other nodes.
    if (previousNode == NULL)
    {
        head = newNode;
        newNode->next = nodePtr;
    }
    else // Otherwise insert after the previous node.
    {
        previousNode->next = newNode;
        newNode->next = nodePtr;
    }
}

/********************************************************************
// The deleteNode function searches for a node *
// with searchValue as its value. The node, if found, *
// is deleted from the list and from memory. *
/********************************************************************/

template <class T>
void LinkedList<T>::deleteNode(T searchValue)
{
    ListNode *nodePtr; // To traverse the list
    ListNode *previousNode; // To point to the previous node

    // If the list is empty, do nothing.
    if (!head)
        return;

    // Determine if the first node is the one.
    if (head->value == searchValue)
    {
        nodePtr = head->next;
        delete head;
        head = nodePtr;
    }
    else
    {
        // Initialize nodePtr to head of list.
        nodePtr = head;

        // Skip all nodes whose value member is
        // not equal to num.
        while (nodePtr != NULL && nodePtr->value != searchValue)
        {
            previousNode = nodePtr;
            nodePtr = nodePtr->next;
        }
    }

    // If nodePtr is not at the end of the list,
    // link the previous node to the node after
    // nodePtr, then delete nodePtr.
```
