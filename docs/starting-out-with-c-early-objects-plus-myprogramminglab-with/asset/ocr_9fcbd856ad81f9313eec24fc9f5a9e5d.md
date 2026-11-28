```
{
    double value;
    ListNode *next;
    ListNode(double valuel, ListNode *next1 = NULL)
    {
        value = valuel;
        next = next1;
    }
};
ListNode *head;      // List head pointer
public:
NumberList() { head = NULL; }   // Constructor
~NumberList();        // Destructor
void add(double number);
void remove(double number);
void displayList() const;
};
```

Because ListNode does not need to be accessed by any code outside of NumberList, we have declared it inside the NumberList class. We have also declared ListNode in a protected section to make it accessible to classes that may later be derived from ListNode.

Notice that the constructor initializes the head pointer to NULL, thereby indicating that the list starts out empty. The class has an add function that takes a value and adds it to the end of the list, as well as a displayList function that prints to the screen all values stored in the list. A destructor function destroys the list by deleting all its nodes. With the exception of remove(), all of these functions are defined in NumberList.cpp. The remove() function will be added later.

# Contents of NumberList.cpp

```
#include "NumberList.h"
using namespace std;

//************************************************
// add adds a new element to the end of the list. *
//************************************************
void NumberList::add(double number)
{
    if (head == NULL)
       head = new ListNode(number);
    else
    {
        // The list is not empty
        // Use nodePtr to traverse the list
        ListNode *nodePtr = head;
        while (nodePtr->next != NULL)
            nodePtr = nodePtr->next;

        // nodePtr->next is NULL so nodePtr points to the last node
        // Create a new node and put it after the last node
        nodePtr->next = new ListNode(number);
    }
}
```