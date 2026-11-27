```
// Linked list operations
void appendNode(T);
void insertNode(T);
void deleteNode(T);
void displayList() const;
}

//******************************************************************
// appendNode appends a node containing the value *
// passed into newValue, to the end of the list. *
//******************************************************************

template <class T>
void LinkedList<T>::appendNode(T newValue)
{
    ListNode *newNode; // To point to a new node
    ListNode *nodePtr; // To move through the list

    // Allocate a new node and store num there.
    newNode = new ListNode;
    newNode->value = num;
    newNode->next = NULL;

    // If there are no nodes in the list
    // make newNode the first node.
    if (!head)
        head = newNode;
    else // Otherwise, insert newNode at end.
    {
        // Initialize nodePtr to head of list.
        nodePtr = head;

        // Find the last node in the list.
        while (nodePtr->next)
            nodePtr = nodePtr->next;

        // Insert newNode as the last node.
        nodePtr->next = newNode;
    }
}

//******************************************************************
// displayList shows the value *
// stored in each node of the linked list *
// pointed to by head. *
//******************************************************************

template <class T>
void LinkedList<T>::displayList()
{
    ListNode *nodePtr; // To move through the list

    // Position nodePtr at the head of the list.
    nodePtr = head;
```