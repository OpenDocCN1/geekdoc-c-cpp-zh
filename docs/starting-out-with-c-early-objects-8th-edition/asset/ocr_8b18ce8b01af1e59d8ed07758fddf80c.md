# Program 17-7 (continued)

```
50 //**************************************************************
51 // length computes the number of nodes in *
52 // a linked list *
53 //**************************************************************
54 int size(ListNode *ptr)
55 {
56    if (ptr == NULL)
57       return 0;
58    else
59       return 1 + size(ptr->next);
60 }
61
62 //**************************************************************
63 // displayList prints all the values stored *
64 // in the list *
65 //**************************************************************
66 void displayList(ListNode *ptr)
67 {
68    if (ptr != NULL)
69    {
70       cout << ptr->value << " ";
71       displayList(ptr->next);
72    }
73 }
```

```
Program Output:
The contents of the list are:
40 30 20 10
The number of items in the list is: 4
```

# Recursive Member Functions

Let's write a new version of the NumberList class in which the member functions for adding an element, removing an element, and displaying the list have recursive implementations. The class will also have a size() function. Here is the class declaration:

# Contents of NumberList2.h

```
1 #include <iostream>
2 using namespace std;
3 class NumberList2
4 {
5 protected:
6    // Declare a class for the list node
7    struct ListNode
8    {
9       double value;
10      ListNode *next;
11      ListNode(double value1, ListNode *next1 = NULL)
12      {
13         value = value1;
```