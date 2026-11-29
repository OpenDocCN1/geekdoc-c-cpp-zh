
```c
/* create new nodes at intermediate stages */
temp -> link = malloc ( sizeof ( struct polynode ) ) ;
temp = temp -> link ;
}
```

```c
/* assign coefficient and exponent */
temp -> coeff = x ;
temp -> exp = y ;
temp -> link = NULL ;
}
```

```c
/* displays the contents of linked list representing a polynomial */
display_poly ( struct polynode *q )
{
/* traverse till the end of the linked list */
while ( q != NULL )
{
printf ( "%.1f x^%d : ", q -> coeff, q -> exp ) ;
q = q -> link ;
}
printf ( "\b\b\b " ) ; /* erases the last colon */
}
```

```c
/* adds two polynomials */
void poly_addition ( struct polynode *x, struct polynode *y,
struct polynode **s )
{
struct polynode *z ;
/* if both linked lists are empty */
if ( x == NULL && y == NULL )
return ;
/* traverse till one of the list ends */
while ( x != NULL && y != NULL )
{
/* create a new node if the list is empty */
if ( *s == NULL )
{
*s = malloc ( sizeof ( struct polynode ) ) ;
z = *s ;
}
/* create new nodes at intermediate stages */
else
{
z -> link = malloc ( sizeof ( struct polynode ) ) ;
z = z -> link ;
}
/* store a term of the larger degree polynomial */
if ( x -> exp < y -> exp )
{
z -> coeff = y -> coeff ;
z -> exp = y -> exp ;
y = y -> link ; /* go to the next node */
}
else
{
if ( x -> exp > y -> exp )
{
z -> coeff = x -> coeff ;
z -> exp = x -> exp ;
x = x -> link ; /* go to the next node */
}
else
{
/* add the coefficients, when exponents are equal */
if ( x -> exp == y -> exp )
{
/* assigning the added coefficient */
z -> coeff = x -> coeff + y -> coeff ;
z -> exp = x -> exp ;
/* go to the next node */
x = x -> link ;
y = y -> link ;
}
}
}
}
}
/* assign remaining terms of the first polynomial to the result */
while ( x != NULL )
{
if ( *s == NULL )
{
*s = malloc ( sizeof ( struct polynode ) ) ;
z = *s ;
}
else
{
z -> link = malloc ( sizeof ( struct polynode ) ) ;
z = z -> link ;
}
/* assign coefficient and exponent */
z -> coeff = x -> coeff ;
z -> exp = x -> exp ;
x = x -> link ; /* go to the next node */
}
/* assign remaining terms of the second polynomial to the result */
while ( y != NULL )
{
if ( *s == NULL )
{
*s = malloc ( sizeof ( struct polynode ) ) ;
z = *s ;
}
else
{
z -> link = malloc ( sizeof ( struct polynode ) ) ;
z = z -> link ;
}
/* assign coefficient and exponent */
z -> coeff = y -> coeff ;
z -> exp = y -> exp ;
y = y -> link ; /* go to the next node */
}
z -> link = NULL ; /* assign NULL at end of resulting linked list */
}
```

In this program the poly_append() function is called several times to build the two polynomials which are pointed to by the pointers first and second. Next the function poly_addition() is called to carry out the addition of two polynomials. In this function the linked lists representing the two polynomials are traversed till the end of one of them is reached. While doing this traversal the polynomials are compared on term by term basis. If the exponents of the two terms being compared are equal then their coefficients are added and the result is stored in the third polynomial. If the exponents of two terms are not equal then the term with the bigger exponent is added to the third polynomial. During the traversal if the end of one of the list is reached the control breaks out of the while loop. Now the remaining terms of that polynomial whose end has not been reached are simply appended to the resulting polynomial. Lastly, the terms of the resulting polynomials are displayed using the function display_poly().

And now a program to carry out multiplication of the two polynomials

```c
/* Program 62 */
/* Program to multiply two polynomials maintained as linked lists */
#include "alloc.h"
/* structure representing a node of a linked list. The node can store a term of a polynomial */
struct polynode
{
float coeff ;
int exp ;
struct polynode *link ;
};
```

```c
void poly_append ( struct polynode **, float, int );
void poly_multiply ( struct polynode *, struct polynode *,
struct polynode ** );
padd ( float, int, struct polynode ** );
```

```c
main()
{
struct polynode *first, *second, *mult ;
int i = 1 ;
first = second = mult = NULL ; /* empty linked lists */
poly_append ( &first, 3, 5 ) ;
poly_append ( &first, 2, 4 ) ;
poly_append ( &first, 1, 2 ) ;
clrscr ( ) ;
display_poly ( first ) ;
poly_append ( &second, 1, 6 ) ;
poly_append ( &second, 2, 5 ) ;
poly_append ( &second, 3, 4 ) ;
printf ( "\n\n" ) ;
display_poly ( second ) ;
printf ( "\n" ) ;
while ( i++ < 79 )
printf ( "-" ) ;
poly_multiply ( first, second, &mult ) ;
printf ( "\n\n" ) ;
display_poly ( mult ) ;
}
```

```c
/* adds a term to a polynomial */
void poly_append ( struct polynode **q, float x, int y )
{
struct polynode *temp ;
temp = *q ;
/* create a new node if the list is empty */
if ( *q == NULL )
{
*q = malloc ( sizeof ( struct polynode ) ) ;
temp = *q ;
}
else
{
/* traverse the entire linked list */
while ( temp -> link != NULL )
temp = temp -> link ;
/* create new nodes at intermediate stages */
temp -> link = malloc ( sizeof ( struct polynode ) ) ;
temp = temp -> link ;
}
/* assign coefficient and exponent */
temp -> coeff = x ;
temp -> exp = y ;
temp -> link = NULL ;
}
```

```c
/* displays the contents of linked list representing a polynomial */
display_poly ( struct polynode *q )
{
/* traverse till the end of the linked list */
while ( q != NULL )
{
printf ( "%.1f x^%d : ", q -> coeff, q -> exp ) ;
q = q -> link ;
}
printf ( "\b\b\b " ) ; /* erases the last colon(:) */
}
```

```c
/* multiplies the two polynomials */
void poly_multiply ( struct polynode *x, struct polynode *y,
struct polynode **m )
{
struct polynode *y1 ;
float coeff1, exp1 ;
y1 = y ; /* point to the starting of the second list */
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
y = y -> link ;
/* add the new term to the resultant polynomial */
padd ( coeff1, exp1, m ) ;
}
y = y1 ; /* reposition the pointer to the starting of
the second linked list */
x = x -> link ; /* go to the next node */
}
}
}
}
```

```c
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
if ( temp -> exp > e && ( temp -> link -> exp < e ||
temp -> link == NULL ) )
{
r = malloc ( sizeof ( struct polynode ) ) ;
r -> coeff = c;
r -> exp = e ;
r -> link = temp -> link ;
temp -> link = r ;
return ;
}
temp = temp -> link ; /* go to next node */
}
}
}
```

In this program once again the poly_append( ) function is called to build the two polynomials. Followed by this, the poly_multiply( ) function is called to carry out the multiplication of the two polynomials. In this function if it is found that both the linked lists (representing the two polynomials being multiplied) are non-empty then the control goes in a pair of while loops. Here each term of the second polynomial is multiplied with every term of the first polynomial. As this proceeds and a new term is built, the function p_add( ) is called to add this term to the resulting polynomial. In p_add( ) each term of the existing resulting polynomial is scanned to find whether there exists a term in this polynomial whose exponent is same as that of the term to be added. If it is so, then the corresponding coefficient of the existing polynomial is updated, otherwise the new term is simply appended to the end of the existing polynomial. Yet again the resulting polynomial is displayed using the function display_poly( ).

## Sorting a Linked List

Suppose, we wish to sort the elements of a linked list. We can use any of the standard sorting algorithms for carrying out the sorting. While performing the sorting, when it is time to exchange two elements, we can adopt any of the following two strategies:

- (a) Exchange the data part of two nodes, keeping the links intact. This is shown in Figure 5.1.

![](img/6577173eed0a4e69b21775a979fdd704_151_0.png)

Figure 5.1

Suppose the elements 8 and 3 are to be exchanged. While carrying out the exchange only 8 gets exchanged with 3. The link part of node being pointed to by p and the link part of node being pointed to by q remains unchanged. To make this absolutely clear take a look at Figure 5.2. In this instead of showing links I have shown the actual addresses of nodes. Referring to Figure 5.2 you can observe that after the exchange of 8 and 3 the addresses stored in nodes pointed to by p and q (i.e. addresses 500 and 750) have remained intact.
