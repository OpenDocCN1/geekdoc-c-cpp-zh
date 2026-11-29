

## 编写双向链表

在这个第一个示例中，我创建了一个非常简单的双向链表。

```c
typedef struct listitem {
    struct listitem *next;      // pointer to next item
    struct listitem *prev;      // pointer to previous item
    int data;                   // some data
} LISTITEM;

typedef struct {
    struct listitem *first;     // pointer to first item
    struct listitem *last;      // pointer to last item
} LIST;

LIST list;                      // our list

int main() {
    LISTITEM *temp;

    list.first = (LISTITEM*)&list;
    list.last = (LISTITEM*)&list;

    for (int i = 0; i < 3; i++) {
        temp = (LISTITEM*)malloc(sizeof(LISTITEM));
        temp->data = i;
        temp->next = list.first;
        list.first = temp;
        temp->prev = (LISTITEM*)&list;
        temp->next->prev = temp;
    }

    temp = list.first;
    while (temp != (LISTITEM*)&list) {
        printf("forward list item: current is %p; next is %p; prev is %p; data is %d\n", temp, temp->next, temp->prev, temp->data);
        temp = temp->next;
    }

    temp = list.last;
    while (temp != (LISTITEM*)&list) {
        printf("backward list item: current is %p; next is %p; prev is %p; data is %d\n", temp, temp->next, temp->prev, temp->data);
        temp = temp->prev;
    }

    return 0;
}
```

### LISTITEM 结构体

我先定义一个结构体来保存一些数据——这里只是一个 int，但每个结构体中可以是任意类型的数据，包含多个数据字段：

```c
typedef struct listitem {
    int data;
} LISTITEM;
```

然后，我声明两个指向同一类型结构体的指针。这些指针是结构体自身的字段。一个（*next*）指向列表中的下一个结构体，另一个（*prev*）指向上一个结构体。于是这就是 LISTITEM 结构体的最终版本：

```c
typedef struct listitem {
    struct listitem *next;      // pointer to next item
    struct listitem *prev;      // pointer to previous item
    int data;                   // some data
} LISTITEM;
```

### LIST 结构体

我定义了另一个名为 LIST 的结构体，用来跟踪列表中的第一个和最后一个元素。LIST 结构体的两个指针被命名为 *first* 和 *last*。这两个指针让我们能够快速访问列表两端的元素：

```c
typedef struct {
    struct listitem *first;
    struct listitem *last;
} LIST;
```

在操作列表时，跟踪列表中的第一个元素和最后一个元素是常见的做法。你可以通过定义两个独立的指针变量——一个 *headpointer* 和一个 *tailpointer*——来指向第一个和最后一个元素。如果列表发生变化（在列表的开头或末尾添加或删除元素），那么这两个变量也会相应地更新。

与其使用两个互不相关的指针，更简洁的做法是把 *headpointer* 和 *tailpointer* 变量放进一个专门的“列表管理”结构体中。我这里就是这么做的。

我声明了两个变量，*temp* 和 *list*。

*temp* 是一个指向 LISTITEM 结构体的指针：

```c
LISTITEM *temp;
```

*list* 是一个 LIST 结构体——*不是*指向 LIST 结构体的指针：

```c
LIST list;
```

请记住，*list* 结构体是一个特殊的“独立”LIST 结构，用于跟踪列表的起始元素和结束元素。list 结构体*不是*列表本身的元素。列表元素由 *LISTITEM* 结构体定义，每个元素只“知道”“相邻于”它的那个元素（由 *next* 或 *prev* 指针指向）。

但 *list* 是由 *LIST* 结构体定义的。它知道列表的起点和终点（由 *first* 和 *last* 指针指向的元素）。如果你想保存关于列表的其他信息（例如它的大小），可以在 *LIST* 结构体中添加额外的字段。

这里我通过将 *first* 指针和 *last* 指针都设置为指向 *list* 结构体自身来初始化 *list* 结构体——也就是说，它们被赋值为 *list* 的地址：

```c
list.first = (LISTITEM*)&list;
list.last = (LISTITEM*)&list;
```

这就是我们现在的情形：一个包含 *first* 和 *last* 指针的 list 结构体，这两个指针都指向 *list* 结构体。

![](img/5da56a5669fd4a8f8500f652890826b3_92_0.png)

我本来可以决定把 *first* 和 *last* 指针设为 *NULL*，但我更愿意让它们指向某个有效的对象——这里就是包含这些指针本身的结构体。注意我把 *&list* 强制转换成了指向 *LISTITEM* 的指针：

```c
(LISTITEM*)&list;
```

这是因为 first 和 last 指针被定义为指向 listitem 的指针。然而，当这些指针不指向列表中的元素时，我故意让它们指向列表管理结构体，它是一个 LIST，而不是 LISTITEM。这是正确的，也正是我想要做的，但即便如此，编译器仍可能认为这是个错误。我需要这个强制转换来告诉编译器这确实是我的意图，这样它就不会显示错误或警告信息。

### 内存分配

当我声明一个指向结构体的*指针*（如 *temp*）时，我必须为它分配内存。但当我声明一个普通结构体（如 *list*）时则不需要。这是因为在程序编译和运行时，C 编译器知道普通结构体变量的确切大小和内存位置，因此可以为它分配足够的内存。而对于指向结构体的*指针*，新的结构体可以在程序执行过程中创建和删除。它们可能在运行时出现和消失，所以所需的内存是未知的，无法预先分配。

这个 *for* 循环创建了一些结构体。它为每个结构体分配内存并初始化 data 字段：

```c
for (int i = 0; i < 3; i++) {
    temp = (LISTITEM*)malloc(sizeof(LISTITEM));
    temp->data = i;
    temp->next = list.first;
    list.first = temp;
    temp->prev = (LISTITEM*)&list;
    temp->next->prev = temp;
}
```

看看它是如何处理指针的。即使只是初看一眼，你也能看出这比我们用来连接单链表元素的代码要复杂得多。

事实上，如果这是你第一次使用双向链表，你很可能需要盯着这段代码看，并运行它，也许还要使用调试器，之后才能开始理解这里发生了什么。

让我来帮你。稍后我会极其详细地逐行讲解这段代码。不过首先，让我解释一下创建双向链表时你必须解决的其中一个问题。

### 构建双向链表

构建双向链表比构建单链表要稍微棘手一些。当我创建*单*链表时，我只是不断在现有列表的前面添加结构体。

这是我的*单*链表……

![](img/5da56a5669fd4a8f8500f652890826b3_94_0.png)

现在我添加一个新结构体，并设置一个指针指向先前位于列表末尾的那个结构体。

![](img/5da56a5669fd4a8f8500f652890826b3_94_1.png)

但对于*双*链表，我需要指针指向*两个*方向——也就是说，既指向列表中的*前一个*元素，也指向*后一个*元素。

![](img/5da56a5669fd4a8f8500f652890826b3_94_2.png)

这就带来了一个有趣的问题。当我添加一个结构体时，我可以把它的指针设置为指向它某一侧的结构体——也就是先前添加的那个结构体。

![](img/5da56a5669fd4a8f8500f652890826b3_94_3.png)

但我无法设置指向另一侧结构体的指针——因为那个结构体还没有添加。

![](img/5da56a5669fd4a8f8500f652890826b3_94_4.png)

让我们看看该如何处理这个问题。

### 实现双向链表

现在让我们回到代码，走一遍创建前向链接和后向链接的过程。你可能想回头参考我前面展示的 *DoublyLinkedList* 示例程序的代码。更好的做法是，把代码存档中提供的代码加载到你的 C 编辑器或 IDE 中。

-   **list** ——“列表管理”结构体

如前所述，这个程序使用了一个 *list* 结构，它包含的指针将指向我列表中的第一个和最后一个元素。但 *list* 本身并不在列表中。它独立于列表之外，使用它的 *first* 和 *last* 指针指向列表两端的两个结构体。最初，*list* 的 *first* 和 *last* 指针无处可指——它们只是指回 *list* 结构体自身。

![](img/5da56a5669fd4a8f8500f652890826b3_95_0.png)

### 空列表？

*list* 结构体包含两个指针 *first* 和 *last*，它们用于指向双向链表开头和末尾的 *LISTITEM* 元素。当没有列表元素时，列表就是“空的”。即便如此，*first* 和 *last* 指针仍需要指向某处。在我的程序中，当列表为空时，我让这两个指针指向 *list* 结构体来表示这一点。

现在我创建这个列表：

```c
for (int i = 0; i < 3; i++) {
    temp = (LISTITEM*)malloc(sizeof(LISTITEM));
    temp->data = i;
    temp->next = list.first;
    list.first = temp;
    temp->prev = (LISTITEM*)&list;
    temp->next->prev = temp;
}
```

