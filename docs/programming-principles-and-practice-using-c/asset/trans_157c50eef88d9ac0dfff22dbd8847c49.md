

```
struct List {
    struct Link* first;
    struct Link* last;
};
```

```
struct Link { /* link for doubly-linked list */
    struct Link* pre;
    struct Link* suc;
};
```

以下是 List 的图形表示：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_1055_0.png)

我们的目的不是展示巧妙的表示技巧或巧妙的算法，因此这里没有那些内容。不过，请注意，这里没有提到 Links（即 List 的元素）所持有的任何数据。回顾所提供的函数，我们注意到我们正在做与定义一对抽象类 Link 和 List 非常相似的事情。Links 的数据将稍后提供。Link* 和 List* 有时被称为不透明类型的句柄；也就是说，将 Link* 和 List* 传递给我们的函数，使我们能够在不知道 Link 或 List 内部结构的情况下操作 List 的元素。

要实现我们的 List 函数，我们首先 #include 一些标准库头文件：

```
#include<stdlib.h>
#include<stdlib.h>
#include<assert.h>
```

C 没有命名空间，因此我们无需担心 using 声明或 using 指令。另一方面，我们或许应该担心我们占用了一些非常常见的短名称（Link、insert、init 等），因此这组函数不能在玩具程序之外作为“is”使用。

初始化很简单，但请注意 assert() 的用法：

```
void init(struct List* lst) /* initialize *p to the empty list */
{
    assert(lst);
    lst->first = lst->last = 0;
}
```

我们决定不处理运行时针对列表的错误指针的错误处理。通过使用 assert()，如果列表指针为空，我们只需给出一个（运行时）系统错误。该“系统错误”将给出失败的 assert() 的文件名和行号；assert() 是在 <assert.h> 中定义的宏，检查仅在调试期间启用。在没有异常的情况下，不容易知道如何处理错误指针。

create() 函数只是在自由存储区上创建一个 List。它有点像构造函数（init() 进行初始化）和 new（malloc() 进行分配）的组合：

```
struct List* create() /* make a new empty list */
{
    struct List* lst = (struct List*)malloc(sizeof(struct List*));
    init(lst);
    return lst;
}
```

clear() 函数假设所有 Links 都在自由存储区上创建，并对它们调用 free()：

```
void clear(struct List* lst) /* free all elements of lst */
{
    assert(lst);
    {
        struct Link* curr = lst->first;
        while(curr) {
            struct Link* next = curr->suc;
            free(curr);
            curr = next;
        }
    }
    lst->first = lst->last = 0;
}
```

请注意我们使用 Link 的 suc 成员进行遍历的方式。在对象被 free() 之后，我们不能安全地访问结构体对象的成员，因此我们引入变量 next 来在 free() 一个 Link 的同时保持我们在 List 中的位置。

如果我们没有将所有 Links 都分配在自由存储区上，最好不要调用 clear()，否则 clear() 会造成混乱。

destroy() 函数本质上是 create() 的反操作，即有点像析构函数和 delete 的组合：

```
void destroy(struct List* lst)    /* free all elements of lst; then free lst */
{
    assert(lst);
    clear(lst);
    free(lst);
}
```

请注意，我们没有为 Links 所代表的元素调用清理函数（析构函数）做任何准备。这种设计并不是对 C++ 技术或泛型的完全忠实模仿——它不可能，也可能不应该如此。

push_back() 函数——将 Link 添加为新的最后一个 Link——非常直接：

```
void push_back(struct List* lst, struct Link* p)    /* add p at end of lst */
{
    assert(lst);

    {
        struct Link* last = lst->last;
        if (last) {
            last->suc = p;        /* add p after last */
            p->pre = last;
        }
        else {
            lst->first = p;       /* p is the first element */
            p->pre = 0;
        }
        lst->last = p;            /* p is the new last element */
        p->suc = 0;
    }
}
```

然而，如果没有在草稿纸上画几个方框和箭头，我们绝不可能把它写对。请注意，我们“忘记”了考虑参数 p 为空的情况。传入 0 而不是指向 Link 的指针，这段代码会惨遭失败。这本身并不是坏代码，但它不是工业级代码。其目的是说明常见且有用的技术（在此例中，也说明一种常见的弱点/缺陷）。

erase() 函数可以这样写：

```
struct Link* erase(struct List* lst, struct Link* p)
/*
 remove p from lst;
 return a pointer to the link after p
 */
{
    assert(lst);
    if (p==0) return 0;    /* OK to erase(0) */

    if (p == lst->first) {
        if (p->suc) {
            lst->first = p->suc;    /* the successor becomes first */
            p->suc->pre = 0;
            return p->suc;
        }
        else {
            lst->first = lst->last = 0;   /* the list becomes empty */
            return 0;
        }
    }
    else if (p == lst->last) {
        if (p->pre) {
            lst->last = p->pre;   /* the predecessor becomes last */
            p->pre->suc = 0;
        }
        else {
            lst->first = lst->last = 0;   /* the list becomes empty */
            return 0;
        }
    }
    else {
        p->suc->pre = p->pre;
        p->pre->suc = p->suc;
        return p->suc;
    }
}
```

我们将其余函数留作练习，因为我们不需要它们来进行我们的（过于简单的）测试。然而，现在我们必须面对这种设计的核心谜团：列表元素中的数据在哪里？我们如何实现一个由 C 风格字符串表示的简单名称列表？请考虑：

```
struct Name {
    struct Link link;    /* the Link required by List operations */
    char* p;            /* the name string */
};
```

目前为止，一切都好，尽管如何使用那个 Link 成员仍是个谜；但由于我们知道 List 喜欢将其 Links 放在自由存储区上，因此我们编写一个在自由存储区上创建 Name 的函数：

```
struct Name* make_name(char* n)
{
    struct Name* p = (struct Name*)malloc(sizeof(struct Name));
    p->p = n;
    return p;
}
```

或者从图形上看：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_1059_0.png)

现在让我们使用它：

```
int main()
{
    struct List names;        /* make a list */
    struct List* curr;
    init(&names);

    /* make a few Names and add them to the list: */
    push_back(&names,(struct Link*)make_name("Norah"));
    push_back(&names,(struct Link*)make_name("Annemarie"));
    push_back(&names,(struct Link*)make_name("Kris"));

    /* remove the second name (with index 1): */
    erase(&names,advance(names.first,1));
    curr = names.first; /* write out all names */
    int count = 0;
    for (; curr!=0; curr=curr->suc) {
        count++;
        printf("element %d: %s\n", count, ((struct Name*)curr)->p);
    }
}
```

所以我们“作弊”了。我们使用强制类型转换将“Name”当作“Link”来处理。这样一来，用户就知道“库类型”Link 了。然而，“库”并不知道“应用程序类型”Name。这样允许吗？是的，允许：在 C（和 C++）中，你可以将指向结构体的指针视为指向其第一个元素的指针，反之亦然。显然，这个 List 示例原封不动也是 C++。

## 尝试一下

C++ 程序员与 C 程序员交谈时常见的一句口号是：“你能做的，我能做得更好！”因此，请用 C++ 重写这个侵入式 List 示例，展示如何在不使代码变慢或对象变大的前提下，使其更简短、更易于使用。

## 练习

- 1. 用 C 编写一个“Hello, World！”程序，编译并运行它。
- 2. 分别定义两个变量，保存“Hello”和“World！”：用空格将它们连接起来；并将它们输出为 Hello, World!。
- 3. 定义一个 C 函数，接受一个 char* 参数 p 和一个 int 参数 x，并按以下格式打印它们的值：p is “foo” and x is 7。用几组参数调用它。

## 复习

在以下问题中，假设我们所说的 C 是指 ISO 标准 C89。

- 1. C++ 是 C 的子集吗？
- 2. 谁发明了 C？
- 3. 举出一本备受推崇的 C 教材。
- 4. C 和 C++ 是在哪个组织中发明的？
- 5. 为什么 C++（几乎）与 C 兼容？
- 6. 为什么 C++ 只是几乎与 C 兼容？

