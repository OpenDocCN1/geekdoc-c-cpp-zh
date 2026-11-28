
```cpp
void SortedNumberList::add(double number)
{
   ListNode *newPtr, *previousNodePtr;

   if (head == NULL || head->value >= number)
   {
      // A new node goes at the beginning of the list
      head = new ListNode(number, head);
   }
   else
   {
      previousNodePtr = head;
      newPtr = head->next;

      // Find the insertion point
      while (newPtr != NULL && newPtr->value < number)
      {
         previousNodePtr = newPtr;
         newPtr = newPtr->next;
      }

      // Insert the new node just before newPtr
      previousNodePtr->next = new ListNode(number, newPtr);
   }
}
```

Here is a program that uses the add function. A discussion of how the function works follows the program.

### Program 17-4

```cpp
// This program illustrates the NumberList append,
// enter, and displayList member functions.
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

Like Program 17-3, Program 17-4 starts out by building a list with the values 2.5, 7.9, and 12.6. Because of the order of addition to the list, each of these values is handled by the `if` clause in lines 11–15 of `SortedNumberList.cpp`. The `add` function is then called with argument 10.5. This time, the `else` part in lines 16–26 is executed. The statements

```
previousNodePtr = head;
newPtr = head->next;
```

are executed, giving the situation depicted in Figure 17-9.

### Figure 17-9

![](img/9245f44394d422ccff065269d9e9978e_1061_0.png)

The while loop then executes once, leaving the state of the linked list as shown in Figure 17-10.

### Figure 17-10

![](img/9245f44394d422ccff065269d9e9978e_1061_1.png)

At this point, `newPtr->value` is greater or equal to number, so the loop terminates. The statement after the loop is executed:

```
previousNodePtr->next = new ListNode(number, newPtr);
```

This final state of the list is illustrated in Figure 17-11.

### Figure 17-11

![](img/9245f44394d422ccff065269d9e9978e_1062_0.png)

This leaves the list in its final state. If you follow the links, from the head pointer to the NULL, you will see that the nodes are stored in the order of their value members.

### Checkpoint

- 17.5 What is the difference between appending a node to a list and inserting a node into a list?
- 17.6 Which is easier to code, appending or inserting?
- 17.7 Why does the insertNode function shown in this section use a previousNodePtr pointer?

## Removing an Element

Removing an element from a linked list requires a number of steps:

- 1. Locating the node containing the element to be removed.
- 2. Unhooking the node from the list.
- 3. Deleting the memory allocated to the node.

![](img/9245f44394d422ccff065269d9e9978e_1062_1.png)

The remove member function uses a pointer nodePtr to search for a node containing the value number that is to be removed. During this process, a second pointer previousNodePtr trails behind nodePtr, always pointing to the node preceding the one pointed to by nodePtr. When nodePtr points to the node to be deleted, previousNodePtr->next is set to nodePtr->next. This causes the successor pointers in the list to bypass the node containing number, allowing its memory to be freed using delete. The entire function is shown here:

```cpp
//*************
// Removes a number from a list. The function *
// does not assume that the list is sorted. *
//**************
void NumberList::remove(double number)
{
ListNode *nodePtr, *previousNodePtr;

// If the list is empty, do nothing
if (head) return;

// Determine if the first node is the one to delete
if (head->value == number)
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
   while (nodePtr != NULL && nodePtr->value != number)
   {
      previousNodePtr = nodePtr;
      nodePtr = nodePtr->next;
   }

   // Link the previous node to the node after
   // // nodePtr, then delete nodePtr
   if (nodePtr)
   {
      previousNodePtr->next = nodePtr->next;
      delete nodePtr;
   }
}
}
```

Notice that the remove() function is a member of NumberList rather than SortedNumberList. Unlike add(), the remove() function works with both sorted and unsorted lists, and so does not have to be overridden. The file RNNumberList.cpp, found on the book's companion website, is a simple modification of the NumberList.cpp: it simply adds the implementation of remove(). Program 17-5 demonstrates this new function by first building a list of three values and then removing the values one by one.

### Program 17-5

```cpp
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
   cout << "\n\n";
```

### Program 17-5 (continued)

```cpp
// Demonstrate the remove function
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

### Program Output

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

To illustrate how remove works, we will step through the first call, the one that removes 7.9 from the list. This is a value that is in the middle of the list.

Look at the else part of the second if statement, lines 44–61. This is where the function will perform its action because the list is not empty and the first node does not contain the value 7.9. Just like the sorted list version of add(), this function uses nodePtr and previousNodePtr to traverse the list. The while loop terminates when the value 7.9 is located. At this point, the list head and the other pointers will be in the state depicted in Figure 17-12.

### Figure 17-12

![](img/9245f44394d422ccff065269d9e9978e_1065_0.png)

Next, the following statement executes.

```
previousNodePtr->next = nodePtr->next;
```

This statement causes the links in the list to bypass the node that nodePtr points to. Although the node still exists in memory, this removes it from the list, as illustrated in Figure 17-13.

### Figure 17-13

![](img/9245f44394d422ccff065269d9e9978e_1065_1.png)

The last statement uses the delete operator to free the memory used by the deleted node.

![](img/9245f44394d422ccff065269d9e9978e_1065_2.png)

### Checkpoint

- 17.8 What are the two steps involved in deleting a node from a linked list?
- 17.9 When deleting a node, why can't you just use the delete operator to remove it from memory? Why must you take the steps you listed in response to question 17.8?
- 17.10 In a program that uses several linked lists, what might eventually happen if the class destructor does not destroy its linked list?

![](img/9245f44394d422ccff065269d9e9978e_1065_3.png)

## 17.3 A Linked List Template*

A major limitation of the NumberList class is that it can only hold values of type double. A list class is most useful when it can be used to hold values of different types. The LinkedList class, which we will cover next, uses templates to achieve type flexibility. It uses the same logic as the NumberList class.

* Note: This section should be skipped if Chapter 16 has not yet been covered.
