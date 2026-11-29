```
q = malloc ( sizeof ( struct dnode ) ) ;
/* assign data and pointer to the new node */
q -> prev = NULL ;
q -> data = num ;
q -> next = *s ;
/* make new node the head node */
( *s ) -> prev = q ;
*s = q ;
}
```

```
/* adds a new node after the specified number of nodes */
d_addafter ( struct dnode *q, int loc, int num )
{
    struct dnode *temp ;
    int i ;
    /* skip to desired portion */
    for ( i = 0 ; i < loc ; i++ )
    {
        q = q -> next ;
        /* if end of linked list is encountered */
        if ( q == NULL )
        {
            printf ( "\nThere are less than %d elements", loc ) ;
            return ;
        }
    }
}
```

```
/* insert new node */
q = q -> prev ;
temp = malloc ( sizeof ( struct dnode ) ) ;
temp -> data = num ;
temp -> prev = q ;
temp -> next = q -> next ;
temp -> next -> prev = temp ;
q -> next = temp ;
```

```
}
/* displays the contents of the linked list */
d_display ( struct dnode *q )
{
    printf ( "\n" ) ;
    /* traverse the entire linked list */
    while ( q != NULL )
    {
        printf ( "%2d <-->", q -> data ) ;
        q = q -> next ;
    }
    printf ( "--> NULL\n" ) ;
}
```

```
/* counts the number of nodes present in the linked list */
d_count ( struct dnode *q )
{
    int c = 0 ;
    /* traverse the entire linked list */
    while ( q != NULL )
    {
        q = q -> next ;
        c++ ;
    }
    return c ;
}
```

```
/* deletes the specified node from the doubly linked list */
d_delete ( struct dnode **s, int num )
{
    struct dnode *q = *s ;
    /* traverse the entire linked list */
```