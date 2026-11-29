

r = malloc ( sizeof ( struct node ) ) ;

为新节点分配好空间后，其数据部分填入 num，链接部分填入 NULL。请注意，该节点现在将成为列表中的最后一个节点。

现在剩下要做的就是将前一个最后一个节点与新的最后一个节点连接起来。前一个最后一个节点由 temp 指向，新的最后一个节点由 r 指向。它们通过以下语句连接：

```
temp -> link = r ;
```

该链接由此建立。

关于语句 temp = temp -> link 如何使 temp 指向列表中的下一个节点，常常存在困惑。让我们通过一个例子来理解这一点。假设在包含 4 个节点的链表中，temp 指向第一个节点。如图 4.7 所示。

![](img/6577173eed0a4e69b21775a979fdd704_107_0.png)

### 图 4.7

我没有显示指向下一个节点的链接，而是在每个节点的链接部分显示了下一个节点的地址。

当我们执行语句

```
temp = temp -> link ;
```

右侧结果为 400。该地址现在存储在 temp 中。

结果，temp 开始指向地址为 400 的节点。实际上，该语句移动了 temp，使其开始指向列表中的下一个节点。

现在让我们来理解 addatbeg() 函数。假设列表中已有 5 个节点，我们希望在现有链表的开头添加一个新节点。这种情况如图 4.8 所示。

![](img/6577173eed0a4e69b21775a979fdd704_107_1.png)

### 图 4.8

要在开头添加新节点，首先为该节点分配空间，并通过以下语句将数据存储在其中：

```
temp -> data = num ;
```

现在我们需要使该节点的链接部分指向现有的第一个节点。这已通过以下语句实现：

```
temp -> link = *q ;
```

最后，必须将此新节点设为列表中的第一个节点。这已通过以下语句实现：

```
*q = temp ;
```

addafter() 函数允许我们在链表中指定节点之后添加一个新节点。

首先，通过一个循环跳过所需数量的节点，之后将添加新节点。假设我们希望在列表中的第 3 个节点之后添加一个包含数据 99 的新节点。控制到达 for 循环外部时，指针的位置如图 4.10(a) 所示。

![](img/6577173eed0a4e69b21775a979fdd704_109_0.png)

### 图 4.10

现在为要插入的节点分配空间，并将 99 存储在其数据部分。剩下要做的就是重新调整链接，使 99 位于 3 和 4 之间。这通过以下语句实现：

```
r -> link = temp -> link ;
temp -> link = r ;
```

第一条语句使包含 99 的节点的链接部分指向包含 4 的节点。第二条语句确保包含 3 的节点的链接部分指向包含 99 的节点。执行第二条语句后，3 和 4 之间的原有链接被断开。因此现在 3 不再指向 4，而是指向 99。

display() 和 count() 函数非常简单直接。我留给你自己去理解。

这引出了程序中的最后一个函数，即 delete()。在此函数中，通过 while 循环，我们遍历了整个链表，在每个节点处检查它是否是要删除的节点。如果是，我们检查被删除的节点是否是链表中的第一个节点。如果是，我们只是将 p

（它与 *q 相同）移到下一个节点，然后删除了之前的节点。

如果要删除的节点是中间节点，则删除前后各种指针和链接的位置如图 4.9 所示。

![](img/6577173eed0a4e69b21775a979fdd704_108_0.png)

### 图 4.9

初学者常有的一种错误印象是，链表仅用于存储整数。然而，链表几乎可以用于存储任何类似数据。例如，可以存在浮点数链表、姓名链表，甚至记录链表，其中每条记录包含员工的姓名、年龄和工资。这些链表如下图所示。

![](img/6577173eed0a4e69b21775a979fdd704_109_1.png)

### 图 4.11

既然我们已经了解了如何维护链表，那么如何确保添加到链表中的每个元素都插入到这样一个位置，使得链表始终保持升序排列呢？它如下所示...

```
/* Program 54 */
/* Program for adding and deleting nodes from an ascending order
linked list */
#include "alloc.h"

struct node
{
    int data ;
    struct node *link ;
};

main( )
{
    struct node *p ;
    p = NULL ; /* empty linked list */

    add ( &p, 5 ) ;
    add ( &p, 1 ) ;
    add ( &p, 6 ) ;
    add ( &p, 4 ) ;
    add ( &p, 7 ) ;

    clrscr( ) ;
    display ( p ) ;
    printf ( "\nNo. of elements in Linked List = %d", count ( p ) ) ;

    delete ( &p, 7 ) ;
    delete ( &p, 4 ) ;
    delete ( &p, 5 ) ;
    delete ( &p, 9 ) ;

    display ( p ) ;
    printf ( "\nNo. of elements in Linked List = %d", count ( p ) ) ;
}

/* adds node to an ascending order linked list */
add ( struct node **q, int num )
{
    struct node *r, *temp = *q ;

    r = malloc ( sizeof ( struct node ) ) ;
    r -> data = num ;

    /* if list is empty or if new node is to be inserted before
       the first node */
    if ( *q == NULL || ( *q ) -> data > num )
    {
        *q = r ;
        ( *q ) -> link = temp ;
    }

    else
    {
        /* traverse the entire linked list to search the position to insert
           the new node */
        while ( temp != NULL )
        {
            if ( temp -> data <= num && ( temp -> link -> data > num ||
                 temp -> link == NULL ) )
            {
                r -> link = temp -> link ;
                temp -> link = r ;
                return ;
            }
            temp = temp -> link ; /* go to the next node */
        }
    }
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
count ( struct node *q )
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

/* deletes the specified node from the linked list */
delete ( struct node **q, int num )
{
    struct node *old, *temp ;
    temp = *q ;
    while ( temp != NULL )
    {
        if ( temp -> data == num )
        {
            /* if node to be deleted is the first node in the linked list */
            if ( temp == *q )
            {
                *q = temp -> link ;
                /* free the memory occupied by the node */
                free ( temp ) ;
                return ;
            }
            /* deletes the intermediate node in the linked list */
            else
            {
                old -> link = temp -> link ;
                free ( temp ) ;
                return ;
            }
        }
        /* traverse the linked list till the last node is reached */
        old = temp ; /* old points to the previous node */
        temp = temp -> link ; /* go to the next node */
    }
    printf ( "\nElement %d not found", num ) ;
}

对链表有了初步了解后，让我们探讨一下还可以对链表执行哪些进一步操作。如何将现有链表中的链接反转，使得最后一个节点变成第一个节点，而第一个节点变成最后一个节点？下面是一个展示如何实现这种链接反转的程序。

/* Program 55 */
/* Program to reverse a linked list */
#include "alloc.h"

/* structure containing a data part and link part */
struct node
{
    int data ;
    struct node *link ;
};

reverse ( struct node ** ) ;
main( )
{
    struct node *p ;

