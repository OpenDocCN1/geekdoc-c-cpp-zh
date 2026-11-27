```
{ if (alist == NULL)
    return NULL;
else
{
    // add the value to the end of the tail
    alist->next = addList->next, value);
    return alist;
}
```

```
NumberList2::NumberList *NumberList2::remove(ListNode *alist, double value)
{
    if (alist == NULL) return NULL;
    // The List is not empty
    //
    // so, do we delete the value and return the tail
    // if so, delete value = value
    //
    ListNode *nodePtr;
    ListNode *previousNode;
    //
    // Position nodePtr:
    nodePtr = alist;
    previousNode = NULL;
    //
    // Skip all nodes whose value member is
    // equal to value.
    while
    {
        // value is not the first on the list.
        // Returns the list with the value removed
        // from the tail of the list
        alist->head = remove(alist->next, value);
        return alist;
    }
}
```

```
NumberList2::~NumberList2()
{
    ListNode *ptr = head;
    while (ptr != NULL)
    {
        // garbage points to the node to be deleted
        ListNode *garbage = ptr;
        // do on to the next node
        ptr = ptr->next;
        // delete the current node
        delete garbage;
    }
}
```

The following program demonstrates the use of