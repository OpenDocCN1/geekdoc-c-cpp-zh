# Remove Duplicate

# Example 7.36:

```
/* Remove Duplicate */
void removeDuplicate(Node *head)
{
    NodePtr deleteMe;
    while(head)
    {
        if(head->next && head->value==head->next->value)
        {
            deleteMe=head->next;
            head->next=deleteMe->next;
            head->next->prev=head;
            if(deleteMe == tail)
            {
                tail = curr;
            }
            free(deleteMe);
        }
        else
        {
            head=head->next;
        }
    }
}
```

Analysis: Remove duplicate is same as single linked list case. Consider the list as sorted remove the repeated value nodes of the list.

# Copy List Reversed

# Example 7.37:

```
void copyListReversed(NodePtr head, NodePtr* ptrHead2)
{
    printf("copy list");
}
```