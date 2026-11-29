```
while ( q != NULL )
{
    /* if node to be deleted is found */
    if ( q -> data == num )
    {
        /* if node to be deleted is the first node */
        if ( q == *s )
        {
            *s = ( *s ) -> next ;
            ( *s ) -> prev = NULL ;
        }
        else
        {
            /* if node to be deleted is the last node */
            if ( q -> next == NULL )
                q -> prev -> next = NULL ;
            else
            {
                /* if node to be deleted is any intermediate node */
                {
                    q -> prev -> next = q -> next ;
                    q -> next -> prev = q -> prev ;
                }
            }
            free ( q ) ;
        }
        return ; /* return back after deletion */
    }
    q = q -> next ; /* go to next node */
}
printf ( "%d not found.", num );
```

As you must have realised by now any operation on a linked list involves adjustment of links. Instead of explaining the different operations performed on a linked list, I think it would be a better idea, if I show these operations with the help of figures. Given below is a group of such figures. Keep the program given above

handy to understand the various operations performed on the linked list.

# Addition of new node at the end

Case I: Addition to an empty linked list
Related Function: d_append()
p = *s = NULL

![](bbox=[0.65, 0.31, 0.78, 0.52])

Case II: Addition to an existing linked list
Related Function: d_append()

![](bbox=[0.51, 0.59, 0.95, 0.73])

![](bbox=[0.51, 0.78, 0.95, 0.91])

Figure 4.14