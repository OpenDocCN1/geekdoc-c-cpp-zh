these member functions.

```
Program 17-8

// This program demonstrates the recursive member
// functions of the NumberList class.
#include "NumberList.h"
#include <iostream>
using namespace std;

int main()
{
   NumberList list;
   double num;

   list.appendNode(2.5);
   list.appendNode(7.9);
   list.add(12.6);

   cout << "Here are the nodes of the list: \n";
   list.displayList();
   cout << endl << endl;

   cout << "Enter a number to add: ";
   cin >> num;
   list.insertNode(num);

   cout << "Here are the nodes of the list: \n";
   list.displayList();
   cout << endl << endl;

   cout << "Enter a number to remove: ";
   cin >> num;
   list.remove(num);

   cout << "Here are the nodes of the list: \n";
   list.displayList();
   cout << endl << endl;

   return 0;
}
```

```
Program output with Example Input Shown in Bold

Here are the nodes of the list: 2.5 7.9 12.6
Enter a number to add: 45
The numbers of the list area 2.5 7.9 12.6 45
Enter a number to remove: 7.9
The numbers of the list area 2.5 12.6 45
```

# 17.5 Variations of the Linked List

CONCEPT: There are many ways to dynamically allocate memory to link together the nodes of the linked list. Two variations of the linked list are the doubly linked list and the circular linked list.

The linked list examples that we have discussed are singly linked lists: Each node is linked to a single, following node. A variation of this is the doubly linked list. In this type of list,