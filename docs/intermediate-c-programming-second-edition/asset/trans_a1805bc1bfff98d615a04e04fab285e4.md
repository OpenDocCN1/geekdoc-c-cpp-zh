

```c
// CH07:twodarraycontiguous.c
// purpose: show how to create a two-dimensional array. The size of
// the array is 8 rows x 3 columns
// This version ensures that the allocation is contiguous.
// That is, all of the "rows" are located in a single allocated block of memory
#include <stdlib.h>
#include <stdio.h>
#define NUMROW 8
#define NUMCOLUMN 3
int main(int argc, char * argv[])
{
    int ** arr2d,
        * arr2d_data,
    row;
    // step 1: create an array of integer pointers
    arr2d = malloc(NUMROW * sizeof( int *));
    // step 1a: create an array of NUMROWS * NUMCOLUMN integers
    // all row data is allocated as a single block of data
    arr2d_data = malloc(NUMROW * NUMCOLUMN * sizeof(int));
    for (row = 0; row < NUMROW; row ++)
    {
        // step 2: for each row, initialize to an offset of the underlying id array
        arr2d[row] = arr2d_data + row * NUMCOLUMN;
    }
    // now, the two-dimensional array can be used
    arr2d[4][1] = 6; // first index can be 0 to 7 (inclusive)
    arr2d[6][0] = 19; // second index can be 0 to 2 (inclusive)
    // memory must be released in the reverse order of malloc
    free (arr2d); // release the array of integer pointers
    free (arr2d_data); // release the array for 1d array of integer
    return EXIT_SUCCESS;
}
```

如果我们想要分配一个三维整数数组，是否需要 `int **` 呢？是的。尽管二维数组在程序中非常常见，但更高维度的数组较少使用。数据可能会使用结构体而非数组以不同的方式进行管理。第三部分将解释如何创建结构体。

## 7.5 指针与函数参数

函数参数可以是一个指针，用于存储栈内存或堆内存中的地址。以下示例将堆内存中的地址传递给一个函数：

```c
// CH07:heaparg.c
// pass the address of heap memory as a function argument
#include <stdio.h>
#include <stdlib.h>
int sum(int * array, int length)
{
    int iter;
    int answer = 0;
    for (iter = 0; iter < length; iter ++)
    { answer += array[iter]; }
    return answer;
}
int main(int argc, char *argv[])
{
    int *arr;
    int iter;
    int length = 12;
    int total;
    arr = malloc(length * sizeof(int));
    if (arr == NULL)
    {
        printf("malloc fails.\n");
        return EXIT_FAILURE;
    }
    for (iter = 0; iter < length; iter ++)
    {
        arr[iter] = iter;
    }
    total = sum(arr, length);
    // RL
    printf("Total is %d.\n", total);
    free(arr); // Remember to call free after malloc
    return EXIT_SUCCESS;
}
```

在这个示例中，arr 作为参数传递给函数 sum。sum 函数本身不需要知道数组中的值是栈内存中的地址还是堆内存中的地址。函数只需要知道数组中包含内存某处的有效地址。当地址作为参数 array 传递给名为 sum 的函数时，地址会被复制。在 sum 函数中，for 块开始之前，调用栈和堆内存如下所示：

| 帧 | 符号 | 地址 | 值 | 地址 | 值 |
| --- | --- | --- | --- | --- | --- |
| sum | answer | 332 | 0 | 10044 | 11 |
| sum | iter | 328 | - | 10040 | 10 |
| sum | length | 324 | 12 | 10036 | 9 |
| sum | array | 316 | A10000 | 10032 | 8 |
| sum | value address | 308 | A228 | 10028 | 7 |
| sum | return location | 300 | RL | 10024 | 6 |
| main | total | 228 | ? | 10020 | 5 |
| main | length | 224 | 12 | 10016 | 4 |
| main | iter | 220 | 13 | 10012 | 3 |
| main | arr | 212 | A10000 | 10008 | 2 |
| main | argv | 204 | - | 10004 | 1 |
| main | argc | 200 | - | 10000 | 0 |

在 sum 中，array[0] 引用存储在 10000 处的值，即 0。同样，array[7] 引用存储在 10028（10000 + 7 × sizeof(int)）处的值，即 7。sum 函数将元素的值相加，并将结果存储在 answer 中。这是一个局部变量。在 sum 函数结束之前，answer 中的值会被返回。该值的地址是 A228。因此，这个值存储在 main 函数的局部变量 total 中。

## 7.6 问题

### 7.6.1 free

如果传递给 free 的参数是 NULL，会发生什么？

### 7.6.2 malloc

如果传递给 malloc 的参数是负数，会发生什么？

### 7.6.3 栈内存地址

以下程序会导致 gcc 发出警告消息。请解释为什么 gcc 认为这个程序可能是错误的。

```c
// CH07:returnnaddr.c
#include <stdio.h>
#include <stdlib.h>
int * f1(void)
{
    int val;
    return &val;
}
int main(int argc, char ** argv)
{
    int * ptr = f1();
    * ptr = 10;
    return EXIT_SUCCESS;
}
```

## 使用堆内存的编程问题

## 8.1 对数组进行排序

这个问题要求你编写一个程序，从文件中读取整数，对数字进行排序，并将排序后的数字写入另一个文件。

### 8.1.1 生成测试输入和预期输出

许多软件开发人员面临的一个常见问题是创建多功能的测试用例。如果开发人员手动输入测试用例，只能创建小型测试用例。没有良好的测试用例，就很难测试排序程序是否正确。没有正确的排序程序，就很难生成大型测试用例。幸运的是，对于整数排序，两个 Linux 命令可以轻松解决这个问题：（1）`shuf` 命令可以打乱数字。（2）`sort` 命令可以对数字进行排序。第 5.2.3 节解释了如何使用 `shuf` 和 `sort`。本节是复习。对于 `shuf` 命令，`-i` 指定数字的范围；`-n` 指定选择多少个数字。可以使用 `>` 将输出保存到文件中。以下命令在 1 到 100 之间打乱数字，选择其中 30 个，并将它们保存到名为 `test1` 的文件中。这是测试用例的输入文件。

```
shuf -i 1-100 -n 30 > test1
```

`sort` 命令可以从文件读取输入并对数字进行排序：

```
sort -n test1 > expected1
```

在 `sort` 后面添加 `-n` 会将输入值视为数字而不是字符串。这是测试用例的预期输出。

### 8.1.2 对整数进行排序

头文件声明了排序函数：

```c
// CH08:sort/mysort.h

#ifndef MYSORT_H
#define MYSORT_H
void mysort(int * arr, int len);
#endif
```

头文件具有 .h 扩展名，可用于定义常量，例如，

```c
#define MATH_PI 3.14159265
#define MATH_E  2.71828183
```

这是两个广泛使用的数学常量。头文件可以创建新的数据类型，如第三部分所述。头文件可以声明函数。声明提供以下信息：（1）返回数据类型，（2）函数名称，（3）输入参数及其类型以以下格式显示：

```
return_type function_name(type1 arg1, type2 arg2, ...);
```

声明以分号结尾，位于右括号之后。函数体（即定义或实现）不在头文件中提供。相反，函数体在 .c 文件中。头文件的结构应遵循以下格式：

```c
#ifndef NAME_H
#define NAME_H
// definition of constants
// definition of new data types
// declaration of functions
#endif
```

头文件的前两行是 #ifndef ... 和 #define .... 其目的是防止头文件被多次包含。如果被多次包含，编译器 gcc 可能会感到困惑。在解释如何编写 mysort 函数之前，让我们先解释 main 函数。main 函数有几个需要解释的地方：

- 此 main 函数将数据存储在数组中。数组的大小是 argv[1]。第 10.1 节将解释如何编写能够自动计算数据量的程序。
- 在使用 argv[1] 之前，程序必须检查 argc 是否为 2。如果 argc 是 1，则 argv[1] 不存在，尝试访问 argv[1] 将失败。
- 程序使用 strtol 将 argv[1] 从字符串转换为整数。
- main 函数必须在从函数读取数据之前调用 malloc 为数组分配堆内存。
- main 函数在程序结束前调用 free 释放堆内存。

第 1.2 节描述了如何为程序输出使用重定向。本程序为输入使用重定向。当程序调用 scanf 时，程序会等待用户从键盘输入数据。如果我们通过添加 < 和文件名来执行程序，则程序会从文件读取数据，而不是从键盘读取。第五行包含头文件。如果头文件由 C 语言提供，例如 stdio.h 或 string.h，则文件名用 < 和 > 括起来，如第 2-4 行所示。如果头文件由程序员创建，则文件名用 " 和 " 括起来，如第五行所示。

```c
// CH08:sort/main.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "mysort.h"
int main(int argc, char ** argv)
{
    if (argc != 2) { return EXIT_FAILURE; }
}
```

