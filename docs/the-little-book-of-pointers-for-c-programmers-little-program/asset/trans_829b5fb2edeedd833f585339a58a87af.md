

## 链表

链表完全不是这样。当我创建链表时，我不会预先分配一块固定大小的内存。相反，我逐个元素地分配内存。

如果我创建一个包含两个元素的列表，我就只分配刚好能容纳两个元素的内存。如果我现在想往列表里添加第三个元素，我会为这个新元素再分配一块内存，然后把这个元素添加到我的列表中。

由于我是在程序执行过程中的各个不同位置添加（也许还会删除）元素，我无法保证这些元素都会像数组那样存放在一块连续的内存中。事实上，极有可能它们在内存中的位置（也就是它们的地址）会像下面这样四处散落：

![](img/5da56a5669fd4a8f8500f652890826b3_83_0.png)

由于这些项目并不占用一整块连续的内存，我无法像使用指针算术或用方括号进行数组索引时那样，仅仅通过按固定字节数往前数来遍历内存。

## 链接列表中的元素

那么，我列表中的*元素 1*又是如何知道*元素 2*在哪里的呢？

它依靠一个指向*元素 2*的指针来实现。链表中的“链接”实际上是指向其他列表元素的指针。*元素 1*中的指针存储了*元素 2*的地址。因此，只要我知道*元素 1*在哪里，就可以用*元素 1*中的指针找到*元素 2*。在我的电子表格中，地址为*A1*的单元格表示一个结构体（*元素 1*），它包含整数数据 1 以及一个指向地址 B3 处的结构体（*元素 2*）的指针。

![](img/5da56a5669fd4a8f8500f652890826b3_84_0.png)

从*元素 2*出发，我可以再用一个指针找到*元素 3*，依此类推。内存中不连续的结构体类似于电子表格中不相邻的单元格。在电子表格中，我可以通过某个单元格的位置——也就是它的地址——来访问它（例如在公式中）。链表的工作方式差不多就是这样。在 C 语言中，一个结构体既可以包含一些*数据*，也可以包含一个*指针*，该指针给出列表中下一个结构体的地址。

![](img/5da56a5669fd4a8f8500f652890826b3_84_1.png)

## 单链表

“单链接”列表是指每个元素都只包含一个指针的列表，该指针的值是列表中另一个元素的地址（换句话说，就是指向该元素的“链接”）。下面是一个整数链表的例子。

### SingleLinkedList

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct listitem {
    struct listitem *next;      // pointer to next item
    int data;                   // some data
} LISTITEM;

int main() {
    LISTITEM *listhead, *temp;

    listhead = NULL;

    for (int i = 0; i < 3; i++) {
        temp = (LISTITEM*)malloc(sizeof(LISTITEM));
        temp->data = i;
        temp->next = listhead;
        listhead = temp;
    }

    temp = listhead;
    while (temp != NULL) {
        printf("list item: \n\tcurrent is %p\n\tnext is %p\n\tdata is %d\n",
               temp, temp->next, temp->data);
        temp = temp->next;
    }
    return 0;
}
```

如前所述（第 4 章），在使用现代 C 编译器时，malloc() 的类型转换是可选的——不过在较老的 C 编译器上它是必需的。我在这里使用 (LISTITEM*) 强制转换是为了让代码更清晰。顺便说一句，在 C++ 语言中，这个转换是必需的。

listitem 结构体有一个 data 字段——这里是一个简单的 int——以及一个 next 指针。next 指针指向与结构体本身相同类型的项，也就是 listitem。我的意图是创建一个结构体列表，每个结构体包含一个整数值和一个指向列表中下一个元素——即下一个结构体——的指针。我创建了两个指针变量，*listhead* 和 *temp*。一开始，我把 *listhead* 设为 NULL。为了帮助说明这里发生了什么，我要画一些图。第一张图极其简单，它只展示了 *listhead* 指针的值，也就是 NULL：

![](img/5da56a5669fd4a8f8500f652890826b3_86_0.png)

### LISTITEM 还是 listitem？

LISTITEM 结构体中定义的 next 指针被声明为指向 listitem 的指针，而不是指向 LISTITEM。这是因为大写的 LISTITEM 此时还没有被声明——它是在 typedef 的末尾才声明的。所以你不能像我在 main() 中声明那两个指针那样，直接用 LISTITEM 类型来声明 next。编译器*可能*允许你在 LISTITEM 前面加上 struct 关键字来声明 next，写成 `struct LISTITEM *next`——但从逻辑上讲，它应该被声明为 `struct listitem *next`，这也是我在这里的写法。

### 循环的第一轮

我执行这个 for 循环来创建并初始化三个 listitem 结构体，用 `malloc()` 为每一个分配正确大小的内存。我用 0 到 2 的整数初始化每个结构体的 data 字段。然后我把它的 next 指针设为指向 listhead 指针：

```c
for (int i = 0; i < 3; i++) {
    temp = (LISTITEM*)malloc(sizeof(LISTITEM));
    temp->data = i;
    temp->next = listhead;
    listhead = temp;
}
```

循环第一轮之后（此时 i 为 0），我的新指针 temp 指向一个 data 为 0 的结构体，其 next 指针指向值为 NULL 的 listhead 指针。于是我们得到：

![](img/5da56a5669fd4a8f8500f652890826b3_86_1.png)

循环中的最后一行代码把 **temp** 赋给 **listhead** 指针。所以现在 **listhead** 指向这个新结构体：

![](img/5da56a5669fd4a8f8500f652890826b3_87_0.png)

### 循环的下一轮

再经过一轮循环（此时 *i* 为 1）后，又创建了一个结构体，其 data 字段被赋值为 1。它的 next 指针再次指向 **listhead**。于是现在的情况是这样：

![](img/5da56a5669fd4a8f8500f652890826b3_87_1.png)

并且和之前一样，**listhead** 指针被更新为指向新创建的结构体：

```text
listhead = temp;
```

所以在 for 循环的第二轮结束时，情况是这样的：**listhead** 指针现在指向包含数据 1 的结构体，该结构体有一个 **next** 指针，指向包含数据 0 的结构体，而后者又有一个指向 **NULL** 的 **next** 指针。

![](img/5da56a5669fd4a8f8500f652890826b3_87_2.png)

### 依此类推

循环的第三轮重复同样的过程。于是最终我们得到类似这样的结果：

![](img/5da56a5669fd4a8f8500f652890826b3_88_0.png)

现在 listhead 指针指向我们最后添加的那个结构体，它的 data 字段是 2。它的 next 字段（一个指针）指向我们之前添加的结构体，后者的 data 字段是 1。而*这个*结构体的 next 指针又指向另一个 data 为 0 的结构体。*它*的 next 指针则指向 NULL，也就是列表的末尾。

当我运行程序时，我执行这个 while 循环来遍历整个列表：

```c
while (temp != NULL) {
    printf("list item: \n\tcurrent is %p\n\tnext is %p\n\tdata is %d\n",
           temp, temp->next, temp->data);
    temp = temp->next;
}
```

这会从我最后添加的项（位于链表头部）开始，一直回溯到我最初添加的第一个项。你可以看到，每个 next 指针都指向列表中前一个结构体的地址，直到到达列表末尾时 next 指向 NULL（也就是：00000000）：

```text
list item:
    current is 009C53F8
    next is 009C5A30
    data is 2
list item:
    current is 009C5A30
    next is 009C59F8
    data is 1
list item:
    current is 009C59F8
    next is 00000000
    data is 0
```

### 释放还是不释放？

在 *SingleLinkedList* 程序中，并没有尝试释放任何已分配的内存。在那些已分配的内存在整个程序生命周期内都一直使用中的程序里——也就是说，它始终被指针引用着——你往往不需要释放内存。

当你关闭程序时，任何已分配的内存都会被自动释放。至少在桌面操作系统上是如此。即便如此，我们确实需要知道如何显式地释放列表项占用的内存，我稍后会讲到这一点。

## 双向链表

单链表让你可以从一个元素移动到下一个元素，但这样一来，你立刻就失去了对前一个元素的追踪，因为没有指回它的链接。

![](img/5da56a5669fd4a8f8500f652890826b3_89_0.png)

有时能够在列表中双向移动会很有用。例如，设想你创建了一个列表来存放某种记录（结构体）——员工列表、图书馆藏书列表，或者游戏中的宝藏列表。

双向链表不仅有指向下一个元素的指针，还有指向前一个元素的指针。这使得在列表中向任一方向移动都同样容易。

![](img/5da56a5669fd4a8f8500f652890826b3_89_1.png)

因此，如果你想删除列表末尾的一些记录（举例来说），在双向链表中你可以很容易地从那一端往回逐个回溯记录，而不必像使用单链表时那样，不得不从列表开头一路找过去。

