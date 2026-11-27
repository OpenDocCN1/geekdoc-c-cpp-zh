```
24 /**********************************************************************
25 // LinkedList class *
26 /**********************************************************************
27
28 template <class T>
29 class LinkedList
30 {
31 private:
32 ListNode<T> *head; // List head pointer
33
34 public:
35 // Constructor
36 LinkedList()
37 { head = NULL; }
38
39 // Destructor
40 ~LinkedList();
41
42 // Linked list operations
43 void appendNode(T);
44 void insertNode(T);
45 void deleteNode(T);
46 void displayList() const;
47 };
48
49 /**********************************************************************
50 // appendNode appends a node containing the value *
51 // passed into newValue, to the end of the list. *
52 /**********************************************************************
53
54 template <class T>
55 void LinkedList<T>::appendNode(T newValue)
56 {
57 ListNode<T> *newNode; // To point to a new node
58 ListNode<T> *nodePtr; // To move through the list
59
60 // Allocate a new node and store newValue there.
61 newNode = new ListNode<T>(newValue);
62
63 // If there are no nodes in the list
64 // make newNode the first node.
65 if (!head)
66 head = newNode;
67 else // Otherwise, insert newNode at end.
68 {
69 // Initialize nodePtr to head of list.
70 nodePtr = head;
71
72 // Find the last node in the list.
73 while (nodePtr->next)
74 nodePtr = nodePtr->next;
75
76
```