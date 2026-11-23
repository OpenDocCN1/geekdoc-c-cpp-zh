

28. }

## 逆序复制链表

### 示例 7.51:

```
1. void copyListReversed(NodePtr head, NodePtr* ptrHead2)
2. {
3.     printf("copy list");
4.     NodePtr tempNode=NULL;
5.     NodePtr tempNode2=NULL;
6.     NodePtr const head2=head;
7.
8.     if(head)
9.     {
10.        tempNode2=(NodePtr)malloc(sizeof(Node));
11.        tempNode2->value=head->value;
12.        tempNode2->next=tempNode;
13.        tempNode2->prev=NULL;
14.        tempNode=tempNode2;
15.        head=head->next;
16.     }
17.
18.     while(head!=head2)
19.     {
20.        tempNode2=(NodePtr)malloc(sizeof(Node));
21.        tempNode2->value=head->value;
22.        tempNode2->next=tempNode;
23.        tempNode2->prev=NULL;
24.        tempNode=tempNode2;
25.        head=head->next;
26.     }
27.     *ptrHead2=tempNode;
28. }
```

分析：删除重复项与在循环链表中删除重复项相同。只需再调整一个 prev 指针。

## 复制链表

### 示例 7.52:

```
1. void copyList(NodePtr head, NodePtr* ptrHead2)
2. {
3. printf("copy list");
4. NodePtr headNode=NULL;
5. NodePtr tempNode=NULL;
6. NodePtr const tagHead=head;
7. NodePtr tailNode;
8.
9. if(head==NULL)
10. return;
11.
12. tailNode=headNode=(NodePtr)malloc(sizeof(Node));
13. headNode->value=head->value;
14. headNode->next=headNode;
15. headNode->prev=headNode;
16. head=head->next;
17.
18. while(head!=tagHead)
19. {
20. tempNode=(NodePtr)malloc(sizeof(Node));
21. tempNode->value=head->value;
22. tailNode->next=tempNode;
23. tempNode->prev=tailNode;
24. tempNode->next=headNode;
25. headNode->prev=tempNode;
26. head=head->next;
27. }
28. *ptrHead2=headNode;
29. }
```

分析：复制链表与在循环列表中复制链表类似。只需也调整 prev 指针。

**分析：** 复制链表与在循环列表中复制链表类似。只需也调整 prev 指针。

## 练习

- 1) 在链表起始处第 k 个位置插入一个元素。如果成功返回 1，如果链表不够长，则返回 -1。
  - 提示：取一个指针向前推进 K 步，然后插入节点。

- 2) 在链表末尾处第 k 个位置插入一个元素。如果成功返回 1，如果链表不够长，则返回 -1。
  - 提示：取一个指针向前推进 K 步，然后取另一个指针并同时推进两者，这样当第一个指针到达链表末尾时，就是需要插入节点的位置。

- 3) 假设链表中存在一个环，编写一个程序，如果该链表中存在环，则删除该环。

- 4) 在上述 SearchList 程序中，返回找到的相同值的实例数量，否则如果未找到值则返回 0。例如，如果传递的值是“4”。列表中的元素是 1,2,4,3 和 4。程序应返回 2。
  - 提示：在上述程序中，将 return 1 替换为递增一个计数器，然后在末尾返回计数器。

- 5) 给定两个链表的头指针，它们在某个点相遇，需要找到交点。但是，两个链表的末尾不是空指针，而是一个环。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_282_0.png)

- 6) 如果给定带有环的链表。计算链表中的节点数量。

- 7) 我们本应使用链表编写多项式加法的完整代码。

- 8) 给定两个链表。我们需要找出一个链表中的数据是否是另一个链表数据的逆序。不应使用额外空间，并且只遍历链表一次。

- 9) 在单链表中找到中间元素。说明你的解决方案的复杂度。
  - 提示：
    - 方法 1：查找链表的长度。然后查找中间元素并返回它。
    - 方法 2：使用两个指针，一个移动快，一个移动慢，确保正确处理边界情况。（偶数长度和奇数长度链表的情况。）

- 10) 以逆序打印列表。
  - 提示：使用递归。

## 第 8 章：栈

### 简介

栈是一种基本数据结构，它以后进先出（LIFO）的方式组织项目。栈中最后插入的元素将是第一个被移除的元素。

栈的现实生活类比是“热锅中的烤饼”、“一叠盘子”。想象用餐区有一叠盘子，每个人都拿走叠顶的盘子，从而为下一个人露出下一张盘子。

栈只允许访问栈顶元素。位于栈底的元素将在栈中停留最长时间。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_285_0.png)

计算机科学中也有栈的常见示例。函数调用栈是栈的一个很好的示例。函数 main() 调用函数 foo()，然后 foo() 调用 bar()。这些函数调用是使用栈实现的，首先 bar() 退出，然后 foo() 退出，最后 main() 退出。

当我们从一个网页导航到另一个网页时，网页的 URL 会保存在栈中，当前页面的 URL 在栈顶。如果我们点击后退按钮，那么每个 URL 条目会逐个弹出。

### 栈抽象数据类型

栈抽象数据类型定义为一种结构，它对添加到其中的元素遵循 LIFO 或后进先出原则。

栈应支持以下操作：

- 1. Push()：在栈顶添加一个元素
- 2. Pop()：从栈顶移除一个元素。
- 3. Top()：读取栈顶元素的值（不移除它）
- 4. isEmpty()：如果栈为空则返回 1
- 5. Size()：返回栈中的元素数量。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_286_0.png)

```
void push(int n);
```

将 n 添加到栈顶。

```
int pop();
```

移除栈顶元素并将其返回给调用函数。

栈可以使用数组或链表实现。

在数组情况下，有两种实现类型：

- 一种是数组大小固定，因此它是栈的容量。
- 另一种方法是可变大小数组，其中数组内存使用 malloc 分配，当数组填满时，大小使用 realloc 翻倍（当栈大小低于容量的一半时，容量再次使用 realloc 减少）。

在链表的情况下，元素数量没有限制。

当使用数组实现栈时，栈顶使用名为 top 的索引变量进行管理。

当使用链表实现栈时，push() 和 pop() 通过在链表头部插入和从链表头部移除来实现。

### 使用数组实现栈（宏）

使用固定长度数组实现栈。

### 示例 8.1:

```
#define MAX_WIDHT 50
typedef struct stack {
    int top;
    int data[MAX_WIDHT];
}Stack;
```

栈的容量由编译时常量 MAX_WIDHT 定义。定义了栈，它将包含用于存储数据的数组和用于指示栈中元素数量的索引。

```
void StackInitialize(Stack* stk)
{
    stk->top = -1;
}
```

栈中的元素数量由“top”索引控制，当栈初始化时，top 初始化为 -1。top 索引值为 -1 表示栈在开始时为空。

```
void StackPush(Stack* stk, int value)
{
    if (stk->top < MAX_WIDHT - 1)
    {
        stk->top++;
        stk->data[stk->top] = value;
        //printf("value push : %d \n", value);
    }
    else
    {
        printf("stack overflow\n");
    }
}
```

StackPush() 函数检查栈是否有足够空间存储另一个元素，然后将“top”增加 1。最后将数据存储在栈的“data”数组中。如果栈已满，则打印“stack overflow”消息，该值不会被添加到栈中并将被忽略。

```
int StackPop(Stack* stk)
{
    if (stk->top >= 0)
    {
        int value = stk->data[stk->top];
        stk->top--;
        //printf("value pop : %d \n", value);
        return value;
    }
    printf("stack empty\n");
    return 0;
}
```

StackPop() 函数的实现方式是，首先通过检查其 top 索引来检查栈中是否有元素。如果栈中有元素，则将最顶部的元素值存储在变量“value”中。top 索引减 1。最后返回该值。

```
int StackTop(Stack* stk)
{
    int value = stk->data[stk->top];
    return value;
}
```

StackTop() 函数返回存储在栈顶元素中的值（不移除它）

```
int StackIsEmpty(Stack* stk)
```

