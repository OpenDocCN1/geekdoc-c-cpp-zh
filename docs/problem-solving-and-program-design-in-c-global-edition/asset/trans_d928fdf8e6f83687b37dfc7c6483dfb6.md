

### 图 13.17 函数 print_list

```c
1. /*
2. * Displays the list pointed to by headp
3. */
4. void
5. print_list(list_node_t *headp)
6. {
7. if (headp == NULL) { /* simple case - an empty list */
8. printf("\n");
9. } else { /* recursive step - handles first element */
10. printf("%d", headp->digit); /* leaves rest to */
11. print_list(headp->restp); /* recursion */
12. }
13. }
```

函数调用语句
print_list(pi_fracp);
显示输出行
14159

我们选择链表来存储圆周率小数部分的十进制表示，因为这样可以保存比在 int 或 double 中表示的更多的该分数位数。

我们在第 9 章中观察到，涉及可变长度列表的问题非常适合采用递归解决方案，因此我们编写了一个递归的 print_list。该函数采用典型的递归方法：“如果列表中有内容，我很乐意处理第一个元素；但其他人（即函数的另一次调用）将不得不处理列表的其余部分。”

尾递归 作为函数最后一步执行的任何递归调用

图 13.18 比较了 print_list 的递归版本和迭代版本。我们在 print_list 中看到的这种递归被称为尾递归，因为递归调用作为函数的最后一步执行；如果它被执行的话。尾递归相对容易转换为迭代。专门为列表处理开发的语言的编译器甚至会自动进行此类转换。

让我们来看看迭代版本 for 循环的循环头。这个循环头使得遍历链表的每个元素，就像计数 for 循环处理数组的每个元素一样容易。

我们希望从检查链表的第一个节点开始，因此将循环控制指针变量 cur_nodep 初始化为 headp 的值。只要还有节点需要处理，我们就希望留在循环中，也就是说，只要 cur_nodep 不包含 NULL“列表末尾”指针。我们的循环控制更新实际上将我们带到列表的下一个节点。

### 图 13.18 递归和迭代列表打印的比较

```c
/* Displays the list pointed to by headp */
void
print_list(list_node_t *headp)
{
if (headp == NULL) /* simple case */
printf("\n");
else { /* recursive step */
printf("%d", headp->digit);
print_list(headp->restp);
}
}
{ list_node_t *cur_nodep;
for (cur_nodep = headp; /* start at
beginning */
cur_nodep != NULL; /* not at
end yet */
cur_nodep = cur_nodep->restp)
printf("%d", cur_nodep->digit);
printf("\n");
}
```

图 13.19 显示了 cur_nodep 在一次此类更新前后可能出现的情况。

### 获取输入列表

图 13.20 中的函数 get_list 从输入的一整数序列创建链表。输入哨兵值 -1 标志着数据的结束。该函数的递归算法将哨兵值识别为空数据列表并返回 NULL，在赋值给 ansp 时会自动转换为类型 list_node_t *。函数 get_list 将非哨兵数据项视为其正在创建的列表中的第一个值，因此它分配一个节点并将整数放在 digit 分量中。问题是，另一个分量 restp 应该指向从输入其余部分构建的链表。像所有好的递归算法一样，这个算法知道何时该请专家出马。它只是简单地信任，一个旨在从某些输入数据形成链表的函数会如广告所示完成其工作，并调用 get_list（即它自身）来找出应存储在 restp 中的指针值。

### 图 13.19 列表遍历列表控制变量的更新

![](img/e2e5ec857f54673e4aa2136a3f11f564_744_0.png)

### 图 13.20 递归函数 get_list

```c
#include <stdio.h> /* gives access to malloc */
#define SENT -1
/*
 * Forms a linked list of an input list of integers
 * terminated by SENT
 */
/* list_node_t */
get_list(void)
{
    int data;
    list_node_t *ansp;
    scanf("%d", &data);
    if (data == SENT) {
        ansp = NULL;
    } else {
        ansp = (list_node_t *)malloc(sizeof (list_node_t));
        ansp->digit = data;
        ansp->restp = get_list();
    }
    return (ansp);
}
```

图 13.21 显示了 get_list 的迭代版本。

### 在列表中搜索目标值

另一个常见操作是在列表中搜索目标值。列表搜索与数组搜索类似，我们必须按顺序检查列表元素，直到找到所寻找的值，或者在检查完所有列表元素后仍未成功。后者通过越过指针字段为 NULL 的列表节点来指示。

图 13.22 中的函数 search 返回指向包含目标值的第一个列表节点的指针。如果目标值缺失，search 返回 NULL 值。

### 避免跟随 NULL 指针

请仔细观察，search 的循环重复条件中测试的顺序至关重要。如果测试顺序颠倒且 cur_nodep 为 NULL，

```
cur_nodep->digit != target && cur_nodep != NULL
```

### 图 13.21 迭代函数 get_list

```c
/*
 * Forms a linked list of an input list of integers terminated by SENT
 */
list_node_t *
get_list(void)
{
    int data;
    list_node_t *ansp,
        *to_fillp, /* pointer to last node in list whose
                    restp component is unfilled */
        *newp;     /* pointer to newly allocated node */
    /* Builds first node, if there is one */
    scanf("%d", &data);
    if (data == SENT) {
        ansp = NULL;
    } else {
        ansp = (list_node_t *)malloc(sizeof (list_node_t));
        ansp->digit = data;
        to_fillp = ansp;
    }
    /* Continues building list by creating a node on each
       iteration and storing its pointer in the restp component of the
       node accessed through to_fillp */
    for (scanf("%d", &data);
         data != SENT;
         scanf("%d", &data)) {
        newp = (list_node_t *)malloc(sizeof (list_node_t));
        newp->digit = data;
        to_fillp->restp = newp;
        to_fillp = newp;
    }
    /* Stores NULL in final node's restp component */
    to_fillp->restp = NULL;
    return (ansp);
}
```

### 图 13.22 函数 search

```c
1. /*
2. * Searches a list for a specified target value. Returns a pointer to
3. * the first node containing target if found. Otherwise returns NULL.
4. */
5. list_node_t *
6. search(list_node_t *headp, /* input - pointer to head of list */
7. int target) /* input - value to search for */
8. {
9. list_node_t *cur_nodep; /* pointer to node currently being checked */
10.
11. for (cur_nodep = headp;
12. cur_nodep != NULL && cur_nodep->digit != target;
13. cur_nodep = cur_nodep->restp) {}
14.
15. return (cur_nodep);
16. }
```

我们的程序将尝试跟随 `NULL` 指针，这一操作通常会导致运行时错误。因为 C 语言总是对逻辑表达式进行短路求值，我们可以确定，在原始表达式中，如果发现 `cur_nodep` 为 `NULL`，则不会尝试跟随 `cur_nodep`。

### 第 13.4 节练习

### 自查

- 1. 跟踪包含三个数字 4、1 和 5 的列表中函数 `search` 的执行过程。显示 `for` 循环每次迭代更新后指针 `cur_nodep` 的值。针对目标值 5、2 和 4 执行此操作。

### 编程

- 1. 编写一个查找 `list_node_t` 节点列表长度的函数。

- 2. 编写函数 `search` 的递归版本。

## 13.5 使用链表表示栈

**栈** 一种列表数据结构，元素从同一端（即栈顶）插入和删除。

在第 7 章中，我们将 **栈** 数据结构实现为数组。我们在第 9 章中了解到，栈可以用于跟踪递归函数调用创建的多个参数和局部变量值。栈在编译器和操作系统等计算机系统软件中被广泛使用。

