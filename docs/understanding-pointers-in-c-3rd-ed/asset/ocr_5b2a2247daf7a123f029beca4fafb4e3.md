```
addatbeg ( &p, 888 );
addatbeg ( &p, 777 );
```

```
display ( p );
```

```
adder ( p, 7, 0 );
adder ( p, 2, 1 );
adder ( p, 1, 99 );
```

```
display ( p );
printf ( "\\nNo. of elements in the Linked List = %d", count ( p ) );
```

```
delete ( &p, 888 );
delete ( &p, 1 );
delete ( &p, 10 );
```

```
display ( p );
printf ( "\\nNo. of elements in the linked list = %d", count ( p ) );
}
```

```
/* adds a node at the end of a linked list */
append ( struct node **q, int num )
{
struct node *temp, *r;
temp = *q;
```

```
if ( *q == NULL ) /* if the list is empty, create first node */
{
temp = malloc ( sizeof ( struct node ) );
temp -> data = num;
temp -> link = NULL;
*q = temp;
}
```

```
else
{
temp = *q;
/* go to last node */
```

```
while ( temp -> link != NULL )
temp = temp -> link;
/* add node at the end */
r = malloc ( sizeof ( struct node ) );
r -> data = num;
r -> link = NULL;
temp -> link = r;
}
```

```
/* adds a new node at the beginning of the linked list */
addatbeg ( struct node **q, int num )
{
struct node *temp;
/* add new node */
temp = malloc ( sizeof ( struct node ) );
temp -> data = num;
temp -> link = *q;
*q = temp;
}
```

```
/* adds a new node after the specified number of nodes */
addafter ( struct node *q, int loc, int num )
{
struct node *temp, *r;
int i;
temp = q;
/* skip to desired portion */
for ( i = 0 ; i < loc ; i++ )
{
temp = temp -> link;
/* if end of linked list is encountered */
if ( temp == NULL )
```