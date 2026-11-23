# Example 7.20: Find the length of given linked list.

```
1. int findLength(NodePtr head)
2. {
3. int count = 0;
4. while (head)
5. {
6. count++;
7. head = head->next;
8. }
9. return count;
10. }
```

Analysis: Length of linked list is found by traversing the list until we reach the end of list.

# Nth Node from Beginning

# Example 7.21:

```
1. NodePtr nthNodeFromBeginning(NodePtr head, int index)
2. {
3. int count = 0;
4. while (head && count < index-1)
5. {
6. count++;
7. head = head->next;
8. }
9. 
10. if(head)
11. return head;
12. else
13. return NULL;
14. }
```

Analysis: Nth node can be found by traversing the list N-1 number of time