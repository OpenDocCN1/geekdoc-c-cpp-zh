

{
    return(stk->top == -1);
}

StackIsEmpty() 函数在栈为空时返回 1，其他所有情况返回 0。通过将栈顶索引值与 -1 进行比较。

```
int StackSize(Stack* stk)
{
    return(stk->top + 1);
}
```

StackSize() 函数返回栈中元素的数量。它只需返回 "top+1"。因为 top 指的是栈顶变量的数组索引，所以需要对其加一。

### 分析：

- 栈的使用者将创建一个栈局部变量。
- 然后对其进行初始化。
- 使用 push() 和 pop() 函数向栈中添加/删除变量。
- 使用 top() 函数调用读取栈顶元素。
- 使用 size() 函数调用查询栈的大小。
- 使用 isEmpty() 函数调用查询栈是否为空。

## 使用数组的栈（动态内存）

使用数组创建栈，但数组的内存需要从堆中获取，或者内存需要动态分配。

### 示例 8.2:

```
1. #include "stdio.h"
2. #include "stdlib.h"
3.
4. typedef struct stack{
5.     int top;
6.     int * data;
7.     int max;
8. }Stack;
9.
10. void StackInitialize(Stack* stk, int size)
11. {
12.     stk->data = (int*)malloc(size * sizeof(int));
13.     stk->top = -1;
14.     stk->max = size;
15. }
16.
17. int main()
18. {
19.     Stack s;
20.     StackInitialize(&s, 10);
21.     for (int i = 0; i < 20; i++)
22.         StackPush (&s, i);
23.     for (int i = 0; i < 20; i++)
24.         StackPop(&s);
25.     return 0;
26. }
```

### 分析：

第 1 行：第 4-8 行定义了栈结构，包含其“top”索引，以及一个名为 data 的指针，该指针将用于指向使用 malloc 在第 12 行分配的内存。我们在栈结构的 max 变量中跟踪数组的容量。

第 10 行：在 init() 函数中，我们传递栈指针和需要分配给栈的内存大小。

第 12 行：我们分配足够存储 "size" 个整数的内存。此外，此内存位置存储在栈结构的 data 字段中。max 设置为传递的栈的大小。

第 19-20 行：创建并初始化栈变量，栈被初始化为最多可容纳 10 个元素。

第 22 行：push 用于向栈中添加元素。

第 24 行：pop 用于读取并移除栈顶元素。

注意：所有其他函数，如 StackPush()、StackPop()、StackIsEmpty()、StackSize() 和 StackTop() 也适用于动态分配的栈数组。

## 使用数组的栈（动态容量实现）

在上述栈的动态数组实现中。使栈的容量可变，以便当其快要填满时，则将栈的容量加倍。

### 示例 8.3:

```
void StackPush(Stack* stk, int value)
{
    if(stk->top < stk->max - 1)
    {
        stk->top++;
        stk->data[stk->top] = value;
        printf("value push : %d \n", value);
    }
    else
    {
        stk->max = stk->max * 2;
        stk->data = (int*)realloc(stk->data, stk->max * sizeof(int));
        printf("stack size doubled");
        StackPush(stk, value);
    }
}
```

### 分析：

第 12 行：在此行中，我们将栈的 max 容量变量加倍。

第 13 行：在此行中，内存大小被重新分配为更大的值。realloc 函数用于增加或减少已分配内存的大小。栈上的所有数据都会被复制到新位置。

第 15 行：最后，递归调用 StackPush() 函数，将值推入容量增加后的栈中。

## 使用数组的栈（动态增减容量实现）

你还可以编写一个程序，当元素数量低于 max/2 时，可将动态数组的大小减半。

你不希望让栈的容量低于最初分配的大小。你可以在调用 init 时定义最小长度。

### 示例 8.4:

```
1. typedef struct stack{
2.     int top;
3.     int * data;
4.     int max;
5.     int min;
6. }Stack;
7.
8. void initStack(Stack* stk, int size)
9. {
10.     stk->data = (int*)malloc(size * sizeof(int));
11.     stk->top = -1;
12.     stk->max = size;
13.     stk->min = size;
14. }
15.
16. int StackPop (Stack* stk)
17. {
18.     if (stk->top >= 0)
19.     {
20.         int value = stk->data[stk->top];
21.         stk->top--;
22.         if (stk->top < (stk->max / 2) && stk->max > stk->min)
23.         {
24.             stk->max = stk->max / 2;
25.             stk->data = (int*)realloc(stk->data, stk->max * sizeof(int));
26.             printf("stack size halfed");
27.         }
28.         printf("value pop : %d \n", value);
29.         return value;
30.     }
31.     printf("stack empty\n");
32. }
33.
34. int main()
35. {
36. Stack s;
37. initStack(&s, 10);
38. for (int i = 0; i < 20; i++)
39. StackPush(&s, i);
40. for (int i = 0; i < 20; i++)
41. StackPop(&s);
42. return 0;
43. }
```

### 分析：

第 22 行：检查栈的大小是否低于容量的一半且大于最小大小。

第 23-25 行：将栈的容量除以 2，并重新分配内存以指向一半大小的内存。

## 使用链表的栈

### 示例 8.5:

```
1. #include<stdio.h>
2. #include<stdio.h>
3.
4. struct stackNode_t{
5.     int value;
6.     stackNode_t *next;
7. };
8. typedef stackNode_t* stackPtr;
9. #define ERROR_VALUE -99999
```

```
1. void StackPush(stackPtr* dPtrHead, int value)
2. {
3.     stackPtr tempNode=(stackPtr)malloc(sizeof(stackNode_t));
4.     if(!tempNode)
5.     {
6.         printf("memory shortage unable to push");
7.         return;
8.     }
9.     tempNode->value=value;
10.    tempNode->next=*dPtrHead;
11.    *dPtrHead=tempNode;
12. }
```

### 分析：

使用链表实现的栈，简单来说就是在链表头部进行插入和删除操作。

在 StackPush() 函数中，为一个节点创建内存。然后将值存储到该节点中。最后，将节点插入到列表的开头。

### PopNode

实现 popNode 函数，该函数将返回栈的第一个节点指针

### 示例 8.6:

```
1. stackPtr popNode(stackPtr* dPtrHead) //free the returned node yourself
2. {
3.     stackPtr deleteMe;
4.     if(*dPtrHead)
5.     {
6.         deleteMe=*dPtrHead;
7.         *dPtrHead=deleteMe->next;
8.         return deleteMe;
9.     }
10.    else
11.    {
12.        printf("stack empty \n");
13.        return NULL;
14.    }
15. }
```

### 分析：

第 1-15 行：popNode() 函数将获取列表的第一个元素，并将其指针返回给调用者。该函数的调用者将负责释放内存。

第 13 行：如果栈为空，将返回 NULL。

### Pop

### 示例 8.7: 实现 pop 函数，该函数将返回栈顶的值。

```
1. int pop(stackPtr* dPtrHead)//free the returned node yourself
2. {
3.     stackPtr deleteMe;
4.     int value;
5.     if(*dPtrHead)
6.     {
7.         deleteMe=*dPtrHead;
8.         *dPtrHead=deleteMe->next;
9.         value = deleteMe->value;
10.         free(deleteMe);
11.         return value;
12.     }
13.     else
14.     {
15.         printf("stack empty \n");
16.         return ERROR_VALUE;
17.     }
18. }
```

### 分析：

第 1-18 行：在 pop() 函数中，列表的第一个元素由临时指针变量 "deleteMe" 指向。第一个节点的值存储到局部变量 "value" 中。列表的头部将指向下一个元素。然后使用 free() 释放 deleteMe 指向的内存，最后返回 value。

第 16 行：如果栈为空，将返回 ERROR_VALUE。

## 栈中的问题

### 平衡括号

示例 8.8：栈可用于检查程序中的平衡符号（如 { }、( )、[ ]）。闭合符号应与最近看到的开放符号匹配。示例：{() } 是合法的，{O({}}) 是合法的，但 {((} 和 {{}} 不是合法的

```
int isBalancedParenthesis (char* expn)
{
    Stack stk;
    StackInitialize(&stk);
    int i = 0;
    char ch;
    while ((ch = expn[i++]) != '\0')
    {
        switch (ch)
        {
        case '{':
        case '[':
        case '(':
            StackPush(&stk,ch);
            break;

        case '}':
            if (StackPop(&stk) != '{')
                return 0;
            break;

        case ']':
            if (StackPop(&stk) != '[')
                return 0;
            break;

        case ')':
```

