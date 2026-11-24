```
PtrToCopy (In: listPtr) // Iterative algorithm Out: Function value

IF listPtr is NULL
Return NULL

// Copy first node
Set fromPtr = listPtr
Set copyPtr = new NodeType
Set copyPtr->component = fromPtr->component

// Copy remaining nodes
Set toPtr = copyPtr
Set fromPtr = fromPtr->link
WHILE fromPtr is not NULL
Set toPtr->link = new NodeType
Set toPtr = toPtr->link
Set toPtr->component = fromPtr->component
Set fromPtr = fromPtr->link
Set toPtr->link = NULL
Return copyPtr
```

A recursive solution to this problem is far simpler, but it requires us to think recursively. To copy the first node of the original list, we can allocate a new dynamic node and copy the **component** value from the original node into the new node. However, we cannot yet fill in the **link** member of the new node: We must wait until we have copied the second node, so that we can store its address into the **link** member of the first node. Likewise, the copying of the second node cannot complete until we have finished copying the third node. Eventually, we copy the last node of the original list and set the **link** member of the copy node to **NULL**. At this point, the last node returns its own address to the next-to-last node, which stores the address into its **link** member. The next-to-last node returns its own address to the node before it, and so forth. The process is complete when the first node returns its address to the first (nonrecursive) call, yielding an external pointer to the new linked list.

# PtrToCopy (In: fromPtr) // Recursive algorithm Out: Function value