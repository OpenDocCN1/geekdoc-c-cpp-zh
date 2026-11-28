```
//********************************************************************
// displayList outputs a sequence of all values  *
// currently stored in the list.  *
//********************************************************************
void NumberList::displayList() const
{
   ListNode *nodePtr = head;  // Start at head of list
   while (nodePtr)
   {
      // Print the value in the current node
      cout << nodePtr->value << "  ";
      // Move on to the next node
      nodePtr = nodePtr->next;
   }
}
```

```
//********************************************************************
// Destructor deallocates the memory used by the list.  *
//********************************************************************
NumberList::~NumberList()
{
   ListNode *nodePtr = head;  // Start at head of list
   while (nodePtr != NULL)
   {
      // garbage keeps track of node to be deleted
      ListNode *garbage = nodePtr;
      // Move on to the next node, if any
      nodePtr = nodePtr->next;
      // Delete the "garbage" node
      delete garbage;
   }
}
```

Because the NumberList class contains pointers to dynamically allocated memory, it needs to be equipped with both a copy constructor and an overloaded assignment operator before it can safely be used in situations that require copies of lists to be made.

# Adding an Element to the List

![](bbox=[0.07, 0.73, 0.16, 0.82])

The add member function accepts as an argument a number of type double, creates a node containing the number, and adds it to the end of the list. The basic idea is as follows. If the list is empty, the newly created node becomes the only node in the list:

```
head = new ListNode(number);
```

If, on the other hand, the list is not empty, we take a pointer nodePtr, set it to the beginning of the list, and walk it down the list until it points to the last node. We will know it is pointing to the last node when nodePtr->next equals NULL. The code for starting the pointer at the beginning of the list and walking it down to the end is

```
ListNode *nodePtr = head;
while (nodePtr->next != NULL)
   nodePtr = nodePtr->next;
```