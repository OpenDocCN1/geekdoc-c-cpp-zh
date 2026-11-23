list and both the lists are null. Then both the lists are equal and so return 1. Line 6-7: List is compared recursively. If either one of the list is empty or the value of corresponding nodes is unequal, then this function will return 0. Line 9: Recursively calls compare list function for the next node of the current nodes.

# Compare List

# Example 7.19:

```
1. int compareList2(NodePtr head1, NodePtr head2)
2. {
3. while( head1!=NULL && head2!=NULL )
4. {
5. if(head1->value!=head2->value)
6. return 0;
7. head1=head1->next;
8. head2=head2->next;
9. }
10. if(head1==head2)
11. {
12. return 1;
13. }
14. else
15. {
16. return 0;
17. }
18. }
```

# Analysis:

Line 3-9: Both the lists are traversed until one list is empty or there value of the corresponding node is unequal.
Line 11-17: If both the list are reached to the end, which means both the list are equal so return 1 else return 0.

# Find Length