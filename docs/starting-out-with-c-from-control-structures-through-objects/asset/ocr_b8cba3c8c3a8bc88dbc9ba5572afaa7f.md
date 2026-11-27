```
else // Otherwise, insert newNode.
{
  // Position nodePtr at the head of list.
  nodePtr = head;

  // Initialize previousNode to NULL.
  previousNode = NULL;

  // Skip all nodes whose value is less than newValue.
  while (nodePtr != NULL && nodePtr->value < newValue)
  {
    previousNode = nodePtr;
    nodePtr = nodePtr->next;
  }

  // If the new node is to be the lst in the list,
  // insert it before all other nodes.
  if (previousNode == NULL)
  {
    head = newNode;
    newNode->next = nodePtr;
  }
  else // Otherwise insert after the previous node.
  {
    previousNode->next = newNode;
    newNode->next = nodePtr;
  }
}

//********************************************************
// The deleteNode function searches for a node *
// with searchValue as its value. The node, if found, *
// is deleted from the list and from memory. *
//********************************************************
template <class T>
void LinkedList<T>::deleteNode(T searchValue)
{
  ListNode<T> *nodePtr; // To traverse the list
  ListNode<T> *previousNode; // To point to the previous node

  // If the list is empty, do nothing.
  if (!head)
    return;

  // Determine if the first node is the one.
  if (head->value == searchValue)
  {
    nodePtr = head->next;
    delete head;
    head = nodePtr;
  }
```