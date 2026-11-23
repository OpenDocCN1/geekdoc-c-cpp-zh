```
NodePtr currNode=*ptrHead;
NodePtr nextNode;
NodePtr delNode;

while(currNode!=NULL && currNode->value==delValue)/*first node */
{
    *ptrHead=currNode->next;
    delNode=currNode;
    currNode=currNode->next;
    free(delNode);
}

while(currNode!=NULL)
{
    nextNode=currNode->next;
    if(nextNode && nextNode->value == delValue)
    {
        currNode->next = nextNode->next;
        free(nextNode);
    }
    else
    {
        currNode=nextNode;
    }
}
```

# Analysis:

Line 8-14: While loop will delete all the nodes that are at the front of the list, which have valued equal to delValue.

Line 16-28: In this while loop, we will be deleting all the nodes that are having value equal to the delValue.

# Delete node from the linked list given its pointer