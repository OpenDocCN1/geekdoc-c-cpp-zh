```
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
```

Notice that the remove() function is a member of NumberList rather than SortedNumberList. Unlike add(), the remove() function works with both sorted and unsorted lists and so does not have to be overridden. The file RNumberList.cpp, found on the book's companion website, is a simple modification of the NumberList.cpp: It simply adds the implementation of remove(). Program 17-5 demonstrates this new function by first building a list of three values and then removing the values one by one.

# Program 17-5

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