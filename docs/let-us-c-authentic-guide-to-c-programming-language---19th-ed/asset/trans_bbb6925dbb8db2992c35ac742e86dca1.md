

## 数组初始化

请看下面的数组声明：

```
int num[6] = {2, 4, 12, 45, 5, 5};
int n[] = {2, 4, 12, 45, 5};
float press[] = {12.3, 34.2, -23.4, -11.3};
long int gdp[10];
```

这表明数组可以在声明时进行初始化。这样做时，提及数组的维度是可选的，如上面的数组 n[] 和 press[] 所示。另外，请注意数组 gdp[] 具有自动存储类且未初始化，因此包含垃圾值。如果将其声明为静态数组，则其所有元素都将设置为 0。

## 内存中的数组元素

请考虑以下数组声明：

```
int arr[8];
```

这将在内存中为数组预留 32 字节，每个整数 4 字节，共 8 个整数。其中的值将是垃圾值。数组元素将占据相邻的内存位置，如图 13.1 所示。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_234_0.png)

图 13.1 内存中数组的布局。

## 边界检查

请考虑以下程序：

```
#include <stdio.h>
int main()
{
    int num[40], i;
    for (i = 0; i <= 99; i++)
        num[i] = i;
    return 0;
}
```

我们为 num[] 预留了 40 个槽位，而我们却试图向其中填充 100 个值。当 i 的值超过 39 时，这些值将简单地放置在数组外部的位置。如果这些位置包含垃圾数据，则不会有任何损失。但如果它们包含有用数据，则会被覆盖，导致不可预测的结果。在某些情况下，计算机可能会直接死机。

问题在于不会有错误消息警告我们超出了数组大小。因此，确保不超出数组大小完全是程序员的麻烦事，而不是编译器的责任。

## 将数组元素传递给函数

数组元素可以按值或按引用传递给函数。下面演示了这两种调用。

```
/* Demonstration of call by value & call by reference */
/* include <stdio.h> */
void display1(int *);
void display2(int *);
int main()
{
    int i;
    int marks[] = {55, 65, 75, 56, 78, 78, 90};
    for (i = 0; i <= 6; i++)
        display1(marks[i]);
    for (i = 0; i <= 6; i++)
        display2(&marks[i]);
    return 0;
}
void display1(int m)
{
    printf("%d ", m);
}
void display2(int *n)
{
    printf("%d ", *n);
}
```

以下是输出。

```
55 65 75 56 78 78 90
```

这里，向 display1() 传递的是数组元素的值，而向 display2() 传递的是数组元素的地址。由于一次只传递一个元素或其地址，它们分别被收集在整型变量 m 或整型指针 n 中。由于 n 包含数组元素的地址，要打印出数组元素，我们使用“地址处的值”运算符 (*)。

## 指针与数组

为了了解指针与数组有何关系，让我们先学习一些指针运算。请考虑以下示例：

```
#include <stdio.h>
int main()
{
    int i = 3, *x;
    float j = 1.5, *y;
    char k = 'c', *z;
    printf("Value of i = %d\n", i);
    printf("Value of j = %f\n", j);
    printf("Value of k = %c\n", k);
    x = &i; y = &j; z = &k;
    printf("Original address in x = %u\n", x);
    printf("Original address in y = %u\n", y);
    printf("Original address in z = %u\n", z);
    x++; y++; z++;
    printf("New address in x = %u\n", x);
    printf("New address in y = %u\n", y);
    printf("New address in z = %u\n", z);
    return 0;
}
```

以下是程序的输出。

```
Value of i = 3
Value of j = 1.500000
Value of k = c
Original address in x = 65524
Original address in y = 65520
Original address in z = 65519
New address in x = 65528
New address in y = 65524
New address in z = 65520
```

观察输出的最后三行。65528 是 x 中原始地址加 4，65524 是 y 中原始地址加 4，65520 是 z 中原始地址加 1。之所以这样，是因为每次指针递增时，它都会指向其类型的紧邻下一个位置。因此，当整型指针 x 递增时，它指向当前位置之后四个位置的地址，因为 int 始终为 4 字节长（在 TC/TCC++ 中，由于 int 为 2 字节长，x 中的新地址将是 65526）。同样，y 指向当前位置之后四个位置的地址，z 指向当前位置之后一个位置的地址。这是一个非常重要的结果，在将整个数组传递给函数时可以有效地使用它。

指针既可以递增，也可以递减，以指向早期位置。因此，可以对指针执行以下操作：

- (a) 将数字加到指针上。
- (b) 从指针中减去一个数字。
- (c) 一个指针减去另一个指针。
- (d) 比较两个指针变量。

下面给出的程序演示了这些操作。

```
#include <stdio.h>
int main()
{
    int arr[] = {10, 20, 30, 45, 67, 56, 74};
    int i = 4, *j, *k, *x, *y;
    j = &i;
    j = j + 9; /* pointer plus number */
    k = &i;
    k = k - 3; /* pointer minus number */
    x = &arr[1];
    y = &arr[5];
    printf("%d\n", y - x);
    j = &arr[4];
    k = (arr + 4);
    if (j == k)
        printf("The two pointers point to the same location\n");
    else
        printf("The two pointers point to different locations\n");
    return 0;
}
```

我们已经熟悉将数字加到指针上或从指针中减去数字的操作。这引出了第三个操作——指针相减。

x 和 y 已被声明为整型指针，分别保存数组第一个和第五个元素的地址。假设数组从位置 65502 开始，那么 arr[1] 和 arr[5] 将分别位于位置 65506 和 65522，因为数组中的每个整数在内存中占用 4 字节。表达式 y - x 将打印值 4，因为 y 和 x 指向相隔 4 个整数的位置。

只要两个变量指向相同数据类型的对象，就可以比较指针变量。当两个指针变量都指向同一数组的元素时，这种比较很有用。比较可以测试相等或不等。此外，指针变量可以与零（通常表示为 NULL）进行比较。

除了上述 4 个操作外，不要尝试对指针进行任何其他操作……它们永远不会奏效。

## 使用指针访问数组元素

我们上面学到了以下两个事实：

- (a) 数组元素始终存储在连续的内存位置中。
- (b) 指针递增时始终指向其类型的下一个位置。

现在让我们将这两个事实相关联，并使用指针访问数组元素。

```
#include <stdio.h>
int main()
{
    int num[] = {24, 34, 12, 44, 56, 17};
    int i, *ptr;
    ptr = &num[0]; /* assign address of zeroth element */
    for (i = 0; i <= 5; i++)
    {
        printf("address = %u element = %d\n", ptr, *ptr);
        ptr++; /* increment pointer to point to next integer */
    }
    return 0;
}
```

该程序的输出将是：

```
address = 65512 element = 24
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

要理解此输出，让我们先看看数组元素在内存中的排列方式。如图 13.2 所示。

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_239_0.png)

图 13.2 内存中的数组元素。

在程序中，首先，我们使用以下语句将数组的基地址（第 0 个元素的地址）收集到变量 ptr 中：

```
ptr = &num[0]; /* assigns address 65512 to j */
```

第一次循环时，ptr 包含地址 65512，该地址处的值为 24。这些值使用以下语句打印：

```
printf("address = %u element = %d\n", ptr, *ptr);
```

递增 ptr 后，它指向其类型的下一个内存位置（即位置 65516）。但位置 65516 包含数组的第二个元素，因此当第二次执行 printf() 时，它会打印出数组的第二个元素及其地址（即 34 和 65516）……依此类推，直到数组的最后一个元素。

现在我们知道了如何使用下标和指针访问数组元素。显然，一个问题出现了：什么时候应该使用哪种方法？通过指针访问数组元素更快

