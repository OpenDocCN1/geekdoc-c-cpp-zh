```
7.      tempPtr->value=value;
8.      tempPtr->next=NULL;
9.      if(*ptrHead == NULL)
10.     {
11.             *ptrTail=*ptrHead=tempPtr;
12.     }
13.     else
14.     {
15.             NodePtr tail = *ptrTail;
16.             tail->next=tempPtr;
17.             *ptrTail=tempPtr;
18.     }
19.     return 1;
20. }
```

Analysis:
Line 4-8: New linked list node is created and the value stored inside it and its next points to NULL.
Line 9-12: If the linked list is empty. Then the new node will be pointed by ptrTail and ptrHead.
Line 15-17: If linked list is not empty, then list ptrHead will not change. Only the ptrTail will be changed and it will point to this new node.

# Sorted Insert

Insert an element in sorted order in linked list given Head pointer

![](bbox=[0.27, 0.69, 0.72, 0.82])