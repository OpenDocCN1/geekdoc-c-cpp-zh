

```
(10) struct s1
{
 char *str ;
 struct s1 *next ;
 } ;
 main()
{
 static struct s1 arr[] = {
 {"Akhil", arr+1 },
 {"Nikhil", arr+2 },
 {"Anant", arr }
 };

 struct s1 *p[3] ;
 int i ;

 for ( i = 0 ; i <= 2 ; i++ )
 p[i] = arr[i].next ;

 printf ( "\n%s %s %s", p[0]->str, (*p)->str, (**p).str ) ;

 swap ( *p, arr ) ;

 printf ( "\n%s", p[0]->str ) ;
 printf ( "\n%s", (*p)->str ) ;
 printf ( "\n%s", (*p)->next->str ) ;

 swap ( p[0], p[0]->next ) ;

 printf ( "\n%s", p[0]->str ) ;
 printf ( "\n%s", (++p[0]).str ) ;
 printf ( "\n%s", ++(*(*p)->next).str ) ;
}
```

```
swap ( struct s1 *p1, struct s1 *p2 )
{
 char *temp ;

 temp = p1->str ;
 p1->str = p2->str ;
 p2->str = temp ;
}
```

## 输出

Nikhil Nikhil Nikhil
Akhil
Akhil
Anant
Anant
Akhil
nant

## 解释

到现在，你应该已经能够轻松处理结构体数组和指向结构体的指针数组的设置了。在 for 循环中，数组 p[] 被设置为地址 4004、4008 和 4000，如图 4.18 所示。

![](img/6577173eed0a4e69b21775a979fdd704_133_0.png)

- A0 表示存储 "Akhil" 的地址。
- A1 表示存储 "Nikhil" 的地址。
- A2 表示存储 "Anant" 的地址。

## 图 4.18

在第一个 printf() 中，p[0]->str 与 (4004->str) 相同。由于 4004 表示第一个结构体的基地址，str 对应地址 A1，即 "Nikhil" 的基地址。因此，这个 printf() 打印第一个字符串 "Nikhil"。

*p 是引用同一元素 p[0] 的另一种方式（如你所记得，p[i] 等于 *(p + i)）。因此，对应于 *p->str，"Nikhil" 再次被输出。

第三个表达式使用 **p，它等于 *(p[0])，即 *(4004)，也可以表示为 *(arr + 1)。但是表达式 *(arr + 1) 与 arr[1] 相同。因此，表达式 (**p).str 可以看作 arr[1].str。如图所示，arr[1].str 给出 A1，即字符串 "Nikhil" 的基地址。因此，"Nikhil" 通过 printf() 被打印出来。

此后，调用了函数 swap()，它以两个结构体的基地址作为参数，即 arr + 1（因为 *p 等于 arr + 1）和 arr。因此，在 swap() 中，p1 和 p2 已被声明为结构体指针。使用辅助指针 temp，交换了 (arr + 1)->str 和 arr->str 处的字符串。因此，"Akhil" 现在出现在原来 "Nikhil" 的位置，反之亦然。数组 arr[] 的当前内容现已更改为：

```
{
  {"Nikhil", arr + 1},
  {"Akhil", arr + 2},
  {"Anant", arr}
}
```

因此，"Akhil" 在接下来的两个 printf() 中出现。

让我们现在分析表达式 (*p)->next->str。*p->next 与 p[0]->next 相同。由于 p[0] 包含地址 4004，该项可以表示为 4004->next，其结果为地址 4008。接下来，4008->str 给出 A2，即 "Anant" 的基地址。因此，printf() 输出 "Anant"。

此后，swap() 再次被调用，参数为 p[0] 和 p[0]->next。这次 p[0] 包含地址 4004，而 p[0]->next 包含地址 4008。4004 和 4008 代表数组 arr[] 中第一个和第二个结构体的基地址。在函数 swap() 中，这两个结构体中的字符串被互换。因此，数组现在如下所示：

```
{
  {"Nikhil", arr + 1},
  {"Anant", arr + 2},
  {"Akhil", arr}
}
```

使用这个更改后的数组，让我们来看最后一组 printf()。其中第一个非常简单。p[0]->str，即 4004->str，根据数组的最新内容，结果为 "Anant"。

接下来是表达式 (*++p[0]).str。在括号中，p[0] 由 ++ 运算符递增。因此，p[0] 存储 (arr + 1)，现在包含 (arr + 2)。现在，*(arr + 2) 可以表示为 arr[2]。因此，printf() 打印 arr[2].str，其结果为 "Akhil"。

不被最后一个 printf() 参数的长度所迷惑，我们从括号内、箭头运算符左侧开始。*p，即 p[0]，在前一个 printf() 中已被递增，目前包含 (arr + 2)。由于 -> 运算符的优先级高于 ++，接下来会求值 (arr + 2)->next，其结果为地址 arr。现在 ++ 运算符开始工作，我们得到地址 arr + 1。

该表达式现在可以重写为 ++( *(arr + 1) ).str。由于 *(arr + 1) 与 arr[1] 相同，表达式简化为 ++arr[1].str。arr[1].str 给出 "Anant" 的起始地址。++ 运算符对其递增，以便到达 "Anant" 中第一个 'n' 的地址。由于这是提供给 printf() 的地址，字符串从 'n' 开始打印。这对应于最后的输出 "nant"。

```
(11) #include "alloc.h"
main()
{
struct node
{
int data ;
struct node *link ;
};
struct node *p, *q ;
p = malloc ( sizeof ( struct node ) ) ;
q = malloc ( sizeof ( struct node ) ) ;
printf ( "\n%d %d", sizeof ( p ), sizeof ( q ) ) ;
}
```

## 输出

2 2

## 解释

p 和 q 已被声明为 struct node 类型的结构体指针。在下一条语句中，我们遇到了 malloc()，它是一个标准库函数。它根据其参数指定的数量保留内存位置。与在声明时指定固定字节数的数组不同，malloc() 可以接受变量作为参数，从而允许分配内存大小的灵活性。

struct node 为 data 占用两个字节，为 link 占用两个字节，因此 struct node 的大小为 4。因此，在调用 malloc() 时，传递的参数是 4。每次，malloc() 在内存中保留 4 个字节。这些字节始终位于连续的内存位置。成功保留字节后，malloc() 返回这 4 个字节的基地址。第一次调用 malloc() 返回的基地址存储在 p 中，第二次调用返回的基地址存储在 q 中。由于 p 和 q 都是 2 字节地址，sizeof ( p ) 和 sizeof ( q ) 的结果是输出 2 和 2。

```
(12) #include "alloc.h"
main()
{
struct node
{
int data ;
struct node *link ;
};
struct node *p, *q ;
p = malloc ( sizeof ( struct node ) ) ;
q = malloc ( sizeof ( struct node ) ) ;
p->data = 30 ;
p->link = q ;
q->data = 40 ;
q->link = NULL ;
printf ( "\n%d ", p->data ) ;
p = p->link ;
printf ( "%d", p->data ) ;
}
```

## 输出

30 40

## 解释

p 和 q 返回由两个 malloc() 为 struct node 类型结构体分配的两个内存槽的起始地址。当我们说 p->data 时，我们指的是从 p 中的地址开始的前两个字节，其中赋值为 30。在 p->link 中存储的是 q 中的地址，即第二个 malloc() 分配的内存区域的基地址。在从 q 中包含的地址开始的结构体中，存储了 40 和 NULL。NULL 在文件 'alloc.h' 中定义为 0。打印 p->data 时，我们发现那里存储的是 30。现在我们将 p 的内容更改为 p->link，因此 p 现在等于 q。因此 p->data 现在求值为 40，再次打印时我们得到 40。

本问题中数据类型的排列符合流行的 '链表' 数据结构。这种排列在图 4.19 中显示，其中箭头表示指向下一个节点的指针。

![](img/6577173eed0a4e69b21775a979fdd704_135_0.png)

## 图 4.19

```
(13) #include "alloc.h"
main( )
{
    struct node
    {
        struct node *previous ;
        int data ;
        struct node *next ;
    };
    struct node *p, *q ;
    p = malloc ( sizeof ( struct node ) ) ;
    q = malloc ( sizeof ( struct node ) ) ;
    p->data = 75 ;
    q->data = 90 ;
    p->previous = NULL ;
    p->next = q ;
    q->previous = p ;
    q->next = NULL ;

while ( p != NULL )
{
   printf ( "%d", p->data ) ;
   p = p->next ;
}
}
```

## 输出

75
90

## 解释

该结构由一个整型 data 和两个结构体指针 previous 和 next 组成。malloc() 分配从地址 4002 和 5002 开始的 2 个内存块，如图 4.20 所示。整个排列可以看作是 2 个结构体的链。如变量名所示，p 的 previous 被赋值为 NULL，表示 p 处的结构体之前没有结构体。p 的 next 存储 q 处结构体的地址。同样，q 的 previous 指向链中它之前的结构体，即位于 p 的结构体，q 的 next 被赋值为 NULL，表示 q 处的结构体之后没有更多结构体。这种排列就是所谓的 '双向链表'。

![](img/6577173eed0a4e69b21775a979fdd704_136_0.png)

## 图 4.20

while 循环体的执行取决于 p 不等于 NULL（即 0）的条件。由于 p 包含 4002，该条件第一次满足，因此 p->data（即 75）被输出。接下来，p 被赋值为 p->next，即 5002。这相当于移动 p，使其现在指向下一个节点。由于 p 现在包含 5002，循环中的条件再次满足，这次 printf() 打印出 90。在下一条语句中，p->next 被赋值给 p。但这次 p->next 包含 0（NULL），因此 p 被赋值为 0。while 中的条件现在失败，程序终止。

```
(14) #include "alloc.h"
main()
{
   struct node
   {
      int data ;
      struct node *next ;
```

