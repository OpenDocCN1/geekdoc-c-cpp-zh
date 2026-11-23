```
3. NodePtr ret;
4. if(!(currentNode))
5.     return NULL;
6.
7. if(!(currentNode->next))
8. {
9.     currentNode->next=nextNode;
10.    return currentNode;
11. }
12.
13. ret= reverseRecurseUtil (currentNode->next, currentNode);
14. currentNode->next=nextNode;
15.
16. return ret;
17. }
18.
19. void reverseRecurse(NodePtr* ptrHead)
20. {
21.    *ptrHead=reverseRecurseUtil(*ptrHead,NULL);
22. }
```

Analysis: Line 19-22: reverseRecurse function will call a reverseRecurseUtil function to reverse the list and the pointer returned by the reverseRecurseUtil will be the head of the reversed list.
Line 9 & 14: the current node will point to the nextNode that is previous node of the old list.

Note: A linked list can be reversed using two approaches the one approach is by using three pointers. The Second approach is using recursion both are linear solution, but three-pointer solution is more efficient.

# Remove duplicates from the linked list

Remove duplicate values from the linked list. The linked list is sorted and it contains some duplicate values, you need to remove those duplicate values.
(You can create the required linked list using SortedInsert() function)