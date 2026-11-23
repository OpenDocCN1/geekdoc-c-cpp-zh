```
12.             }
13.             while(currNode!=NULL)
14.             {
15.                 nextNode=currNode->next;
16.                 if(nextNode && nextNode->value == delValue)
17.                 {
18.                     currNode->next = nextNode->next;
19.                     free(nextNode);
20.                     return;
21.                 }
22.                 else
23.                 {
24.                     currNode=nextNode;
25.                 }
26.             }
27.         }
28.     }
```

**Analysis:**
Line 7-12: If the value stored in first node is the value that need to deleted, so the head of the list will change so this case is handled separately. Else, in no other case head of linked list will change.

Line 14-27: We traverse the link list in a loop to find the node that need to be deleted. We are keeping nextNode as the next of currNode. We always compare nextNode value with the delValue and currNode’s next pointer will point to the nextNode’s next pointer. Then nextNode is the node that needs to be deleted which is finally free at line 20.

Delete all the occurrence of particular value in linked list.

# Example 7.10:

```
1.             void DeleteNodes(NodePtr* ptrHead, int delValue)
2.             {
3.                 printf("\nDelete Node \n");
```