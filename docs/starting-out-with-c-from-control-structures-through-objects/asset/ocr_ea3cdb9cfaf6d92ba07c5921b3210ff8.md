```
```cpp
// Insert newNode as the last node.
nodePtr->next = newNode;
}
}

//***************************************************************
// displayList shows the value stored in each node *
// of the linked list pointed to by head. *
//***************************************************************

template <class T>
void LinkedList<T>::displayList() const
{
ListNode<T> *nodePtr; // To move through the list
// Position nodePtr at the head of the list.
nodePtr = head;

// While nodePtr points to a node, traverse
// the list.
while (nodePtr)
{
// Display the value in this node.
cout << nodePtr->value << endl;

// Move to the next node.
nodePtr = nodePtr->next;
}
}

//***************************************************************
// The insertNode function inserts a node with *
// numValue copied to its value member. *
//***************************************************************

template <class T>
void LinkedList<T>::insertNode(T newValue)
{
ListNode<T> *newNode; // A new node
ListNode<T> *nodePtr; // To traverse the list
ListNode<T> *previousNode = NULL; // The previous node

// Allocate a new node and store newValue there.
newNode = new ListNode<T>(newValue);

// If there are no nodes in the list
// make newNode the first node.
if (!head)
{
head = newNode;
newNode->next = NULL;
}
```
```