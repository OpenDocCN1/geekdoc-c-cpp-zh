```
List::List(const List& otherList)
// Copy-constructor
// Post: A deep copy of otherList is created and the external pointer
// now points to this list
{
    NodePtr fromPtr; // Pointer into list being copied from
    NodePtr toPtr; // Pointer into new list being built
    if (otherList.dataPtr == NULL)
    {
        dataPtr = NULL;
        return;
    }
    // Copy first node
    fromPtr = otherList.dataPtr;
    dataPtr = new NodeType;
    dataPtr->component = fromPtr->component;
    // Copy remaining nodes
    toPtr = dataPtr;
    fromPtr = fromPtr->link;
    while (fromPtr != NULL)
    {
        // Copy nodes from original to duplicate
        {
            toPtr->link = new NodeType; // Store new node in link of
            // last node added to new list
            toPtr = toPtr->link; // toPtr points to new node
            toPtr->component = fromPtr->component; // Copy component to new node
            fromPtr = fromPtr->link; // fromPtr points to next node
            // of original list
        }
    }
    toPtr->link = NULL;
    lastPtr = toPtr; // Set last pointer
}
```

If a copy-constructor is present, the default method of initialization (member-by-member copying) is circumvented. Instead, the copy-constructor is implicitly invoked whenever one object is initialized by another.

In summary, the default operations of assignment and initialization may be dangerous when objects point to dynamic data on the free store.¹ Member-by-member assignment and initialization cause only pointers to be copied, not the pointed-to data. If a class allocates and deallocates dynamic data, it almost certainly needs the following suite of member functions to ensure deep copying