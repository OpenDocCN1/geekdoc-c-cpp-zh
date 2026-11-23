

给定一个栈，如何在不使用任何其他数据结构的情况下反转栈中的元素。你也不能使用另一个栈。

时间复杂度和空间复杂度是错误的，两种情况都是O(n)。

提示：使用递归（系统栈）。当你进入栈时，在每次后续调用中从栈中弹出元素，直到栈为空。然后在递归返回时逐个将这些元素压入栈。元素将被反转。

### 示例 8.12:

```c
void reverseStack(Stack* stk)
{
    int data;
    if (StackIsEmpty(stk))
        return;
    data = StackPop(stk);
    reverseStack(stk);
    insertAtBottom(stk, data);
}
```

### 在底部插入

### 示例 8.13:

```c
void insertAtBottom(Stack* stk, int value)
{
    if (StackIsEmpty(stk))
        StackPush(stk, value);
    else
    {
        int temp = StackPop(stk);
        insertAtBottom(stk, value);
        StackPush(stk, temp);
    }
}
```

### 基于栈的深度优先搜索

在深度优先搜索中，我们沿着一条路径向下遍历直到遇到死胡同；然后通过弹出栈来回溯，以获取替代路径。

- 创建一个栈
- 创建一个起点
- 将起点压入栈
- 当（未找到要搜索的值且栈不为空时）
  - 弹出栈
  - 找到刚刚尝试过的那个点之后的所有可能点
  - 将这些点压入栈

### 使用队列实现栈

如何使用队列实现栈。分析栈操作的运行时间。

关于此请参见队列章节。

### 使用单个数组实现两个栈

示例 8.14：如何使用一个单一数组实现两个栈。

```c
#define MAX_SIZE 50
typedef struct stack {
    int top1;
    int top2;
    int data[MAX_SIZE];
}Stack;
```

```c
void StackInitialize(Stack* stk)
{
    stk->top1 = -1;
    stk->top2 = MAX_SIZE;
}
```

```c
void StackPush1 (Stack* stk, int data)
{
    if (stk->top1 < stk->top2 - 1)
    {
        stk->data[++stk->top1] = data;
    }
    else
    {
        printf ("Stack is Full!\n");
    }
}
```

```c
int StackPop1 (Stack* stk)
{
    if (stk->top1 >= 0)
    {
        int value = stk->data[stk->top1--];
        printf ("%d is being popped from Stack 1\n", value);
        return value;
    }
    else
    {
        printf ("Stack Empty! Cannot Pop\n");
    }
    return INT_MIN;
}
```

```c
void StackPush2 (Stack* stk, int data)
{
    if (stk->top1 < stk->top2 - 1)
    {
        stk->data[--stk->top2] = data;
    }
    else
    {
        printf ("Stack is Full!\n");
    }
}
```

```c
int StackPop2 (Stack* stk)
{
    if (stk->top2 < MAX_SIZE)
    {
        int value = stk->data[stk->top2++];
        printf ("%d is being popped from Stack 2\n", value);
        return value;
    }
    else
    {
        printf ("Stack Empty! Cannot Pop\n");
    }
    return INT_MIN;
}
```

分析：使用同一个数组来实现两个栈。第一个栈从数组的开头填充，第二个栈从数组的末尾填充。溢出和下溢条件需要仔细处理。

### 股票跨度问题

![](img/d30fe075b79bcfb1f5ef7440f98517d8_312_0.png)

### 方法 1:

```c
int* StockSpanRange(int arr[], int size)
{
    int *SR = (int*)malloc(size * sizeof(int));
    SR[0] = 1;

    for (int i = 1; i < size; i++)
    {
        SR[i] = 1;
        for (int j = i - 1; (j >= 0) && (arr[i] >= arr[j]); j--)
        {
            SR[i]++;
        }
    }

    return SR;
}
```

### 方法 2:

```c
int* StockSpanRange (int arr[], int size)
{
    Stack stk;
    int *SR = (int*)malloc(size * sizeof(int));
    StackInitialize(&stk);
    StackPush(&stk, 0);
    SR[0] = 1;

    for (int i = 1; i < size; i++)
    {
        while (!StackIsEmpty(&stk) && arr[StackTop(&stk)] <= arr[i])
        {
            StackPop(&stk);
        }
        SR[i] = (StackIsEmpty(&stk)) ? (i + 1) : (i - StackTop(&stk));
        StackPush(&stk, i);
    }

    return SR;
}
```

### 获取直方图中最大矩形面积

![](img/d30fe075b79bcfb1f5ef7440f98517d8_314_0.png)

### 方法 1

```c
int GetMaxArea(int arr[], int size)
{
    int maxArea = -1;
    int currArea;
    int minHeight = 0;
    for (int i = 1; i < size; i++)
    {
        minHeight = arr[i];
        for (int j = i - 1; j >= 0; j--)
        {
            if (minHeight > arr[j])
                minHeight = arr[j];
            currArea = minHeight * (i - j + 1);
            if (maxArea < currArea)
                maxArea = currArea;
        }
    }
    return maxArea;
}
```

### 方法 2：分治法

### 方法 3

```c
int GetMaxArea(int arr[], int size)
{
    Stack stk;
    StackInitialize(&stk);
    int maxArea = 0;
    int top;
    int topArea;
    int i = 0;
    while (i < size)
    {
        while ( (i < size) && (StackIsEmpty(&stk) ||
        arr[StackTop(&stk)] <= arr[i]) )
        {
            StackPush(&stk, i);
            i++;
        }
        while ( !StackIsEmpty(&stk) && ( i == size ||
        arr[StackTop(&stk)] > arr[i]) )
        {
            top = StackTop(&stk);
            StackPop(&stk);
            topArea = arr[top] * (StackIsEmpty(&stk) ? i : i - StackTop(&stk) - 1);
            if (maxArea < topArea)
                maxArea = topArea;
        }
    }
    return maxArea;
}
```

### 数组和链表实现栈的优缺点。

链表：列表实现每个项目使用1个指针的额外内存。没有大小限制。

数组：分配固定大小的空间，当栈几乎为空时，大量空间会被浪费，因为未被使用。最大大小在创建栈时确定。

### 栈的用途

- 递归也可以使用栈来实现。（代替系统栈）
- 函数调用是使用栈实现的。
- 当我们想要反转一个序列时，只需将所有内容压入栈中，然后从中弹出。
- 语法检查、括号匹配、中缀表达式转后缀表达式、后缀表达式求值等。

### 练习

练习 1：使用栈数据结构将十进制数转换为二进制数。

提示：将余数存入栈中，然后打印栈。

练习 2：将中缀表达式转换为前缀表达式。

提示：反转给定的表达式，应用中缀转后缀，然后再次反转表达式。

步骤 1. 反转中缀表达式。

5^E+D*)C^B+A(

步骤 2. 将每个 '(' 变为 ')'，每个 ')' 变为 '('

5^E+D*(C^B+A)

步骤 3. 将表达式转换为后缀形式。

步骤 4. 反转表达式。

++*+A^BCD^E5

练习 3：编写一个HTML开始标签和结束标签匹配程序。

提示：括号匹配。

练习 4：编写一个执行后缀到中缀转换的函数

练习 5：编写一个执行前缀到中缀转换的函数

练习 6：编写一个回文匹配函数，忽略英文字母和数字以外的字符。字符串 "Madam, I'm Adam." 应该返回 true。

## 第 9 章：队列

### 简介

队列是一种基本数据结构，它以先进先出（FIFO）的方式组织项目。首先插入队列的元素将是第一个被移除的。它也被称为“先到先服务”。

队列的现实生活类比是我们时不时都会参与的典型排队。

- 我们在火车票预订柜台排队等候。
- 我们在自助餐厅排队（从“盘子栈”中弹出一个盘子）。
- 当我们致电某个客户服务时，我们在队列中等待。

位于队列前端的元素是在队列中停留时间最长的元素。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_320_0.png)

计算机科学中也有队列的常见示例。我们从办公室向每层楼的一台打印机发送打印命令，打印任务排队在打印机队列中。首先发出的打印命令将在队列中的下一个命令之前打印。

除了打印队列，操作系统还使用不同的队列来控制进程调度。进程被添加到处理队列中，

