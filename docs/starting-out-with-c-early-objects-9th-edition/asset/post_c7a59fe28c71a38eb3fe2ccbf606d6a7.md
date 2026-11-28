
```
Contents of SortedNumberList.h
1 #include "NumberList.h"
2 class SortedNumberList : public NumberList
3 {
4   public:
5     void add(double number);
6 };
```

## Inserting a Node into a Sorted List

Suppose that we have a linked list of numbers that is sorted in ascending order. We want to write the add function so that it inserts its argument number in the list at a position that leaves the list sorted.

There are two cases to consider. The first case is when the new number to be inserted should go *before every node already in the list*. This happens when the list is either empty, or the first number in the list is greater or equal to number:

```
if (head == nullptr || head->value >= number)
  head = new ListNode(number, head);
```

Note that the order of these two tests should not be reversed: you should make sure that head is not nullptr before you try to access head->value: Trying to evaluate the expression head->value will result in a run-time error if head is nullptr.

The second case that should be considered is when the new number needs to go *after one of the nodes already in the list*. In this case, the new number will need to be placed just *before* the first node that has a value greater than or equal to the number. To locate such a node, we use a pointer called nodePtr. We will start nodePtr at the second node and then keep moving it forward in the list until it falls off the end of the list (this will happen when nodePtr becomes nullptr) or it points to a node whose value is greater than or equal to number (this will happen when the expression nodePtr->value >= number becomes true). In order to insert the new node just before nodePtr, we will need a pointer to the node that precedes the one that nodePtr points to. To this end, we use a pointer previousNodePtr that always points to the node previous to the one that nodePtr points to. The whole process of finding the insertion point is accomplished by the following code:

```
previousNodePtr = head;
nodePtr = head->next;

// Find the insertion point
while (nodePtr != nullptr && nodePtr->value < number)
{
  previousNodePtr = nodePtr;
  nodePtr = nodePtr->next;
}
```

The entire function, including the code for creating a new node and inserting it at the point just after previousNodePtr but before nodePtr, is given here:

```
Contents of SortedNumberList.h
1 #include "SortedNumberList.h"
2
3 //********************************************************************
4 // Adds a number to the sorted list. *
5 // This function overrides add in NumberList. *
6 //********************************************************************
void SortedNumberList::add(double number)
{
    ListNode *nodePtr, *previousNodePtr;

    if (head == nullptr || head->value >= number)
    {
        // A new node goes at the beginning of the list
        head = new ListNode(number, head);
    }
    else
    {
        previousNodePtr = head;
        nodePtr = head->next;

        // Find the insertion point
        while (nodePtr != nullptr && nodePtr->value < number)
        {
            previousNodePtr = nodePtr;
            nodePtr = nodePtr->next;
        }

        // Insert the new node just before nodePtr
        previousNodePtr->next = new ListNode(number, nodePtr);
    }
}
```

Program 17-4 is a program that uses the add function. A discussion of how the function works follows the program.

### Program 17-4

```
// This program illustrates the NumberList append,
// insert, and displayList member functions.
#include "SortedNumberList.h"
int main()
{
   SortedNumberList list;

   // Add elements in order
   list.add(2.5);
   list.add(7.9);
   list.add(12.6);

   // Add a value that should go in the middle of the list
   list.add(10.5);

   // Display the list
   list.displayList();
   cout << endl;
   return 0;
}
```

### Program Output

2.5 7.9 10.5 12.6

Like Program 17-3, Program 17-4 starts out by building a list with the values 2.5, 7.9, and 12.6. Because of the order of addition to the list, each of these values is handled by the if clause in lines 11–15 of SortedNumberList.cpp. The add function is then called with argument 10.5. This time, the else part in lines 16–26 is executed. The statements

```
previousNodePtr = head;
 nodePtr = head->next;
```

are executed, giving the situation depicted in Figure 17-9.

### Figure 17-9

![](img/b0fd593dc94af7459b788a558d2ae110_1085_0.png)

The while loop then executes once, leaving the state of the linked list as shown in Figure 17-10.

### Figure 17-10

![](img/b0fd593dc94af7459b788a558d2ae110_1085_1.png)

At this point, nodePtr->value is greater than or equal to number, so the loop terminates.

The statement after the loop is executed:

```
previousNodePtr->next = new ListNode(number, nodePtr);
```

This final state of the list is illustrated in Figure 17-11.

### Figure 17-11

![](img/b0fd593dc94af7459b788a558d2ae110_1086_0.png)

This leaves the list in its final state. If you follow the links from the head pointer to the nullptr, you will see that the nodes are stored in the order of their value members.

### Checkpoint

- 17.5 What is the difference between appending a node to a list and inserting a node into a list?
- 17.6 Which is easier to code, appending or inserting?
- 17.7 Why does the insertNode function shown in this section use a previousNodePtr pointer?

## Removing an Element

Removing an element from a linked list requires a number of steps:

![](img/b0fd593dc94af7459b788a558d2ae110_1086_1.png)

- 1. Locating the node containing the element to be removed
- 2. Unhooking the node from the list
- 3. Deleting the memory allocated to the node

The remove member function uses a pointer nodePtr to search for a node containing the value number that is to be removed. During this process, a second pointer previousNodePtr trails behind nodePtr, always pointing to the node preceding the one pointed to by nodePtr. When nodePtr points to the node to be deleted, previousNodePtr->next is set to nodePtr->next. This causes the successor pointers in the list to bypass the node containing number, allowing its memory to be freed using delete. The entire function is shown here:

```
25 //***************************************************************
26 // Removes a number from a list. The function *
27 // does not assume that the list is sorted. *
28 //***************************************************************
29
30 void NumberList::remove(double number)
31 {
32    ListNode *nodePtr, *previousNodePtr;
33
34    // If the list is empty, do nothing
35    if (!head) return;
36
37    // Determine if the first node is the one to delete
38    if (head->value == number)
    {
        nodePtr = head;
        head = head->next;
        delete nodePtr;
    }
    else
    {
        // Initialize nodePtr to the head of the list
        nodePtr = head;
        // Skip nodes whose value member is not number
        while (nodePtr != nullptr && nodePtr->value != number)
        {
            previousNodePtr = nodePtr;
            nodePtr = nodePtr->next;
        }
        // Link the previous node to the node after
        // nodePtr, then delete nodePtr
        if (nodePtr)
        {
            previousNodePtr->next = nodePtr->next;
            delete nodePtr;
        }
    }
}
```

Notice that the remove() function is a member of NumberList rather than SortedNumberList. Unlike add(), the remove() function works with both sorted and unsorted lists and so does not have to be overridden. The file RNumberList.cpp, found on the book's companion website, is a simple modification of the NumberList.cpp: It simply adds the implementation of remove(). Program 17-5 demonstrates this new function by first building a list of three values and then removing the values one by one.

### Program 17-5

```
// This program demonstrates the remove member function.
#include "NumberList.h"
using namespace std;

int main()
{
    NumberList list;

    // Build the list
    list.add(2.5);
    list.add(7.9);
    list.add(12.6);

    // Display the list
    cout << "Here are the initial values:\n";
    list.displayList();
    cout << "\n";
```
