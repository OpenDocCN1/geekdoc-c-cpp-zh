for both `copyList` and `destroyList` can be seen in the listing of `ReliableNumberList.cpp` that follows.

Having the `copyList` function makes writing the copy constructor almost trivial: the constructor simply copies the linked list in the existing object and assigns the result to the head pointer of the object being created:

```
head = copyList(original.head);
```

Coding the assignment operator is not much harder. The operator first deallocates the storage for the linked list in the calling object and then assigns a copy of the list in its right operand to the head member of the calling object.

```
destroyList(head);
head = copyList(right.head);
```

You can find the full implementation details and an illustration of the use of this new class in the following listing.

# Contents of ReliableNumberList.h

```
1 #include "reliablenumberlist.h"
2
3 //***************************************************************
4 // Copy constructor
5 //***************************************************************
6 ReliableNumberList:::
7 ReliableNumberList(const ReliableNumberList& original)
8 {
9     head = copyList(original.head);
10 }
11
12 //***************************************************************
13 // Overloaded Assignment operator
14 //***************************************************************
15 ReliableNumberList&
16 ReliableNumberList::operator=(ReliableNumberList right)
17 {
18     // First destroy the linked list in this object
19     destroyList(head);
20     // Assign a copy of the linked list in other object
21     head = copyList(right.head);
22 }
23
24 //***************************************************************
25 // Make a separate copy of the linked list inside
26 // a ReliableNumberList object
27 //***************************************************************
28 NumberList::ListNode *
29 ReliableNumberList::copyList(ListNode *aList)
30 {
31     if (aList == NULL)
32         return NULL;
33     else
```