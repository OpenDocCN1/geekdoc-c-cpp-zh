The next diagram shows the status after initialization. The only thing that changes is the value in the component field of newNodePtr.

![](bbox=[0.26, 0.15, 0.74, 0.36])

# Insert(20)

```
newNodePtr = new NodeType;
newNodePtr->component = item;
if (dataPtr == NULL)
else
currPtr = dataPtr;
prevPtr = NULL;
while (currPtr != NULL && currPtr->component < item)
currPtr = currPtr->link;
newNodePtr->link = currPtr;
if (prevPtr == NULL)
dataPtr = newNodePtr;
```

![](bbox=[0.26, 0.6, 0.74, 0.76])

# Insert(60) (pick up with loop)

```
while (currPtr != NULL && currPtr->component < item)
currPtr = currPtr->link;
```