

```c
int rating;
} ;

int main(void)
{
    struct film movies[FMAX];
    int i = 0;
    int j;

    puts("Enter first movie title:");
    while (i < FMAX && gets(movies[i].title) != NULL && movies[i].title[0] != '\0')
    {
        puts("Enter your rating <0-10>:");
        scanf("%d", &movies[i++].rating);
        while (getchar() != '\n')
            continue;
        puts("Enter next movie title (empty line to stop):");
    }
    if (i == 0)
        printf("No data entered. ");
    else
        printf("Here is the movie list:\n");
    for (j = 0; j < i; j++)
        printf("Movie: %s Rating: %d\n", movies[j].title,
               movies[j].rating);
    printf("Bye!\n");
    return 0;
}
```

该程序创建一个结构体数组，并用用户输入的数据填充该数组。输入将持续进行，直到数组已满（FMAX 测试）、到达文件末尾（NULL 测试），或用户在行首按下回车键（'\0' 测试）。

这种表述存在一些问题。首先，该程序很可能会浪费大量空间，因为大多数电影的标题并不长达 40 个字符，但有些电影的标题确实很长。其次，许多人会觉得每年限制五部电影过于严格。当然，你可以提高这个限制，但什么值才是合适的？有些人一年会看 500 部电影，所以你可以将 FMAX 增加到 500，但这对某些人来说可能仍然太小，而对另一些人来说又可能浪费大量内存。此外，有些编译器会为自动存储类变量（如 movies）设置默认内存限制，如此大的数组可能会超过该值。你可以通过将数组设为静态数组或外部数组，或指示编译器使用更大的栈来解决这个问题，但这并未解决真正的问题。

这里的真正问题是数据表示过于不灵活。你必须在编译时做出一些本应在运行时做出的决定。这表明应切换到使用动态内存分配的数据表示。

你可以尝试如下做法：

```c
#define TSIZE 45 /* size of array to hold title */
struct film {
    char title[TSIZE];
    int rating;
};
...
int n, i;
```

```c
struct film *movies; /* pointer to a structure */
...
printf("Enter the maximum number of movies you'll enter:\n");
scanf("%d", &n);
movies = (struct film *)malloc(n * sizeof(struct film));
```

在这里，你可以像使用数组名一样使用指针 `movies`：`while (i < FMAX && gets(movies[i].title) != NULL && movies[i].title[0] != '\0')`

通过使用 `malloc()`，你可以将元素个数的确定推迟到程序运行时，因此如果只需要 20 个元素，程序无需分配 500 个元素。然而，这将提供正确条目数量的负担放在了用户身上。

## 自我评估问题

- 1. __________ 图像是指屏幕上的每个像素单独设置的图像。
- 2. 当对象所需的内存位置数量事先未知时，分配内存位置的最佳解决方案是使用 __________ 内存分配。

## 14.3 抽象数据类型

抽象数据类型（ADT）是一种以如下方式组织的数据类型：对象的规范和对象操作的规范与对象的表示及操作的实现相分离。

某些编程语言提供显式机制来支持规范与实现之间的区别。虽然 C 语言没有实现 ADT 的显式机制，但使用相同的概念来设计数据类型仍然是可能的，也是可取的。

ADT 的操作规范与操作实现有何不同？规范包括每个函数的名称、其参数的类型及其结果的类型。还应有对函数功能的描述，但不涉及内部表示或实现细节。这一要求非常重要，它意味着抽象数据类型与实现无关。此外，可以将数据类型的函数分为几个类别：

- 1) 创建者/构造函数：这些函数创建指定类型的新实例。
- 2) 转换器：这些函数也创建指定类型的实例，通常通过使用一个或多个其他实例。
- 3) 观察者/报告器：这些函数提供关于类型实例的信息，但不会更改该实例。

通常，ADT 定义将包含这三个类别中每个类别的至少一个函数。

## 14.4 作为抽象数据类型的栈

栈只是一个元素列表，允许在一端（称为栈顶）进行插入和删除。这意味着可以按元素插入栈的逆序从栈中删除元素。因此，栈数据结构表现出 LIFO（后进先出）属性。Push（压入）和 pop（弹出）分别是用于向栈中插入元素和从栈中删除元素的操作。图 14.1 显示了 push 和 pop 操作对栈的影响。

```
B C
A A A A A
Empty stack Push(A) Push(B) Pop() Push(C) Pop()

Indicates stack top position
```

## 图 14.1：栈操作

由于栈基本上是一个列表，它可以使用数组或链式表示来实现。

## 14.4.1 使用数组实现栈

当使用数组实现栈时，push 和 pop 操作通过数组可用的操作来实现。数组实现的局限性在于，栈无法根据要求动态增长和收缩。

## 程序 14.2：使用数组实现栈的完整 C 程序如下：

```c
#include <stdio.h>

#define MAX 10 /* The maximum size of the stack */
#include <stdlib.h>

void push(int stack[], int *top, int value)
{
    if (*top < MAX)
    {
        *top = *top + 1;
        stack[*top] = value;
    }
    else
    {
        printf("The stack is full cannot push a value\n");
        exit(0);
    }
}

void pop(int stack[], int *top, int *value)
{
    if (*top >= 0)
    {
        *value = stack[*top];
        *top = *top - 1;
    }
    else
    {
        printf("The stack is empty cannot pop a value\n");
        exit(0);
    }
}

void main()
{
    int stack[MAX];
    int top = -1;
    int n, value;
    do
    {
        do
        {
            printf("Enter the element to be pushed\n");
            scanf("%d", &value);
            push(stack, &top, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to pop an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            pop(stack, &top, &value);
            printf("The value popped is %d\n", value);
            printf("Enter 1 to pop an element\n");
            scanf("%d", &n);
        }

        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

## 14.4.2 使用链式表示实现栈

最初列表为空，因此顶指针为 NULL。push 函数将现有列表的指针作为第一个参数，将要压入的数据值作为第二个参数，使用该数据值创建一个新节点，并将其添加到现有列表的顶部。pop 函数将现有列表的指针作为第一个参数，将用于返回弹出值的数据对象的指针作为第二个参数。因此，它检索顶指针所指向节点的值，将顶指针移至下一个节点，并销毁原顶指针所指向的节点。

如果使用此策略创建包含四个数据值（10、20、30 和 40）的栈，则栈将如图 14.2 所示创建。最初 top=NULL。

![](img/c7b2cbb2f955507c006f5e692cf7124e_336_0.png)

图 14.2：链式栈

## 程序 14.3：使用链表实现栈的完整 C 程序如下

```c
#include <stdio.h>
struct node
{
    int data;
    struct node *link;
};
struct node *push(struct node *p, int value)
{
    struct node *temp;
    temp = (struct node *)malloc(sizeof(struct node));
    /* creates new node
    using data value
    passed as parameter */
    if (temp == NULL)
    {
        printf("No Memory available Error\n");
        exit(0);
    }
    temp->data = value;
    temp->link = p;
    p = temp;
    return (p);
}
```

