# # Contents of LinkedList.h

```
1 #include <iostream>
2 using namespace std;
3 template <class T>
4 class LinkedList
5 {
6 protected:
7 // Declare a class for the list node
8 struct ListNode
9 {
10 T value;
11 ListNode *next;
12 ListNode(T *value, ListNode *next1 = NULL)
13 {
14 value = value;
15 next = next1;
16 }
17 };
18 ListNode *head; // List head pointer
19 public:
20 LinkedList() { head = NULL; } // Constructor
21 ~LinkedList(); // Destructor
22 void add(T value);
23 void remove(T value);
24 void displayList() const;
25 };
26
27 /**********************************************************************
28 * Adds a new element to the end of the list. *
29 ************************************************************************/
30 template <class T>
31 void LinkedList<T>::add(T value)
32 {
33 if (head == NULL)
34 head = new ListNode(value);
35 else
36 {
37 // The list is not empty
38 // Use nodePtr to traverse the list
39 ListNode *nodePtr = head;
40 while (nodePtr->next != NULL)
41 nodePtr = nodePtr->next;
42
43 // nodePtr->next is NULL so nodePtr points to the last node
44 // Create a new node and put it after the last node
45 nodePtr->next = new ListNode(value);
46 }
47
48 /**********************************************************************
49 // Removes a number from a list. The function *
50 // does not assume that the list is sorted. *
51 ************************************************************************/
52 template <class T>
53 void LinkedList<T>::remove(T value)
```