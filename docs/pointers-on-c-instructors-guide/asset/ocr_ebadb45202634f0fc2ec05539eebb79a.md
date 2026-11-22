```
newnode( int value ){
    Node *neww;
    new = (Node *)malloc( sizeof( Node ) );
    assert( new != 0 );
    new->value = value;
    return neww;
}
main()
{
    Node *head;
    head = newnode( 5 );
    head->link = newnode( 10 );
    head->link->link = newnode( 15 );
    head->link->link->link = 0;
}
```

# Solution 11.4

linklist.c

Another good approach is to construct the list in reverse order.