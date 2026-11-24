```
IF fromPtr is NULL
Return NULL
ELSE
Set toPtr = new NodeType
Set toPtr->component = fromPtr->component
Set toPtr->link = PtrToCopy(fromPtr->link)
Return toPtr
```

Like the solution to the Towers of Hanoi problem, this scheme looks too simple—yet it is the full algorithm. Because the argument that is passed to each recursive call is **fromPtr->link**, the number of nodes left in the original list becomes smaller with each call. The base case occurs when the pointer into the original list becomes **NULL**. Following is the C++ function that implements this algorithm.

```
NodePtr PtrToCopy(NodePtr fromPtr)
// Pre: fromPtr points to a list node or NULL
// Post: If fromPtr is not NULL, a copy of the entire sublist
// starting with *fromPtr is on the free store and
// function value is the pointer to front of this sublist
// else
// Return value is NULL
{
NodePtr toPtr; // Pointer to newly created node
if (fromPtr == NULL)
return NULL; // Base case
else
{ // Recursive case
toPtr = new NodeType;
toPtr->component = fromPtr->component;
toPtr->link = PtrToCopy(fromPtr->link);
return toPtr;
}
}
```

Let's perform a code walk-through of the function call

```
newListPtr = PtrToCopy(listPtr);
```

using the following list:

![](bbox=[0.12, 0.79, 0.53, 0.85])

Call 1: **fromPtr** points to the node containing 49 and is not **NULL**. A new node is allocated and its **component** value is set to 49.