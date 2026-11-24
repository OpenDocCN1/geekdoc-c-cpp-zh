

## 图 10.4 链式结构。

假定变量 `n3` 也被定义为 `struct entry` 类型，你可以通过以下语句添加另一个链接：

```
n2.next = &n3;
```

由此形成的链式条目链，更正式地称为 *链表*，如图 10.5 所示。程序 10.6 说明了这个链表。

![](img/53cbcce157d8fbfeb3d05bfec667ca97_290_0.png)

## 图 10.5 链表。

## 程序 10.6 使用链表

单击此处查看代码图像

```
// Function to use linked lists

#include <stdio.h>

int main (void)
{
    struct entry
    {
        int             value;
        struct entry    *next;
    };
    struct entry n1, n2, n3;
    int i;

    n1.value = 100;
    n2.value = 200;
    n3.value = 300;

    n1.next = &n2;
    n2.next = &n3;

    i = n1.next->value;
    printf ( "%i ", i );

    printf ( "%i\n", n2.next->value );

    return 0;
}
```

## 程序 10.6 输出

200 300

结构体 n1、n2 和 n3 被定义为 struct entry 类型，该类型包含一个名为 value 的整数成员和一个指向名为 next 的 entry 结构体的指针。程序随后将值 100、200 和 300 分别赋给 n1、n2 和 n3 的 value 成员。

程序中的接下来两条语句

```
n1.next = &n2;
n2.next = &n3;
```

构建链表，其中 n1 的 next 成员指向 n2，n2 的 next 成员指向 n3。

执行语句

```
i = n1.next->value;
```

按如下方式进行：n1.next 所指向的 entry 结构体的 value 成员被访问并赋给整数变量 i。因为你已将 n1.next 设置为指向 n2，所以该语句访问的是 n2 的 value 成员。因此，该语句的净结果是将 200 赋给 i，这一点由程序中随后的 printf 调用所验证。你可能希望验证，应使用的表达式是 n1.next->value 而不是 n1.next.value，因为 n1.next 字段包含指向结构体的指针，而非结构体本身。这一区别很重要，如果不完全理解，可能会迅速导致编程错误。

在 C 语言中，结构体成员运算符 . 和结构体指针运算符 -> 具有相同的优先级。在像前面那样同时使用这两个运算符的表达式中，运算符按从左到右的顺序求值。因此，该表达式的求值方式为

```
i = (n1.next)->value;
```

这正是预期的结果。

程序 10.6 中第二个 printf() 调用显示 n2.next 所指向的 value 成员。因为你已将 n2.next 设置为指向 n3，所以程序显示 n3.value 的内容。

如前所述，链表的概念在编程中非常强大。链表大大简化了诸如从大型已排序项目列表中插入和删除元素等操作。

例如，如果 n1、n2 和 n3 如前面定义的那样，你可以通过将 n1 的 next 字段设置为指向 n2 所指向的任何内容，从而轻松地从列表中删除 n2：

```
n1.next = n2.next;
```

该语句的效果是将 n2.next 中包含的指针复制到 n1.next，并且，因为 n2.next 已设置为指向 n3，所以 n1.next 现在指向 n3。此外，因为 n1 不再指向 n2，你实际上已将其从列表中删除。图 10.6 描绘了执行前面语句后的这种情况。当然，你也可以通过以下语句直接将 n1 设置为指向 n3：

```
n1.next = &n3;
```

## 图 10.6 从链表中删除条目

![](img/53cbcce157d8fbfeb3d05bfec667ca97_293_0.png)

但后一种语句不够通用，因为你必须事先知道 n2 指向 n3。

向列表中插入元素同样简单直接。如果你想在列表中 n2 之后插入一个名为 n2_3 的 struct entry，你可以简单地将 n2_3.next 设置为指向 n2.next 所指向的任何内容，然后将 n2.next 设置为指向 n2_3。因此，语句序列

```
n2_3.next = n2.next;
n2.next = &n2_3;
```

将 n2_3 插入列表中，紧随条目 n2 之后。请注意，前面语句的顺序很重要，因为先执行第二条语句会在 n2.next 有机会被赋给 n2_3.next 之前覆盖存储在 n2.next 中的指针。插入的元素 n2_3 如图 10.7 所示。请注意，n2_3 未显示在 n1 和 n3 之间。这是为了强调 n2_3 可以位于内存中的任何位置，不必在物理上出现在 n1 之后且 n3 之前。这是使用链表方法存储信息的主要动机之一：列表中的条目不必像数组中的元素那样按顺序存储在内存中。

## 图 10.7 向链表中插入元素

![](img/53cbcce157d8fbfeb3d05bfec667ca97_294_0.png)

在开发一些用于处理链表的函数之前，还必须讨论两个问题。链表通常至少关联一个指向列表的指针。通常，会保留一个指向列表开头的指针。因此，对于你最初的三元素列表（由 n1、n2 和 n3 组成），你可以定义一个名为 list_pointer 的变量，并通过以下语句将其设置为指向列表的开头：

单击此处查看代码图像

```
struct entry *list_pointer = &n1;
```

假定 n1 已事先定义。指向列表的指针对于遍历列表中的条目很有用，如你不久将看到。

要讨论的第二个问题涉及拥有某种方式来识别列表末尾的想法。这是必需的，以便例如搜索列表的过程可以判断何时到达了列表中的最后一个元素。按照惯例，为此目的使用常量值 0，它被称为 *空指针*。你可以通过将此值存储在列表最后一个条目的指针字段中，使用空指针来标记列表的末尾。¹

1. 空指针不一定在内部表示为值 0。但是，编译器必须将常量 0 赋给指针视为赋予空指针。这也适用于将指针与常量 0 进行比较：编译器将其解释为测试指针是否为空。

在你的三元素列表中，你可以通过将空指针存储在 n3.next 中来标记其末尾：

```
n3.next = (struct entry *) 0;
```

你将在第 12 章“预处理器”中看到，如何使此赋值语句更易读。

类型转换运算符用于将常量 0 转换为适当的类型（“指向 struct entry 的指针”）。这不是必需的，但使语句更易读。

## 图 10.8 显示列表指针和终止空值的链表

![](img/53cbcce157d8fbfeb3d05bfec667ca97_295_0.png)

程序 10.7 包含了刚才描述的概念。该程序使用 while 循环遍历列表并显示列表中每个条目的 value 成员。

## 程序 10.7 遍历链表

单击此处查看代码图像

```
// Program to traverse a linked list

#include <stdio.h>
int main (void)
{
    struct entry
    {
        int             value;
        struct entry    *next;
    };

    struct entry    n1, n2, n3;
    struct entry    *list_pointer = &n1;

    n1.value = 100;
    n1.next  = &n2;

    n2.value = 200;
    n2.next  = &n3;

    n3.value = 300;
    n3.next  = (struct entry *) 0;   // Mark list end with null pointer

    while ( list_pointer != (struct entry *) 0 ) {
        printf ("%i\n", list_pointer->value);
        list_pointer = list_pointer->next;
    }

    return 0;
}
```

## 程序 10.7 输出

```
100
200
300
```

该程序定义了变量 n1、n2 和 n3 以及指针变量 list_pointer，该变量最初设置为指向 n1，即列表中的第一个条目。

