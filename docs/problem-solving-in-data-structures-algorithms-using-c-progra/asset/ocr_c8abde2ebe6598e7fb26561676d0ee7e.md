Analysis: Find the proper location of the node and add it to the list. Manage next and prev pointer of the node so that list always remain double linked list.

# Example 7.32:

```
1.  /*
2.      Print A singly linked list
3.      */
4.  void printList(NodePtr head)
5.  {
6.      printf("List is :: ");
7.      while(head!=NULL)
8.      {
9.          printf(" %d ",head->value);
10.         head=head->next;
11.     }
12.     printf("\n");
13. }
```

Analysis: Print list is same as just traversing the list and printing the values of the nodes.

# Reverse a doubly linked List iteratively

# Example 7.33:

```
1.  /*
2.      Reverse a doubly linked List iteratively
3.      */
4.  void reverseList(Node **ptrHead, Node **ptrTail)
5.  {
6.      NodePtr head=*ptrHead;
7.      NodePtr tempNode;
8.      while(head)
9.      {
10. 
```