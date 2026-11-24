

## 请记住

- 使用 sizeof 运算符来确定链表的大小。
- 使用内存分配函数 malloc 和 calloc 时，测试 NULL 指针返回值。如果内存分配失败，打印适当的消息。
- 永远不要使用零大小调用内存分配函数。
- 当不再需要动态分配的内存时，释放它以避免任何可能的“内存泄漏”。
- 使用 free 函数释放未通过 malloc 或 calloc 动态分配的内存是错误的。
- 将无效指针与 free 一起使用可能会导致问题，有时甚至会导致系统崩溃。
- 在内存释放后使用指针是错误的。
- 将 malloc 或 calloc 的返回值赋给除指针以外的任何东西都是错误的。
- 在节点释放之前将指针设置为 NULL 是逻辑错误。该节点将永久丢失。
- 在没有结构标记的情况下声明自引用结构是错误的。
- 对使用 calloc 创建的数组的元素单独释放是错误的。
- 未将最后一个节点的链接字段设置为 null 是逻辑错误。

## 案例研究

### 1. 在有序列表中插入

将值插入有序链表当前位置的任务涉及两个操作：

- 1. 找到必须在其前插入新节点的节点。我们将此节点称为“键节点”。
- 2. 创建带有要插入值的新节点，并通过适当操作指针插入新节点。

为了说明插入过程，我们使用在示例 13.3 中讨论的 create 函数创建的有序链表。图 13.11 显示了一个完整程序，该程序使用排序后的输入数据创建列表，然后使用 insert 函数将给定值插入到正确位置。

### 程序

```c
#include <stdio.h>
#include <stdlib.h>
#define NULL 0
struct linked_list
{
    int number;
    struct linked_list *next;
};
typedef struct linked_list node;
main()
{
    int n;
    node *head;
    void create(node *p);
    void insert(node *p, int n);
    void print(node *p);
    head = (node *)malloc(sizeof(node));
    create(head);
    printf("\n");
    printf("Original list: ");
    print(head);
    printf("\n\n");
    printf("Input number to be inserted: ");
    scanf("%d", &n);
    head = insert(head,n);
    printf("\nNew list: ");
    print(head);
}
void create(node *list)
{
    printf("Input a number \n");
    printf("(type -999 at end): ");
    scanf("%d", &list->number);
    if(list->number == -999)
    {
        list->next = NULL;
    }
    else /* create next node */
    {
        list->next = (node *)malloc(sizeof(node));
        create(list->next);
        return;
    }
}
```

![](img/acff8e5ea467309778ced9af87769659_210_0.png)

![](img/acff8e5ea467309778ced9af87769659_210_1.png)

![](img/acff8e5ea467309778ced9af87769659_210_2.png)

### 2. 构建有序列表

图 13.11 中的程序可用于创建有序列表。可以通过使用 create 函数创建“单项”列表，然后使用 insert 函数逐个插入剩余项来实现。

图 13.12 显示了一个新程序，该程序将从给定数字列表构建有序列表。主函数使用列表中的第一个数字创建“基节点”，然后反复调用 insert_sort 函数来构建整个有序列表。它使用上面讨论的相同排序算法，但不使用任何哑节点。请注意，最后一项指向 NULL。

### 程序

```c
#include <stdio.h>
#include <stdlib.h>
#define NULL 0
struct linked_list
{
    int number;
    struct linked_list *next;
};
typedef struct linked_list node;
main()
{
    int n;
    node *head = NULL;
    void print(node *p);
    node *insert_sort(node *p, int n);
    printf("Input the list of numbers.\n");
    printf("At the end, type -999.\n");
    scanf("%d", &n);
    while (n != -999)
    {
        if(head == NULL) /* create 'base' node */
        {
            head = (node *)malloc(sizeof(node));
            head->number = n;
            head->next = NULL;
        }
        else /* insert next item */
        {
            head = insert_sort(head,n);
        }
        scanf("%d", &n);
    }
    printf("\n");
    print(head);
    printf("\n");
}

node *insert_sort(node *list, int x)
{
    node *p1, *p2, *p;
    p1 = NULL;
    p2 = list; /* p2 points to first node */
    for( ; p2->number < x ; p2 = p2->next)
    {
        p1 = p2;
        if(p2->next == NULL)
        {
            p2 = p2->next; /* p2 set to NULL */
            break; /* insert new node at end */
        }
    }

    /* key node found */
    p = (node *)malloc(sizeof(node)); /* space for new node */
    p->number = x; /* place value in the new node */
    p->next = p2; /* link new node to key node */
    if (p1 == NULL)
        list = p; /* new node becomes the first node */
    else
        p1->next = p; /* new node inserted after list node */
    return (list);
}

void print(node *list)
{
    if (list == NULL)
        printf("NULL");
    else
    {
        printf("%d-->",list->number);
        print(list->next);
    }
    return;
}
```

### 输出

```
Input the list of numbers.
At the end, type -999.
80 70 50 40 60 -999
40-->50-->60-->70-->80-->NULL
Input the list of numbers.
At the end, type -999.
40 70 50 60 80 -999
40-->50-->60-->70-->80-->NULL
```

图 13.12 从给定数字列表创建有序列表

## 复习问题

### 13.1 判断以下陈述是否正确

- (a) 动态分配的内存只能使用指针访问。
- (b) calloc 用于更改之前使用 malloc 分配的内存分配
- (c) 只需调用一次 free 即可释放使用 calloc 分配的整个数组
- (d) 当不再需要内存时，应释放它。
- (e) 为了确保释放，分配的内存应在程序结束前释放。
- (f) 链表中的链接字段始终指向后继节点。
- (g) 向链表添加节点的第一步是为下一个节点分配内存。

### 13.2 在以下陈述中填空

- (a) 函数 _______ 用于动态为数组分配内存。
- (b) A. 有序数据集合中下一个元素的位置，其中每个元素包含
- (c) 包含指向同一结构的成员字段的数据结构
- (d) 一种类型称为 __________ 结构。
- (e) 堆栈被称为链表中的最后一个逻辑节点。

### 13.3 什么是链表？它是如何表示的？

### 13.4 什么是动态内存分配？它如何帮助构建复杂程序？

### 13.5 函数 malloc 和 calloc 之间的主要区别是什么

### 13.6 查找以下内存管理语句中的错误（如果有）：

- a. *ptr = (int *)malloc(m, sizeof(int));
- b. table = (float *)calloc(100);
- c. node = free(ptr);

### 13.7 为什么链表被称为动态数据结构？与数组相比，使用链表有哪些优势？

### 13.8 链表优于数组？

### 13.8 描述不同类型的链表。

### 13.9 识别以下结构定义语句中的错误（如果有）：

```c
struct node
{
    char name[30];
    struct node *next;
};
typedef struct node node;
```

### 13.10 以下代码定义在头文件 list.h 中

```c
typedef struct
{
    char name[15];
    int age;
    float weight;
}DATA;
struct linked_list
{
    DATA person;
    struct linked_list *next;
};
typedef struct linked_list NODE;
typedef NODE *NDPTR;
```

说明如何使用此头文件编写程序。

### 13.11 以下代码实现了什么功能？

```c
int * p ;
p = malloc (sizeof (int) ) ;
* p = 100 ;
```

### 13.12 以下代码的作用是什么？

```c
float * p;
p = calloc (10, sizeof(float) ) ;
```

### 13.13 以下代码的输出是什么？

```c
int i ;
float f ;
f = i = ( 4, sizeof(int) ) ;
for ( i = 0 ; i < 4 ; ++ i )
printf( "%p\t", & i ) ;
for ( i = 0 ; i < 4 ; ++ i )
printf( "%d\n", ++ i ) ;
printf( "%d\n", -- i ) ;
```

### 13.14 以下代码打印什么？

```c
int * p ;
p = malloc ( sizeof ( int ) ) ;
* p = 100 ;
printf( "%d", * p ) ;
p = malloc ( sizeof ( int ) ) ;
* p = 111 ;
printf( "%d", * p ) ;
```

### 13.15 以下代码段的输出是什么？

```c
struct node
{
    int m ;
    struct node * next ;
} x, y, z, *p ;
x.m = 10 ;
y.m = 20 ;
z.m = 30 ;
x.next = &y ;
y.next = &z ;
z.next = NULL ;
p = x.next ;
while ( p != NULL )
{
    printf( "%d\n", p->m ) ;
    p = p->next ;
}
```

## 编程练习

### 13.1 在示例 13.3 中，我们以递归模式使用了 print() 函数。使用 for 循环中的迭代技术重写此函数。

### 13.2 编写一个菜单驱动程序，创建一个班级学生的链表并执行以下操作：

- a. 输出列表的内容。
- b. 编辑指定学生的详细信息。
- c. 统计年龄和体重超过指定值的学生人数。

使用复习问题 13.10 中定义的头文件。

### 13.3 编写递归和非递归函数来反转线性列表中的元素

比较它们的相对效率。

### 13.4 编写一个交互式程序，创建客户姓名及其电话号码的线性链表。程序应为菜单驱动，并包括添加新客户和删除现有客户的功能。

### 13.5 修改客户和删除现有客户。

### 13.6 开发一个程序，合并两个有序列表以生成第三个有序列表，该列表包含原始列表中每个元素的一个出现。

### 13.7 编写一个交互式程序，创建客户姓名及其电话号码的循环链表，以保持数据项的输入顺序。添加函数以对循环链表执行以下操作：

- a. 统计节点数量
- b. 输出内容
- c. 定位并输出给定节点的内容

### 13.8 编写一个程序来构建有序双向链表并输出指定节点的内容。

### 13.9 编写一个函数，以逆序遍历线性单向链表并逆序输出内容。

### 13.10 给定两个有序单向链表，编写一个函数将它们合并为第三个有序单向链表。

### 13.11 编写一个函数，以链表第一个节点的指针作为参数，并返回指向最后一个节点的指针。如果列表为空，则应返回 NULL。

### 13.12 编写一个函数，统计并返回链表中节点的总数。

### 13.13 编写一个函数，获取链表的指定节点并将其设为最后一个节点。

### 13.14 编写一个函数，计算并返回循环列表的长度。

### 13.15 编写函数以实现双向链表的以下任务：

- (a) 插入节点。
- (b) 删除节点。
- (c) 查找指定节点。

