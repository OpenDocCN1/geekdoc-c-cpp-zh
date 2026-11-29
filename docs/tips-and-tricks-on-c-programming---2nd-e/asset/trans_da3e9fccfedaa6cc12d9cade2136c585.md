

## P. 35. 你有一个包含数百万个随机正整数的无序数组，且无重复项。从该数组中找出两个整数，使它们的和为 50。

### 解答

```
void main()
{
    int a[50], b[100];
    int x, y, j;
    int n;
    printf("\nEnter the length of the array: ");
    scanf("%d", &n);
    printf("\nEnter the elements : ");
    for (x = 0; x < n; x++)
        scanf(" %d", &b[x]);
    y = 0;
    for (x = 0; x < n; x++)
        if (b[x] <= 50)
        {
            a[y++] = b[x];
        }
    n = y;
    for (x = 0; x < n - 1; x++)
        for (y = x + 1; y < n; y++)
            if (a[x] > a[y])
                a[x] ^= a[y] ^= a[x] ^= a[y];
    y = n - 1;
    for (x = 0; x < n && x < y;)
    {
        if (a[x] + a[y] == 50)
        {
            printf("\nThe two element are %d & %d", a[x], a[y]);
        }
        x++;
    }
    if (a[x] + a[y] < 50)
        x++;
    else
        y--;
}
```

### 解释
这个解决方案背后的秘诀不在于检查和为 50 的算法，更重要的是算法的高效性和速度。因此，我们首先所做的是，选出所有小于 50 的数字并将其存储在另一个数组中。这样做的原因是，所有数字都是正数，而两个数字之和必须为 50，那么这两个数字肯定都必须小于或等于 50。现在，我们的求和算法需要在一个大大缩减的数字列表上工作，因此效率提高了。现在，数字在第二个列表中被排序。排序所有数字后，我们设置了两个计数器——'x' 指向数组的起始索引，另一个 'y' 指向数组的最后索引。我们不断相加 x 和 y 元素，并检查结果是否等于 50。如果等于 50，则打印这两个数字；否则，如果小于 50，则增加 x，否则增加 y。

## P. 36. 编写一个程序，在不使用平方根库函数的情况下求出一个数的平方根。

### 解答

```
#include "stdio.h"
#include "math.h"
double sq_root(double n)
{
    return exp(log(n) / 2);
}
main()
{
    double number;
    printf("Enter a number");
    scanf("%lf", &number);
    printf("The Square Root of %.2lf is %.2lf", number, sq_root(number));
}
```

### 解释
我们没有使用 sqrt 函数，而是使用了 math.h 头文件中定义的两个库函数。其中一个函数是 log，另一个函数是 exp。表达式 exp(log(n)/2) 给出了一个数的平方根。

## P. 37. 编写一个程序，其输出为源代码。

### 解答

```
#include "stdio.h"
main()
{
    FILE *p;
    char ch;
    p = fopen("g63.c", "r");
    while ((ch = getc(p)) != -1)
    {
        putchar(ch);
    }
}
```

### 解释
在程序执行时打印其源代码有多种方法。一种简单的方法是直接读取同一文件中的文件（本示例中的 test.c），逐字读取其内容并在输出中显示。

## P. 38. 编写一个程序，从文件中读取 n 行。

### 解答

```
#include "stdio.h"
main()
{
    FILE *p;
    int f = 0, l = 0, n;
    int a[30] = {0, 0};
    long int sum = 0;
    char c;
    printf("Enter the value of n");
    scanf("%d", &n);
    p = fopen("a.txt", "r");
    if (!p)
    {
        printf("File Is not found\n");
        printf("Press any key to exit");
        getc(stdin);
        exit(1);
    }
    while ((c = getc(p)) != -1)
    {
        a[l]++;
        if ((l > n || l < f) && c == '\n')
        {
            a[l] += 1;
            sum += a[f];
            a[f] = 0;
            f++;
            l++;
        }
        else if (c == '\n')
        {
            a[l] += 1;
            l++;
        }
    }
    sum += a[f];
    printf("%ld\n", sum);
    fseek(p, sum, 0);
    while ((c = getc(p)) != -1)
    {
        printf("%c", c);
    }
}
```

### 解释
要打印文件中的最后 n 行，我们需要找到文件末尾倒数第 n 行的位置。然后，我们可以将文件指针移动到该位置，从而轻松打印这 n 行的内容。为了找到确切位置，我们从文件的第一个字符开始逐字读取直到最后。在检查每个字符的同时，统计换行符的数量，并将每行中存在的字符数存储在一个数组中。当计数器达到 n 时，从该位置开始，我们从第一个位置开始不断计算总和，每次在文件中遇到换行符时都进行计算。当指针到达文件末尾时，总和中包含的是从最后一行的第 n 行开始的位置。

## P. 39. 编写一个程序，按指定的旋转次数实现循环左移。

### 解答

```
main()
{
    int rotatebits, number, y, i = 1, noofbits;
    printf("Enter the value to be rotated:");
    scanf("%d", &number);
    printf("Enter the no of bits to be rotated: ");
    scanf("%d", &rotatebits);
    noofbits = sizeof(number) * 8 - 1;
    while (i <= rotatebits)
    {
        y = number >> noofbits;
        y = y & 1;
        number = number << 1;
        number = number | y;
        i++;
    }
    printf("The Rotated Value is:%d\n", number);
}
```

### 解释
该解决方案以及循环左移的基本逻辑是将最高有效位（MSB）移动到最低有效位（LSB）。在给定的程序代码中，当执行 y=x>>nofbits 时，假设 int 占用两个字节，x 的值将被右移 15 位（sizeof(x)*8-1 = 2*8-1 = 15），这意味着，对于正数 x，y 的值将为 0；对于负数 x，y 的值将为 1。然后对 y 和 1 进行按位与操作。随后，x 左移 1 位，并对 x 和 y 进行按位或操作，将结果存储在 x 中。这只会执行 1 位的循环左移，但如果我们需要可变次数的旋转，则重复相同的操作 n 次。

## P. 40. 如何生成浮点随机数？

### 解答

```
#include "stdio.h"
#define F_WIDTH 10
main()
{
    int integral, decimal, no_times;
    float flt_value, random_no;
    printf("Enter Any floating point Number:");
    scanf("%f", &flt_value);
    do
    {
        printf("Enter how many random U want To generate :");
        scanf("%d", &no_times);
        if (no_times < 0)
        {
            printf("Enter a Positive value");
        }
    } while (no_times <= 0);
    while (no_times)
    {
        integral = flt_value;
        decimal = (flt_value - integral) * F_WIDTH;
        random_no = (random(integral) + (float)random(decimal)) / F_WIDTH;
        printf("%f\t", random_no);
        no_times--;
    }
}
```

### 解释
通常，我们拥有 random 或 rand 等库函数，它们能够为任何整数类型的值生成随机数，但不能为浮点类型的值生成随机数。考虑到这一点，我们首先将给定的浮点数分为两部分：整数部分和小数部分。很明显，单独来看，整数部分和小数部分本质上都是整数。现在，我们可以分别使用 random 函数找到对应整数部分和小数部分的随机数，然后将它们组合起来，得到一个随机的浮点数值。

## P. 41. 你如何查找链表中的最后一个（第 n 个）元素？

### 解答

```
void find_nthlastpos(struct node *base, int npos)
{
    int i;
    struct node *ptr = base;
    for (i = 1; i < npos && ptr; i++)
        ptr = ptr -> next;
    if (npos <= 0 || !ptr)
    {
        printf("\nInvalid Position\n");
        return;
    }
    while (ptr -> next)
    {
        ptr = ptr -> next;
        base = base -> next;
    }
    printf("\n...%d..", base -> data);
}
```

### 解释
在上述函数 find_nthlastpos 中，它接受两个参数：一个是链表的基地址，另一个是要查找的从末尾开始的位置。首先，我们将指针 ptr 从开头移动到用户给定的位置。因此，ptr 现在位于从开头开始的第 npos 个位置。然后，我们同时移动指针 ptr 和 base，直到 ptr 到达最后一个节点。当 ptr 到达最后一个节点时，base 将位于从末尾开始的第 n 个节点。

## P. 42. 如果给出节点地址但没有给出其前一个节点地址，如何从链表中删除一个节点？

### 解答

```
void Delete_node(struct node *cur)
{
    struct node *front;
```

