```
11.     tempNode=head->next;
12.     head->next=head->prev;
13.     head->prev=tempNode;
14.     if(!head->prev)
15.     {
16.         *ptrTail=*ptrHead;
17.         *ptrHead=head;
18.         return;
19.     }
20.     head=head->prev;
21. }
22.     return;
23. }
```

Analysis: Traverse the list and swap next and prev pointer of each node. When you have reached to the end of the list swap ptrTail and ptrHead pointers.

# Example 7.34: Delete a singly linked list

```
1.     void deleteList(NodePtr* ptrHead, NodePtr* ptrTail)
2.     {
3.         printf("\ndeleteList\n");
4.         NodePtr deleteMe=*ptrHead;
5.         NodePtr nextNode;
6.         while(deleteMe!=NULL)
7.         {
8.             nextNode=deleteMe->next;
9.             free(deleteMe);
10.           deleteMe=nextNode;
11.       }
12.       *ptrTail=ptrHead=NULL;
13.   }
```

Analysis: Traverse the list and delete each node of the list one by one.