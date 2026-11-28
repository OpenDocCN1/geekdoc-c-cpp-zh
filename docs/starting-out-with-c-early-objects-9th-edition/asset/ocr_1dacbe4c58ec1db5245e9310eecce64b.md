# Program 17-7 (continued)

```
int size(ListNode *ptr)
{
   if (ptr == nullptr)
      return 0;
   else
      return 1 + size(ptr->next);
}

/**********************************************************************
// displayList prints all the values stored *
// in the list *
**********************************************************************/
void displayList(ListNode *ptr)
{
   if (ptr != nullptr)
   {
      cout << ptr->value << " ";
      displayList(ptr->next);
   }
}
```

# Program Output

The contents of the list are:
40 30 20 10
The number of items in the list is: 4

# Recursive Member Functions

Let's write a new version of the NumberList class in which the member functions for adding an element, removing an element, and displaying the list have recursive implementations. The class will also have a size() function. Here is the class declaration:

# Contents of NumberList2.h

```
#include <iostream>
using namespace std;
class NumberList2
{
protected:
   // Declare a class for the list node
   struct ListNode
   {
      double value;
      ListNode *next;
      ListNode(double value1, ListNode *next1 = nullptr)
      {
         value = value1;
         next = next1;
      }
   };
   ListNode *head;      // List head pointer
public:
   NumberList2() { head = nullptr; }   // Constructor
   ~NumberList2();               // Destructor
```