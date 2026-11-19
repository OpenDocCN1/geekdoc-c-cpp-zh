

```c
for (ind = 0; ind < length - 1; ind++)
{
    printf("%d + ", arr[ind]);
}
printf("%d\n", arr[length - 1]);
}
```

然而，在打印前进行检查效率低下，因为许多无效分区已经被生成。相反，一个更高效的解决方案是在调用 printPartition 之前只生成有效分区。本节解释如何生成满足以下限制之一的有效分区：(1) 仅使用奇数，(2) 使用递增数字，以及 (3) 使用交替的奇数和偶数。

### 15.4.1 仅使用奇数

如果函数 partition 只生成符合条件的分区，则效率更高。如果仅使用奇数，val 只能是奇数。

```c
void partition(int * arr, int ind, int left)
{
    int val;
    if (left == 0)
    {
        printPartition(arr, ind);
        return;
    }
    for (val = 1; val <= left; val += 2) // odd numbers only
    {
        arr[ind] = val;
        partition(arr, ind + 1, left - val);
    }
}
```

这将只生成有效分区。这比早期的方法高效得多。

### 15.4.2 使用递增数字序列

要生成使用递增数字的分区，val 的最小值必须大于 arr 中存储的最近使用的值。如果 ind 为零，则 arr 中未存储先前使用的值，val 可以从 1 开始。

```c
void partition(int * arr, int ind, int left)
{
    int val;
    if (left == 0)
    {
        printPartition(arr, ind);
        return;
    }
    int min = 1;
    if (ind != 0)
    {
        min = arr[ind - 1] + 1;
    }
    for (val = min; val <= left; val++)
    {
        arr[ind] = val;
        partition(arr, ind + 1, left - val);
    }
}
```

### 15.4.3 使用交替的奇数和偶数

要生成交替的奇数和偶数，函数必须检查 ind 是否为零。如果 ind 为零，val 可以是奇数或偶数。如果 ind 大于零，则函数需要检查 arr[ind - 1]。如果 arr[ind - 1] 是奇数，则 val 必须是偶数。如果 arr[ind - 1] 是偶数，则 val 必须是奇数。

```c
void partition(int * arr, int ind, int left)
{
    int val;
    if (left == 0)
    {
        printPartition(arr, ind);
        return;
    }
    for (val = 1; val <= left; val++)
    {
        int valid = 0;
        if (ind == 0)
        {
            valid = 1; // no restriction for the first number
        }
        else
        {
            // if arr[ind - 1] % 2 == (val % 2): both even or both odd
            valid = (arr[ind - 1] % 2) != (val % 2);
        }
        if (valid == 1)
        {
            arr[ind] = val;
            partition(arr, ind + 1, left - val);
        }
    }
}
```

如您所见，只需做一些小改动，程序就可以在不同限制下打印整数分区问题的解。

## 15.5 问题

### 15.5.1 仅使用偶数

编写一个程序，仅使用偶数打印整数的分区。

### 15.5.2 递减值

编写一个程序，使用递减值打印整数的分区。

### 15.5.3 partition 中的错误

将以下代码中的 <= 替换为

```c
for (val = 1; val <= left; val++) // start at 1, not 0
```

在第 166 页替换为

```c
for (val = 1; val < left; val++) // <, not <=
```

当 main 中 n 为 10 时，将打印多少个分区？解释原因。

### 15.5.4 partition 中的错误

将以下代码中的 val = 1 替换为

```c
for (val = 1; val <= left; val++) // start at 1, not 0
```

在第 166 页替换为

```c
for (val = 0; val <= left; val++) // start at 0
```

当 main 中 n 为 10 时，将打印多少个分区？解释原因。

### 15.5.5 partition 中的错误

以下代码中的 ind + 1 可以替换为

```c
partition(arr, ind + 1, left - val);
```

在第 166 页替换为

```c
partition(arr, ++ind, left - val); // replace ind + 1 by ++ ind
```

解释原因。

## 第 16 章

## 使用递归的编程问题

本章描述了几个可以使用递归解决的问题。

### 16.1 二分查找

![](img/53ef1200f60fbd6d474acc5e9724d107_207_0.png)

图 16.1：二分查找的步骤。

二分查找是在已排序数组中查找值的一种高效方法。函数 search 返回 key 在 arr 中的索引。如果 arr 不包含此 key，则函数返回 –1。参数含义如下：

- `arr`: 整数数组。元素互不相同且按升序排列。
- `len`: 数组的长度，即数组中的元素个数。
- `key`: 要查找的值。可以将 key 视为大海捞针中的那根针。

由于数组已经排序，通过将 key 与数组中心元素进行比较，可以快速丢弃许多元素（近一半）。如果 key 大于该元素，则不需要搜索数组的下半部分，即中心元素之前的部分。如果 key 小于该元素，则不需要搜索数组的上半部分。这些步骤将持续进行，直到找到索引或无法找到匹配项。图 16.1 以图形方式展示了这些步骤：在每个步骤中，二分查找将要搜索的元素数量减半。

```c
// CH16:binarysearch.c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <string.h>
#define RANGE 1000
int * arrGen(int size); // generate a sorted array of integers
static int binarySearchHelp(int * arr, int low, int high, int key)
{
    if (low > high) // array has no element
    {
        return -1;
    }
    int ind = (low + high) / 2;
    if (arr[ind] == key) // found
    {
        return ind;
    }
    if (arr[ind] > key) // discard arr[ind] to arr[high]
    {
        return binarySearchHelp(arr, low, ind - 1, key);
    }
    return binarySearchHelp(arr, ind + 1, high, key);
}
int binarySearch(int * arr, int len, int key)
{
    return binarySearchHelp(arr, 0, len - 1, key);
}
void printArray(int * arr, int len);
int main(int argc, char * argv[])
{
    if (argc < 2)
    {
        printf("need a positive integer\n");
        return EXIT_FAILURE;
    }
    int num = strtol(argv[1], NULL, 10);
    if (num <= 0)
    {
        printf("need a positive integer\n");
        return EXIT_FAILURE;
    }
    int * arr = arrGen(num);
    printArray(arr, num);
    int count;
    for (count = 0; count < 10; count++)
    {
        int key;
        if ((count % 2) == 0)
        {
            key = arr[rand() % num];
        }
        else
        {
            key = rand() % 100000;
        }
        printf("search(%d), result = %d\n", key,
               binarySearch(arr, num, key));
    }
    free(arr);
    return EXIT_SUCCESS;
}
int * arrGen(int size)
{
    if (size <= 0)
    {
        return NULL;
    }
    int * arr = malloc(sizeof(int) * size);
    if (arr == NULL)
    {
        return NULL;
    }
    srand(time(NULL)); // set the seed
    int ind;
    arr[0] = rand() % RANGE;
    for (ind = 1; ind < size; ind++) // increasing values
    {
        arr[ind] = arr[ind - 1] + (rand() % RANGE) + 1;
    }
    return arr;
}
void printArray(int * arr, int len)
{
    int ind;
    for (ind = 0; ind < len; ind++)
    {
        printf("%d ", arr[ind]);
    }
    printf("\n\n");
}
```

本程序介绍了辅助函数的概念。辅助函数在递归中很常见，用于组织参数。在此示例中，binarySearch 有三个参数：(1) 数组的起始地址，(2) 长度，以及 (3) key。递归函数需要四个参数。它不传递数组的长度，而是用两个参数指示数组中仍需搜索的连续部分。范围由两个参数表示：low 和 high。在 binarySearchHelp 前面添加 static 表示该函数可以在同一文件中调用；该函数在文件外不可见。

请注意递归调用中范围的变化方式：每次调用范围都必须缩小。这确保递归调用最终达到停止条件。第 12 行使用整数除法：如果 low + high 是奇数，则余数被丢弃，因为 ind 是整数。第 16 行使用 ind - 1 作为新的 high 索引，而不是 ind，因为 ind - 1 确保范围缩小。当 low 与 high 相同时，ind 也相同。如果第 16 行使用 ind，则下一次递归调用的 low 和 high 仍然不变，递归将不会结束。同样，在第 17 行中，low 索引必须是 ind + 1，而不是 ind。另一个常见错误是在第 10 行使用 if (low > high) 作为条件。当数组只有一个元素时，low 与 high 相同。该函数返回 -1，而不检查该单个元素是否与 key 相同（第 13 行）。

### 16.2 快速排序

第 8.2 节解释了如何使用 qsort 函数。本节解释快速排序算法。快速排序利用传递性：如果 x > y 且 y > z，则 x > z。算法首先从数组中选择一个元素作为参考。该元素称为基准值。它可以是数组中的任何元素。某些实现使用第一个或最后一个元素；某些实现使用随机选择的元素。选择基准值后，算法将数组分为三部分：(1) 小于基准值的元素，(2) 等于基准值的元素，以及 (3) 大于基准值的元素。(1) 和 (3) 中的值将不再进行比较。然后算法递归排序部分 (1) 和 (3)。当所有元素都已排序时，程序停止。这发生在每个部分只有一个元素或没有元素时。这是将数组分为三部分的方法：

- 确定基准值的值。假设使用第一个元素。
- 使用名为 low 和 high 的两个索引遍历元素。low 的初始值比基准值的索引大 1。high 的初始值是所考虑范围的最大索引。

