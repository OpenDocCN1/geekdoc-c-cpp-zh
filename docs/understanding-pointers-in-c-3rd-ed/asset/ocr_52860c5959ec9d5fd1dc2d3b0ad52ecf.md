```
{
    .if x^%d : ", q -> coeff, q -> exp ) ;
    = q -> link ;
}
printf ( "\b\b\b " ) ; /* erases the last colon(:) */
}
```

```
/* multiplies the two polynomials */
void poly_multiply ( struct polynode *x, struct polynode *y,
struct polynode **m )
{
    struct polynode *y1 ;
    float coeff1, exp1 ;
    y1 = y ; /* point to the starting of the seco ' list */
    if ( x == NULL && y == NULL )
        return ;
    /* if one of the list is empty */
    if ( x == NULL )
        *m = y ;
    else
    {
        if ( y == NULL )
            *m = x ;
        else /* if both linked lists exist */
        {
            /* for each term of the first list */
            while ( x != NULL )
            {
                /* multiply each term of the second linked list with a
                term of the first linked list */
                while ( y != NULL )
                {
                    coeff1 = x -> coeff * y -> coeff ;
                    exp1 = x -> exp + y -> exp ;
                }
            }
        }
    }
}
```

```
y = y -> link ;
/* add the new term to the resultant polynomial */
padd ( coeff1, exp1, m ) ;
}
y = y1 ; /* reposition the pointer to the starting of
the second linked list */
x = x -> link ; /* go to the next node */
} }
```

```
/* adds a term to the polynomial in the descending order of the exponent */
padd ( float c, int e, struct polynode **s )
{
    struct polynode *r, *temp = *s ;
    /* if list is empty or if the node is to be inserted before the first node */
    if ( *s == NULL || e > ( *s ) -> exp )
    {
        *s = r = malloc ( sizeof ( struct polynode ) ) ;
        ( *s ) -> coeff = c ;
        ( *s ) -> exp = e ;
        ( *s ) -> link = temp ;
    }
    else
    {
        /* traverse the entire linked list to search the position to insert a new
        node */
        while ( temp != NULL )
        {
            if ( temp -> exp == e )
            {
                temp -> coeff += c ;
                return ;
            }
        }
    }
}
```