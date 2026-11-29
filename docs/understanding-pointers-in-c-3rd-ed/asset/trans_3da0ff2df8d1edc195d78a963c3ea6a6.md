

## 5 指针和数据结构

在计算机科学中，链表在数据库管理系统、进程管理、操作系统、编辑器等领域被广泛应用。在上一章中，我们了解了如何使用指针实现单链表和双链表。我们还发现，在使用数组时，要存储在数组中的项目列表往往比数组的声明大小要么太短，要么太大。此外，在程序执行期间，列表无法超出声明数组的大小。另外，在列表中指定位置执行插入和删除等操作需要大量的数据移动，从而导致低效且耗时的算法。

链表相对于数组的主要优势在于，链表在其生命周期内可以动态增长和缩减大小。特别是，链表的最大大小无需事先知道。在实际应用中，这通常使得多个数据结构可以共享同一空间，而无需时刻关注它们的相对大小。

链表的第二个优势在于它们提供了灵活性，允许高效地重新排列项目。这种灵活性是以牺牲对列表中任意项目的快速访问为代价获得的。

在本章中，我们将编写程序对链表执行更复杂的操作。我们还将了解如何使用链表来维护多项式并对其进行操作。让我们从合并两个链表开始。

### 链表合并

假设我们有两个由两个独立指针指向的链表，并希望将这两个列表合并到第三个列表中。在进行此合并时，我们希望确保同时出现在两个列表中的元素在第三个列表中只出现一次。实现此功能的程序如下。假设在一个列表中，所有元素都是唯一的。

```c
/* Program 60 */
/* Program to merge two linked lists, restricting the common elements to
occur only once */
#include "alloc.h"

struct node
{
    int data ;
    struct node *link ;
} ;

main( )
{
    struct node *first, *second, *third ;
    first = second = third = NULL ; /* empty linked lists */

    add ( &first, 1 );
    add ( &first, 2 );
    add ( &first, 3 );
    add ( &first, 4 );
    add ( &first, 5 );
    add ( &first, 6 );
    add ( &first, 7 );

    clrscr( ) ;
    printf ( "First linked list : *" );
    display ( first ) ;
    printf ( "\nNo. of elements in Linked List : %d", count ( first ) );

    add ( &second, 8 ) ;
    add ( &second, 9 ) ;
    add ( &second, 3 ) ;
    add ( &second, 4 ) ;
    add ( &second, 5 ) ;
    add ( &second, 6 ) ;
    add ( &second, 7 ) ;

    printf ( "\n\nSecond linked list : *" );
    display ( second ) ;
    printf ( "\nNo. of elements in Linked List : %d", count ( second ) );

    merge ( first, second, &third ) ;
    printf ( "\n\nThe concatenated list : *" );
    display ( third ) ;
    printf ( "\nNo. of elements in Linked List : %d", count ( third ) );
}

/* adds node to an ascending order linked list */
add ( struct node **q, int num )
{
    struct node *r, *temp = *q ;

    r = malloc ( sizeof ( struct node ) ) ;
    r -> data = num ;

    /* list is empty or if new node is to be inserted before the first node */
    if ( ( q == NULL || ( q -> data > num ) ) )
    {
        *q = r ;
        ( *q ) -> link = temp ;
    }

    /* traverse the entire linked list to search the position to insert the new node */
    while ( temp != NULL )
    {
        if ( temp -> data < num && ( temp -> link -> data > num ||
        temp -> link == NULL ) )
        {
            r -> link = temp -> link ;
            temp -> link = r ;
            return ;
        }
        temp = temp -> link ; /* 'go to next node */
    }

    r -> link = NULL ;
    temp -> link = r ;
}

/* displays the contents of the linked list */
display ( struct node *q )
{
    printf ( "\n" ) ;

    /* traverse the entire linked list */
    while ( q != NULL )
    {
        printf ( "%d ", q -> data ) ;
        q = q -> link ;
    }
}

/* counts the number of nodes present in the linked list */
count ( struct node * q )
{
    int c = 0 ;
    /* traverse the entire linked list */
    while ( q != NULL )
    {
        q = q -> link ;
        c++ ;
    }
    return c ;
}

/* merges the two linked lists, restricting the common elements to occur only once in the final list */
merge ( struct node *p, struct node *q, struct node **s )
{
    struct node *z ;
    z = NULL ;
    /* if both lists are empty */
    if ( p == NULL && q == NULL )
        return ;
    /* traverse both linked lists till the end. If end of any one list is reached loop is terminated */
    while ( p != NULL && q != NULL )
    {
        /* if node being added in the first node */
        if ( *s == NULL )
        {
            *s = malloc ( sizeof ( struct node ) ) ;
            z = *s ;
        }
        else
        {
            z -> link = malloc ( sizeof ( struct node ) ) ;
            z = z -> link ;
        }

        if ( p -> data < q -> data )
        {
            z -> data = p -> data ;
            p = p -> link ;
        }
        else
        {
            if ( q -> data < p -> data )
            {
                z -> data = q -> data ;
                q = q -> link ;
            }
            else
            {
                if ( p -> data == q -> data )
                {
                    z -> data = q -> data ;
                    p = p -> link ;
                    q = q -> link ;
                }
            }
        }
    }
    /* end of first list has not been reached */
    while ( p != NULL )
    {
        z -> link = malloc ( sizeof ( struct node ) ) ;
        z = z -> link ;
        z -> data = p -> data ;
        p = p -> link ;
    }
    /* end of second list has been reached */
    while ( q != NULL )
    {
        z -> link = malloc ( sizeof ( struct node ) ) ;
        z = z -> link ;
        z -> data = q -> data ;
        q = q -> link ;
    }
    z -> link = NULL ;
}
```

在本程序中，与往常一样，我们首先构建一个结构来容纳数据和链接，它们共同表示一个节点。我们使用了指针 first、second 和 third 来指向三个链表。由于一开始三个链表都是空的，这些指针包含 NULL。接下来，通过反复调用函数 add() 构建两个链表，一个由 first 指向，另一个由指针 second 指向。最后，调用 merge() 函数将两个列表合并为一个。这个合并后的列表由指针 third 指向。在合并两个列表时，假设列表本身是按升序排列的。在构建两个列表时，add() 函数确保在添加节点时，列表中的元素保持升序。在合并两个列表时，merge() 函数考虑了两个列表中任何一个为空的可能性。

### 链表与多项式

像 5x^4+2x^3+7x^2+10x-8 这样的多项式可以使用链表来维护。为了实现这一点，每个节点应包含三个元素，即系数、指数和指向下一项的链接。在维护多项式时，假设每个连续项的指数小于前一项的指数。一旦我们构建一个链表来表示多项式，就可以使用这样的列表来执行常见的多项式运算，如加法和乘法。能够执行这些操作的程序如下。

```c
/* Program 61 */
/* Program to add two polynomials maintained as linked lists */
/* include "alloc.h" */
/* structure representing a node of a linked list. The node can store term of a polynomial */
struct polynode
{
    float coeff ;
    int exp ;
    struct polynode *link ;
};
void poly_append ( struct polynode **, float, int ) ;
void poly_addition ( struct polynode *, struct polynode *, struct polynode ** ) ;
main()
{
    struct polynode *first, *second, *total ;
    int i = 0 ;
    first = second = total = NULL ;  /* empty linked lists */
    poly_append ( &first, 1.4, 5 ) ;
    poly_append ( &first, 1.5, 4 ) ;
    poly_append ( &first, 1.7, 2 ) ;
    poly_append ( &first, 1.8, 1 ) ;
    poly_append ( &first, 1.9, 0 ) ;
    clrscr ( ) ;

    display_poly ( first ) ;
    poly_append ( &second, 1.5, 6 ) ;
    poly_append ( &second, 2.5, 5 ) ;
    poly_append ( &second, -3.5, 4 ) ;
    poly_append ( &second, 4.5, 3 ) ;
    poly_append ( &second, 6.5, 1 ) ;
    printf ( "\n\n" ) ;
    display_poly ( second ) ;
    /* draws a dashed horizontal line */
    printf ( "\n" ) ;
    while ( ++i < 79 )
        printf ( "-" ) ;
    printf ( "\n\n" ) ;
    poly_addition ( first, second, &total ) ;
    display_poly ( total ) ;  /* displays the resultant polynomial */
}

/* adds a term to a polynomial */
void poly_append ( struct polynode **q, float x, int y )
{
    struct polynode *temp ;
    temp = *q ;
    /* creates a new node if the list is empty */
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
    }
}

