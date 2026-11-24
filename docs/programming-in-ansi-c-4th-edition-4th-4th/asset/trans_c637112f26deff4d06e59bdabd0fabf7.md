

- 1. 从第一个节点开始。
- 2. 当还有有效节点可供打印时
  - (a) 打印当前项；并且
  - (b) 移动到下一个节点。

同样，函数 count 递归计算列表中的项目数量，并将项目总数返回给主函数。请注意，计数不包括哑节点中包含的项目 -999。

```c
#include <stdio.h>
#include <stdlib.h>
#define NULL 0
struct linked_list
{
    int number;
    struct linked_list *next;
};
typedef struct linked_list node; /* node type defined */
main()
{
    node *head;
    void create(node *p);
    int count(node *p);
    void print(node *p);
    head = (node *)malloc(sizeof(node));
    create(head);
    printf("\n");
    print(head);
    printf("\n");
    printf("Number of items = %d \n", count(head));
}
void create(node *list)
{
    printf("Input a number\n");
    printf("(type -999 at end): ");
    scanf("%d", &list->number); /* create current node */
    if(list->number == -999)
    {
        list->next = NULL;
    }
    else /*create next node */
    {
        list->next = (node *)malloc(sizeof(node));
        create(list->next); /* Recursion occurs */
    }
    return;
}
void print(node *list)
{
    if(list->next != NULL)
    {
        printf("%d-->",list->number); /* print current item */
        if(list->next->next != NULL)
        printf("%d", list->next->number);
        print(list->next); /* move to next item */
    }
    return;
}
int count(node *list)
{
    if(list->next == NULL)
    return (0);
    else
    return(1 + count(list->next));
}
```

输出
输入一个数字
(在末尾输入 -999)：60
输入一个数字
(在末尾输入 -999)：20
输入一个数字
(在末尾输入 -999)：10
输入一个数字
(在末尾输入 -999)：40
输入一个数字
(在末尾输入 -999)：30
输入一个数字
(在末尾输入 -999)：50
输入一个数字
(在末尾输入 -999)：-999
60 -->20 -->10 -->40 -->30 -->50 --> -999
项目数量 = 6

图 13.7 创建线性链表

## 13.12 插入项目

链表的一个优点是插入新节点相对容易。它只需重置两个指针（而不必像数组那样移动一系列数据）。

将新节点（例如 X）插入列表有三种情况：

- 1. 在列表前端插入。
- 2. 在列表中间插入。
- 3. 在列表末尾插入。

插入过程先于查找插入位置。查找涉及定位新项目将插入其后的节点。

插入的一般算法如下：

```
Begin
if the list is empty or
the new node comes before the head node then,
insert the new node as the head node,
else
if the new node comes after the last node, then,
insert the new node as the end node,
else
insert the new node in the body of the list.
End
```

### 将新项目放在链表开头的算法

- 1. 为新节点获取空间。
- 2. 将数据分配给新节点的项目字段。
- 3. 将新节点的 next 字段设置为指向列表的开头。
- 4. 将头指针更改为指向新节点。

### 在两个现有节点（例如 N1 和 N2）之间插入新节点 X 的算法

- 1. 为新节点 X 设置空间。
- 2. 将值分配给 X 的项目字段。
- 3. 将 X 的 next 字段设置为指向节点 N2。
- 4. 将 N1 的 next 字段设置为指向 X。

在列表末尾插入项目的算法与在中间插入的算法类似，只是新节点的 next 字段设置为 NULL（或者，如果存在哑节点或哨兵节点，则设置为指向该节点）。

### 示例 13.14 编写一个函数，在称为键节点的指定节点之前插入给定项目。

图 13.8 所示的函数 Insert 会请求要插入的项目以及"键节点"。如果插入发生在开头，则会为新节点创建内存空间，将新项目的值赋给它，并将指针 head 赋给下一个成员。指示新节点开头的指针 new 被赋给 head。请注意以下语句：

```
new->number = x;
new->next = head;
head = new;
```

```c
node *insert(node *head)
{
    node *find(node *, int a);
    node *new; /* pointer to new node */
    node *n1; /* pointer to node preceding key node */
    int key;
    int x; /* new item (number) to be inserted. */
    printf("Value of new item?");
    scanf("%d", &x);
    printf("Value of key item ? (type -999 if last)");
    scanf("%d", &key);
    if(head->number == key) /* new node is first */
    {
        new = (node *)malloc(sizeof(node));
        new->number = x;
        new->next = head;
        head = new;
    }
    else /* find key node and insert new node */
    {
        n1 = find(head, key); /* find key node */
        if(n1 == NULL)
        printf("key is not found \n");
        else /* insert new node */
        {
            new = (node *)malloc(sizeof(node));
            new->number = x;
            new->next = n1->next;
            n1->next = new;
        }
    }
    return(head);
}
```

```c
node *find(node *list, int key)
{
    if(list->next->number == key) /* key found */
    return(list);
    else
    if(list->next->next == NULL) /* end */
    return(NULL);
    else
    find(list->next, key);
}
```

图 13.8：向链表中插入项目的函数

但是，如果要在现有节点之后插入新项目，则我们递归使用该函数来定位"键节点"。新项目使用上面讨论的算法插入到键节点之前。这如下所示：

### 插入前

```c
new = (node *)malloc(sizeof(node));
new->number = x;
```

![](img/acff8e5ea467309778ced9af87769659_207_0.png)

### 插入后

```c
new->next = n1->next;
n1->next = new;
```

![](img/acff8e5ea467309778ced9af87769659_207_1.png)

## 13.13 删除项目

从列表中删除节点比插入更容易，因为只需更改一个指针值。同样，这里有三种情况。

- 1. 删除第一个项目。
- 2. 删除最后一个项目。
- 3. 删除列表中间两个节点之间的项目。

在第一种情况中，头指针被更改为指向列表中的第二个项目。在其他两种情况中，紧邻要删除项目的前一个项目的指针被更改为指向被删除项目之后的项目。删除的一般算法如下：

```
Begin
if the list is empty, then,
cannot be deleted
else
if node to be deleted is the first node, then,
make the head to point to the second node,
else
delete the node from the body of the list.
End
```

被删除节点的内存空间可以释放以供重用。与插入情况一样，删除过程也涉及查找要删除的项目。

### 示例 13.15 编写一个函数以删除指定节点。

图 13.9 给出了删除指定节点的函数。该函数首先检查指定项目是否属于第一个节点。如果是，则将指向第二个节点的指针暂时赋给指针变量 p，释放第一个节点占用的内存空间，并将第二个节点的位置赋给 head。因此，之前的第二个节点成为新列表的第一个节点。

如果要删除的项目不是第一个，则我们使用 find 函数来定位包含要删除项目的"键节点"的位置。借助临时指针变量交换指针，使前一个节点的指针指向键节点之后的节点。已删除的键节点的内存空间被释放。下图显示了键节点的相对位置。

![](img/acff8e5ea467309778ced9af87769659_207_2.png)

执行以下代码将删除键节点。

```c
p = n1->next->next;
free(n1->next);
n1->next = p;
```

![](img/acff8e5ea467309778ced9af87769659_208_0.png)

```c
node *delete(node *head)
{
    node *find(node *p, int a);
    int key;    /* item to be deleted */
    node *n1;    /* pointer to node preceding key node */
    node *p;    /* temporary pointer */
    printf("\n What is the item (number) to be deleted?");
    scanf("%d", &key);
    if(head->number == key)/* first node to be deleted */
    {
        p = head->next;    /* pointer to 2nd node in list */
        free(head);    /* release space of key node */
        head = p;    /* make head to point to list node */
    }
    else
    {
        n1 = find(head, key);
        if(n1 == NULL)
            printf("\n key not found \n");
        else    /* delete key node */
        {
            p = n1->next->next;    /* pointer to the node
                                      following the keynode */
            free(n1->next);    /* free key node */
            n1->next = p;    /* establish link */
        }
    }
    return(head);
}
/* USE FUNCTION find() HERE */
```

图 13.9 从链表中删除项目的函数

## 13.14 链表的应用

链表概念对于建模许多不同的抽象数据类型（如队列、栈和树）很有用。

如果将插入过程限制在列表的一端，将删除过程限制在另一端，那么我们就有了一个队列模型。也就是说，我们可以在后端插入项目，在前端删除项目（参见图 13.10a）。这遵循"先进先出"（FIFO）的原则。现实生活应用中有许多删除示例。

如果将删除过程限制在列表的一端，那么我们就建模了另一种称为栈的数据结构。栈也被称为压栈列表。栈的一个例子是忙碌高管的"收件托盘"，文件堆积在托盘中，每当高管有时间清理文件时，他会从顶部取走文件。也就是说，文件在顶部添加，从顶部移除（参见图 13.10b）。栈有时被称为"后进先出"（LIFO）结构。

列表、队列和栈本质上都是一维的。树代表二维链表。树在日常生活中经常遇到。一个例子是大公司的组织结构图。另一个例子是体育锦标赛图表。

![](img/acff8e5ea467309778ced9af87769659_208_1.png)

图 13.10 链表的应用

