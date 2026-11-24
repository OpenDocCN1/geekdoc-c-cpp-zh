

你可能会损坏程序的其他部分，或者（在某些情况下）其他程序或操作系统本身！

当我们使用指向简单变量的指针时，出错的可能性不大。当我们使用指向数组的指针，并开始移动这些指针时，我们必须更加小心，以确保移动的指针始终保持在数组的边界内。当我们开始将指针传递给函数，尤其是当我们开始从函数返回指针时，我们必须更加小心，因为使用指针的代码可能与拥有或分配内存的代码相距甚远。

一个特别的问题涉及返回指针的函数。返回的指针指向的内存在哪里？在函数返回时，该内存是否仍然存在？strstr 函数（如前一单元所述）返回一个空指针（明确指向无处，调用者大概会检查它），或者返回一个指向调用者提供的输入字符串的指针，这相当安全。然而，函数绝不能做的一件事是返回指向其自身局部自动数组的指针。请记住，自动变量（包括所有非静态局部变量），包括自动数组，在函数返回时会被释放并消失。如果函数返回指向局部数组的指针，那么当调用者尝试使用它时，该指针将无效。

最后，当我们使用 malloc、calloc、realloc 和 free 进行动态内存分配时，我们必须最加小心。动态分配在程序如何使用内存方面给了我们更大的灵活性，但随之而来的责任是我们要仔细管理动态分配的内存。指针指向错误及其引起的混乱的可能性，在大量使用动态内存分配的程序中最大。你可以通过设计程序来减少这些可能性，使得很容易确保指针被正确使用，并且内存始终被正确分配和释放。（另一方面，如果你的程序设计使得满足这些保证变得乏味且麻烦，迟早你会忘记或忽略，维护将成为噩梦。）

## 12.4 链表的概念

在处理许多问题时，我们需要一个动态列表，这里的“动态”是指列表的大小要求不必在编译时已知。因此，列表在运行时可能会增长或缩小。链表是一种用于建模此类动态数据项列表的数据结构，因此将链表作为一种数据结构进行研究很重要。

数组在内存中使用顺序映射表示，其特点是元素之间的距离固定。但这有以下缺点：它使得在数组中任何任意位置进行插入或删除成为一项代价高昂的操作，因为这涉及移动一些现有元素。

当我们想要使用大小不一的数组来表示多个列表时，要么我们为每个列表使用一个单独的最大大小数组来表示，要么我们使用一个单一数组来表示每个列表。第一种方法会导致存储浪费，第二种方法会涉及大量的数据移动。

因此，我们必须使用一种替代表示法来克服这些缺点。一种替代方案是链式表示。在链式表示中，元素不必位于固定距离处。相反，我们可以将元素放在内存中的任何位置，但为了使其成为同一列表的一部分，元素必须与列表中的前一个元素链接。这可以通过在前一个元素本身中存储下一个元素的地址来实现。这要求每个元素都能够存储数据以及下一个元素的地址。因此，每个元素必须是一个至少包含两个字段的结构，一个用于存储数据值（我们称之为数据字段），另一个用于存储下一个元素的地址（我们称之为链接字段）。

因此，链表是一组元素列表，其中列表的元素可以放在内存中的任何位置，并且这些元素通过显式链接字段相互链接，即通过在前一个元素的链接字段中存储下一个元素的地址。

### 程序 12.2：这是一个用于构建和打印链表元素的程序

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};
struct node *insert(struct node *p, int n)
{
    struct node *temp;
    /* if the existing list is empty then insert a new node as the
    starting node */
    if(p==NULL)
    {
        p=(struct node *)malloc(sizeof(struct node)); /* creates new node data value passes as parameter */
        if(p==NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
        p->link = p; /* makes the pointer pointing to itself because it
        is a circular list*/
    }
    else
    {
        temp = p;
        /* traverses the existing list to get the pointer to the last node of it */
        while (temp->link != p)
            temp = temp->link;
        temp->link = (struct node *)malloc(sizeof(struct node)); /* creates new node using data value passes as parameter and
        puts its address in the link field of last node of the existing list*/
        if(temp->link == NULL)
        {
            printf("Error\n");
            exit(0);
        }
        temp = temp->link;
        temp->data = n;
        temp->link = p;
    }
    return (p);
}
void printlist ( struct node *p )
{
    struct node *temp;
    temp = p;
    printf("The data values in the list are\n");
    if(p!= NULL)
    {
        do
        {
            printf("%d\t",temp->data);
            temp=temp->link;
        } while (temp!= p);
    }
    else
        printf("The list is empty\n");
}

void main()
{
    int n;
    int x;
    struct node *start = NULL;
    printf("Enter the nodes to be created \n");
    scanf("%d",&n);
    while (n-- > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d",&x);
        start = insert(start, x);
    }

    printf("The created list is\n");
    printlist(start);
}
```

### 12.4.1 使用递归程序插入节点

链表是一种递归数据结构。递归数据结构是指无论数据大小如何，形式都相同的数据结构。你可以轻松地为这种数据结构编写递归程序。

### 程序 12.3

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};
struct node *insert(struct node *p, int n)
{
    if(p==NULL)
    {
        p=(struct node *)malloc(sizeof(struct node));
        if(p==NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
        p->link = NULL;
    }
    else
    {
        p->link = insert(p->link,n);/* the while loop replaced by recursive call */
        return (p);
    }
}
```

```c
void printlist ( struct node *p )
{
    printf("The data values in the list are\n");
    while (p!= NULL)
    {
        printf("%d\t",p->data);
        p = p->link;
    }
}
```

```c
void main()
{
    int n;
    int x;
    struct node *start = NULL;
    printf("Enter the nodes to be created \n");
    scanf("%d",&n);
    while (n-- > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d",&x);
        start = insert(start, x);
    }
    printf("The created list is\n");
    printlist(start);
}
```

### 12.4.2 对链表进行排序和反转

要对链表进行排序，首先我们遍历列表查找数据值最小的节点。然后我们删除该节点并将其追加到另一个最初为空的列表中。我们对剩余列表重复此过程，直到列表变为空，最后，我们返回一个指向所有节点被移动到的列表开头的指针。

要反转列表，我们分别维护指向前一个节点和下一个节点的指针，然后使当前节点的链接字段指向前一个节点，使前一个节点等于当前节点，并使当前节点等于下一个节点。

因此，反转列表所需的代码是

```c
prev = NULL;
while (curr != NULL)
{
    next = curr->link;
    curr->link = prev;
    prev = curr;
    curr = next;
}
```

### 程序 12.4：对列表进行排序的示例。

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};
struct node *insert(struct node *p, int n)
{
    if(p==NULL)
    {
        p=(struct node *)malloc(sizeof(struct node));
        if(p==NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
```

