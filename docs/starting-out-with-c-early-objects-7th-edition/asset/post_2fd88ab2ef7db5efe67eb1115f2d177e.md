
16 list->display();
17 list = list->next;
18 }
19 return 0;

## Program Output

2 5 7 9 10.5 12.6

Like Program 17-3, Program 17-4 starts out by building a list with the values 2.5, 7.9, and 12.6. Because of the order of addition to the list, however, the values are not in ascending order. Assume that in lines 11–15 of SortedNumberList.cpp. The add function is then called with argument 10.5. This time, the add part of lines 14–26 is executed. The statements

```
previousNodePtr = head;
nodePtr = head->next;
```

are executed, giving the situation depicted in Figure 17-9.

### Figure 17-9

![](img/c9f24889fd2f47832bbfd58a740f2229_1587_0.png)

The while loop then executes once, leaving the state of the linked list as shown in Figure 17-10.

### Figure 17-10

![](img/c9f24889fd2f47832bbfd58a740f2229_1588_0.png)

At this point, nodePtr->value is greater or equal to number, so the loop terminates. The statement after the loop is executed: previousNodePtr->next = new Node(number, nodePtr); This final state of the list is illustrated in Figure 17-11.

### Figure 17-11

![](img/c9f24889fd2f47832bbfd58a740f2229_1588_1.png)

This leaves the list in its final state. If you follow the links, from the head pointer to the NULL, you will see that the nodes are stored in the order of their value members.

## Checkpoint

- 17.5 What is the difference between appending a node to a list and inserting a node into a list?

- 17.6 Which is easier to code, appending or inserting?

## 17.7 Why does the insertNode function shown in this section use a previousNodePtr pointer?

## Removing an Element

Removing an element from a linked list requires a number of steps:

![](img/c9f24889fd2f47832bbfd58a740f2229_1589_0.png)

### Removing an Element from a Linked List

- 1. Locating the node containing the element to be removed.
- 2. Unlinking the node from the list.
- 3. Deleting the memory allocated to the node.

The remove member function uses a pointer nodePtr to search for a node containing the value passed as an argument to the function. During this process, a second pointer previousNodePtr trails behind nodePtr, always pointing to the node that precedes nodePtr in the list. When nodePtr points to the node to be deleted, previousNodePtr->next is set to nodePtr->next, to bypass the node containing the value to be removed. This allows the node to be unlinked from the list, allowing its memory to be freed using delete. The entire function is shown here:

```
25 // Removes a number from a list. The function *
26 // does not assume that the list is sorted. *
27 // **********************************************************
28 void Numberlist::remove(double number)
29 {
30 ListNode *nodePtr, *previousNodePtr;
31
32 // If the list is empty, do nothing.
33 if (!head)
34 return;
35
36 // Determine if the first node is the one to delete.
37 if (head->value == number)
38 {
39 nodePtr = head->next;
40 delete head;
41 head = nodePtr;
42 }
43 else
44 {
45 // Initialize nodePtr to the head of the list.
46 previousNodePtr = head;
47 nodePtr = head->next;
48
49 // Skip all nodes whose value member is not equal
50 // to number.
51 while (nodePtr != NULL && nodePtr->value != number)
52 {
53 previousNodePtr = nodePtr;
54 nodePtr = nodePtr->next;
55 }
56
57 // Link the previous node to the node after
58 // nodePtr, then delete nodePtr.
59 if (nodePtr)
60 {
61 previousNodePtr->next = nodePtr->next;
62 delete nodePtr;
63 }
64 }
```

Notice that the remove() function is a member of the NumberList class. The function works with both sorted and unsorted lists, and so does not have to be overridden. The source file NumberList.cpp contains the complete class specification of the NumberList class. It simply modifies the implementation of remove(). Figure 17.5 demonstrates this new function by removing some of the values and then removing the values one by one.

## Program 17-5

```
// This program demonstrates the remove number function.

#include "NumberList.h"
#include <iostream>
using namespace std;

int main()
{
   NumberList list;

   // Build the list.
   list.append(2.5);
   list.add(7.9);
   list.add(12.6);

   // Display the list.
   cout << "Here are the initial values.\n";
   list.displayList();
   cout << "\n\n";

   // Demonstrate the remove function.
   cout << "Now removing the value in the middle.\n";
   list.remove(7.9);
   cout << "Here are the values left.\n";
   list.displayList();
   cout << "\n\n";

   cout << "Now removing the last value.\n";
   list.remove(12.6);
   cout << "Here are the values left.\n";
   list.displayList();
   cout << "\n\n";

   cout << "Now removing the only remaining value.\n";
   list.remove(2.5);
   cout << "Here are the values left.\n";
   list.displayList();
   cout << endl;

   return 0;
}
```

```
Program Output
Here are the initial values:
2.5 7.9 12.6
Now removing the value in the middle.
Here are the values left.
2.5 12.6
Now removing the last value.
Here are the values left.
2.5
Now removing the only remaining value.
Here are the values left.
```

To illustrate how remove works, we will step through the first call, the one that removes 7.9 from the list. This is a value that is in the middle of the list.

Look at the first part of the second if statement in lines 43–63. This is where the function will perform its action because the list is not empty and the first node does not contain the value. The function uses nodePtr and previousNodePtr to traverse the list. When the loop finishes, nodePtr points to 7.9. At this point, the list head and the other pointers will be in the state depicted in Figure 17-12.

### Figure 17-12

![](img/c9f24889fd2f47832bbfd58a740f2229_1592_0.png)

Next, the following statement executes.

previousNodePtr -> next = nodePtr -> next;

This statement causes the links in the list to bypass the node that nodePtr points to. Although the node still exists in memory, this removes it from the list, as illustrated in Figure 17-13.

![](img/c9f24889fd2f47832bbfd58a740f2229_1593_0.png)

The last statement uses the delete operator to free the memory used by the deleted node.

## Checkpoint

- 17.8 What are the two steps involved in deleting a node from a linked list?

- 17.9 When deleting a node, why can't you simply delete the node pointer? What must you free from memory? Why must you take the steps you listed in response to question 17.8?

- 17.10 In a program that uses several linked lists, what might eventually happen if the programmer forgets to destroy its linked lists?

## 17.3 A Linked List Template

A major limitation of the NumberList class is that it can only store values of type double. A list can only be useful when it can be used to hold values of different types. The LinkedList class, which we will cover next, uses template classes to provide this flexibility. It uses the same logic as the NumberList class.

```
#include <iostream>
using namespace std;

template <class T>
class LinkedList
{
protected:
// Declare a class for the list node.
struct ListNode
{
T value;
struct ListNode *next; // LinkedList *next = NULL;

ListNode(T value1, ListNode *next1 = NULL)
{
value = value1;
next = next1;
}
};

ListNode *head; // List head pointer

public:
LinkedList() { head = NULL; } // Constructor
~LinkedList(); // Destructor
void appendNode(T);
void insertNode(T);
void deleteNode(T);
void displayList() const;
};

//**************************************************
// Append a new node to the end of the list. *
//**************************************************
template <class T>
void LinkedList<T>::appendNode(T value)
{
ListNode *newNode; // To point to a new node
ListNode *nodePtr; // To move through the list

// Allocate a new node and store the value there.
newNode = new ListNode(value);

// If there are no nodes in the list
// make newNode the first node.
if (!head)
head = newNode;
else // Otherwise, insert newNode at end.
{
// Initialize nodePtr to head of list.
nodePtr = head;

// Find the last node in the list.
while (nodePtr->next != NULL)
nodePtr = nodePtr->next;

// Insert newNode after the last node.
nodePtr->next = newNode;
}
}
```
