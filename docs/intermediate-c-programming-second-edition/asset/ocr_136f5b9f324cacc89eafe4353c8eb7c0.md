![](bbox=[0.12, 0.05, 0.88, 0.34])

FIGURE 20.1: (a) The original linked list. The list's first points to A. (b) The reversed linked list. The list's first points to E. (c)-(g) Process to reverse the linked list. The GND symbol (used in some books) indicates the end of the list, i.e., NULL.

```
Node * List_reverse(Node * head)
{
    if (head == NULL) { return NULL; } // empty list, nothing to do
    Node * orighead = head;
    Node * revhead = NULL; // must initialize to NULL
    Node * origsec = NULL; // will be updated before using
    while (orighead != NULL)
    {
        origsec = orighead -> next;
        orighead -> next = revhead;
        revhead = orighead;
        orighead = origsec;
    }
    return revhead;
}
```

The order of the four steps inside while is important. Changing the order makes the function incorrect. For example, reversing lines 11 and 12 would lose the remaining list because orighead has already been changed and origsec is the same as revhead. Remember to initialize revhead to NULL because it will be the end of the reversed list. It is unnecessary to initialize origsec because it is orighead -> next before origsec is used.