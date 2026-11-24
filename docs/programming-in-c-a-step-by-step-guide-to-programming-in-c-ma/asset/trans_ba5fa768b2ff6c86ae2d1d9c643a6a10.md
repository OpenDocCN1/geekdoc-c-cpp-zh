

p->link = NULL;
}
else
{
    temp = p;
    while (temp->link != NULL)
        temp = temp->link;

    temp->link = (struct node *)malloc(sizeof(struct node));
    if(temp->link == NULL)
    {
        printf("Error\n");
        exit(0);
    }
    temp = temp->link;
    temp->data = n;
    temp->link = NULL;
}
return(p);
}
```

```c
void printlist(struct node *p)
{
    printf("The data values in the list are\n");
    while (p != NULL)
    {
        printf("%d\t", p->data);
        p = p->link;
    }
}
```

```c
/* a function to sort reverse list */
struct node *reverse(struct node *p)
{
    struct node *prev, *curr;
    prev = NULL;
    curr = p;
    while (curr != NULL)
    {
        p = p->link;
        curr->link = prev;
        prev = curr;
        curr = p;
    }
    return(prev);
}
```

```c
/* a function to sort a list */
struct node *sortlist(struct node *p)
{
    struct node *temp1, *temp2, *min, *prev, *q;
    q = NULL;
    while (p != NULL)
    {
        prev = NULL;
        min = temp1 = p;
        temp2 = p->link;
        while (temp2 != NULL)
        {
            if (min->data > temp2->data)
            {
                min = temp2;
                prev = temp1;
            }
            temp1 = temp2;
            temp2 = temp2->link;
        }
        if (prev == NULL)
            p = min->link;
        else
            prev->link = min->link;
        min->link = NULL;
        if (q == NULL)
            q = min; /* moves the node with lowest data value in the list pointed to by p to the list pointed to by q as a first node*/
        else
        {
            temp1 = q;
            /* traverses the list pointed to by q to get pointer to its last node */
            while (temp1->link != NULL)
                temp1 = temp1->link;

            temp1->link = min; /* moves the node with lowest data value in the list pointed to by p to the list pointed to by q at the end of list pointed by q*/
        }
    }
    return(q);
}
```

```c
void main()
{
    int n;
    int x;
    struct node *start = NULL;
    printf("Enter the nodes to be created \n");
    scanf("%d", &n);
    while (n > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d", &x);
        start = insert(start, x);
    }
    printf("The created list is\n");
    printlist(start);
    start = sortlist(start);
    printf("The sorted list is\n");
    printlist(start);
    start = reverse(start);
    printf("The reversed list is\n");
    printlist(start);
}
```

## 12.4.3 删除单链表中指定的节点

要删除一个节点，首先确定要删除的节点编号（此操作基于假设：链表中的节点从 1 到 n 依次编号）。然后遍历链表，获取指向编号为给定值的节点的指针，以及指向要删除节点之前的节点的指针。接着，将要删除节点之前的节点的链接字段指向要删除节点之后的节点，并释放要删除的节点。

### 程序 12.5：操作节点示例。

```c
#include <stdio.h>
#include <stdlib.h>
struct node *delet(struct node *, int);
int length(struct node *);
struct node
{
    int data;
    struct node *link;
};
```

```c
struct node *insert(struct node *p, int n)
{
    struct node *temp;
    if (p == NULL)
    {
        p = (struct node *)malloc(sizeof(struct node));

        if (p == NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
        p->link = NULL;
    }
    else
    {
        temp = p;
        while (temp->link != NULL)
            temp = temp->link;

        temp->link = (struct node *)malloc(sizeof(struct node));
        if (temp->link == NULL)
        {
            printf("Error\n");
            exit(0);
        }

        temp = temp->link;
        temp->data = n;
        temp->link = NULL;
    }

    return (p);
}
```

```c
void printlist(struct node *p)
{
    printf("The data values in the list are\n");
    while (p != NULL)
    {
        printf("%d\t", p->data);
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
    scanf("%d", &n);
    while (n-- > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d", &x);
        start = insert(start, x);
    }
    printf(" The list before deletion is\n");
    printlist(start);
    printf("\n Enter the node no \n");
    scanf(" %d", &n);
    start = delet(start, n);
    printf(" The list after deletion is\n");
    printlist(start);
}
```

```c
/* a function to delete the specified node*/
struct node *delet(struct node *p, int node_no)
{
    struct node *prev, *curr;
    int i;

    if (p == NULL)
    {
        printf("There is no node to be deleted \n");
    }
    else
    {
        if (node_no > length(p))
        {
            printf("Error\n");
        }
        else
        {
            prev = NULL;
            curr = p;
            i = 1;
            while (i < node_no)
            {
                prev = curr;
                curr = curr->link;
                i = i + 1;
            }
            if (prev == NULL)
            {
                p = curr->link;
                free(curr);
            }
            else
            {
                prev->link = curr->link;
                free(curr);
            }
        }
    }
    return(p);
}
```

```c
/* a function to compute the length of a linked list */
int length(struct node *p)
{
    int count = 0;
    while (p != NULL)
    {
        count++;
        p = p->link;
    }
    return(count);
}
```

## 自我评估问题

5. 链表是一种用于建模动态数据项列表的数据结构，是 _______ 的集合。

6. 链表使用 ________ 内存分配技术。

## 12.5 总结

在运行时分配内存的过程称为动态内存分配。内存分配使用三个函数：malloc、calloc 和 realloc。这些函数返回 void 指针，因此可以将其强制转换为任何数据类型，从而使这些函数具有通用性。程序执行期间用于动态分配的内存空间称为堆。当指针没有指向你认为的位置，如果你无意中访问或修改它所指向的内存，可能会损坏程序的其他部分。因此，在动态内存分配中，指针的安全性至关重要。链表是动态内存分配的应用之一。

## 12.6 终结问题

- 1. 假设存在带有结构标签 student 的结构定义，编写 malloc 函数为结构分配空间。
- 2. 编写一个结构定义，表示链表中的节点，包含两个整型数据字段。
- 3. 如果 ptr 指向一个节点，且 link 是节点的地址字段，如何从该节点移动到下一个节点？
- 4. 解释链表。

## 12.7 自我评估问题答案

- 1. 动态内存分配。
- 2. 错误
- 3. free()
- 4. realloc()
- 5. 节点。
- 6. 动态

## 12.8 终结问题答案

```c
1 ptr=(struct student *) malloc(sizeof(struct student));
2 struct node
{
    int data1;
    int data2;
    struct node *link;
};

3 ptr=ptr->link;
4 A linked list is a data structure that is used to model a dynamic list of data items and is a collection of nodes. (Refer to section 12.4 for more details)
```

## 12.9 练习

- 1. 编写一个菜单驱动程序，创建一个班级学生的链表并执行以下操作。
  - i. 输出列表的内容
  - ii. 编辑指定学生的详细信息
  - iii. 统计超过指定年龄和体重的学生人数

- 2. 编写一个程序，在链表中指定节点之后插入一个节点。

- 3. 编写一个程序，统计链表中的节点数量。

- 4. 编写一个程序，合并两个已排序的列表。

- 5. 简要说明如何使用链表表示多项式。编写一个程序来相加两个多项式。

## 第 13 单元 文件管理

### 结构：

- 13.1 简介
- 目标
- 13.2 定义和打开文件
- 13.3 关闭文件
- 13.4 文件的输入/输出操作
- 预定义流
- 13.5 I/O 操作期间的错误处理
- 13.6 文件的随机访问
- 13.7 命令行参数
- 13.8 总结
- 13.9 终结问题
- 13.10 自我评估问题答案
- 13.11 终结问题答案
- 13.12 练习

## 13.1 简介

在几乎所有之前的单元中，到目前为止，我们一直在调用 **printf** 将格式化输出打印到“标准输出”（无论它在哪里）。我们还一直在调用 **getchar** 从“标准输入”读取单个字符，并调用 **putchar** 将单个字符写入标准输出。“标准输入”和“标准输出”是两个预定义的 I/O _流_，对我们隐式可用。在本单元中，你将学习如何通过打开我们自己的流（可能连接到数据文件）来控制输入和输出，我们可以从中读取并写入。

### 目标：

学习本单元后，你应该能够：

- 打开文件并控制输入和输出
- 连接到文件，并使用文件指针从文件读取和写入文件。
- 检查文件 I/O 操作期间的错误。
- 实现随机访问函数，以允许控制文件中的隐式读/写位置。
- 在使用命令行参数调用程序时，向程序提供参数。

## 13.2 定义和打开文件

我们将如何指定要访问特定数据文件？理论上，每次想要读取或写入文件时都可以提及文件名。但这种方法有很多缺点。相反，通常的方法（也是 C 标准库 stdio 采用的方法）是提及文件名

