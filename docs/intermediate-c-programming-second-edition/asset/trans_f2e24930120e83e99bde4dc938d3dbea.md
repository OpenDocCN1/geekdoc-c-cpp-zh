

- 3. 从左侧（即最小索引）开始，如果元素小于基准值，low 自增。如果元素大于基准值，停止更改 low。

- 4. 从右侧（即最大索引）开始，如果元素大于基准值，high 自减。如果元素小于基准值，停止更改 high。

- 5. 现在交换索引为 low 和 high 的元素。

- 6. 继续步骤 3 到 4，直到 low 大于 high。

- 7. 将基准值放在两部分之间。

这些步骤完成后，元素被排列成三部分。下图说明了该过程。基准值是 19，low 是 1，high 是 11。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 23 | 4 | 8 | 31 | 6 | 42 | 28 | 16 | 51 33 |
| 变量 | pivot | low | | | | | | | | | | high |

因为 7 小于 19，low 自增。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 23 | 4 | 8 | 31 | 6 | 42 | 28 | 16 | 51 33 |
| 变量 | pivot | | low | | | | | | | | | high |

下一个值 12 也小于 19，low 再次自增。下一个值是 23，大于 19。因此，low 停止自增。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 23 | 4 | 8 | 31 | 6 | 42 | 28 | 16 | 51 33 |
| 变量 | pivot | | | low | | | | | | | | high |

现在，检查 high 索引处的值。该值为 33，大于基准值 19，high 自减。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 23 | 4 | 8 | 31 | 6 | 42 | 28 | 16 | 51 33 |
| 变量 | pivot | | | low | | | | | | | high |

因为 51 也大于 19，high 再次自减。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 23 | 4 | 8 | 31 | 6 | 42 | 28 | 16 | 51 33 |
| 变量 | pivot | | | low | | | | | | high | |

此时，low 索引处的值大于基准值。high 索引处的值小于基准值。现在交换这两个值。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 16 | 4 | 8 | 31 | 6 | 42 | 28 | 23 | 51 33 |
| 变量 | pivot | | | low | | | | | | | high |

继续算法，low 的值增加，因为 16 小于 19。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 16 | 4 | 8 | 31 | 6 | 42 | 28 | 23 | 51 33 |
| 变量 | pivot | | | | low | | | | | | high |

因为 8 小于 19，low 再次自增。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 16 | 8 | 31 | 6 | 42 | 28 | 23 | 51 | 33 |
| 变量 | pivot | | | | | low | | | | high | | |

因为 31 大于 19，low 在此停止。由于 23 大于基准值，high 自减。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 16 | 8 | 31 | 6 | 42 | 28 | 23 | 51 | 33 |
| 变量 | pivot | | | | | low | | | high | | |

high 索引再自减两次，high 处的值为 6。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 16 | 8 | 31 | 6 | 42 | 28 | 23 | 51 | 33 |
| 变量 | pivot | | | | | low | high | | | | |

现在交换 low 和 high 处的值。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 19 | 7 | 12 | 16 | 8 | 6 | 31 | 42 | 28 | 23 | 51 | 33 |
| 变量 | pivot | | | | | low | high | | | | |

如果 low 自增，它将与 high 相遇。这意味着数组已被分成三部分：(1) 第一个元素，即基准值，(2) 小于基准值的部分，(3) 大于基准值的部分。现在交换 low 和基准值处的值。

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 值 | 6 | 7 | 12 | 16 | 8 | 19 | 31 | 42 | 28 | 23 | 51 | 33 |
| 变量 | | | | | | low | high | | | | |

算法接下来使用相同的过程对小于基准值的部分进行排序。

| 索引 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 值 | 6 | 7 | 12 | 16 | 8 |
| 变量 | pivot | low | | | high |

算法还使用相同的过程对大于基准值的部分进行排序。

| 索引 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|
| 值 | 31 | 42 | 28 | 23 | 51 | 33 |
| 变量 | pivot | low | | | high |

下面展示了快速排序的示例实现。函数 quickSort 只接受两个参数：数组及其长度。递归函数需要三个参数：数组和要排序的索引范围。因此，创建了一个名为 quickSortHelp 的辅助函数。该辅助函数将指定范围内的数组元素分为三部分，并递归排序第一部分和第三部分。

```c
// Ch16:quicksort.c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <string.h>
#define RANGE 10000
static void swap(int *a, int *b)
{
    int s = *a;
    *a = *b;
    *b = s;
}
static void quickSortHelp(int *arr, int first, int last)
{
    // [first, last]: range of valid indexes (not last - 1)
    if (first >= last) { return; } // no need to sort one or no element
    int pivot = arr[first];
    int low = first + 1;
    int high = last;
    while (low < high)
    {
        while ((low < last) && (arr[low] <= pivot))
        {
            // <= so that low will increment when arr[low] is the same
            // as pivot, using < will stop incrementing low when
            // arr[low] is the same as pivot and the outer while loop
            // may not stop
            low++;
        }
        while ((first < high) && (arr[high] > pivot))
        {
            high--;
        }
        if (low < high)
        {
            swap(&arr[low], &arr[high]); }
    }
    if (pivot > arr[high]) // move the pivot to the right place
    {
        swap(&arr[first], &arr[high]); }
    quickSortHelp(arr, first, high - 1);
    quickSortHelp(arr, low, last);
}
void quickSort(int *arr, int len)
{
    quickSortHelp(arr, 0, len - 1);
}
int *arrGen(int size)
{
    // generate an array of integers
    if (size <= 0) { return NULL; }
    int *arr = malloc(sizeof(int) * size);
    if (arr == NULL)
    {
        return NULL; }
    int ind;
    for (ind = 0; ind < size; ind++)
    {
        arr[ind] = rand() % RANGE;
    }
    return arr;
}
void printArray(int *arr, int len)
{
    int ind;
    int sorted = 1;
    for (ind = 0; ind < len; ind++)
    {
#ifdef DEBUG
    printf("%d ", arr[ind]);
#endif
    if ((ind > 0) && (arr[ind] < arr[ind - 1]))
    {
        sorted = 0;}
    }
    printf("\nsorted = %d\n\n", sorted);
}
int main(int argc, char **argv)
{
    if (argc < 2)
    {
    printf("need a positive integer\n");
    return EXIT_FAILURE;
    }
    if (argc == 3)
    {
        srand(strtol(argv[2], NULL, 10)); }
    else { srand(time(NULL)); }
    int num = strtol(argv[1], NULL, 10);
    if (num <= 0)
    {
    printf("need a positive integer\n");
    return EXIT_FAILURE;
    }
    int *arr = arrGen(num);
    printArray(arr, num);
    quickSort(arr, num);
    printArray(arr, num);
    free(arr);
    return EXIT_SUCCESS;
}
```

该程序看似简单直接。不过，仔细观察会发现，可能会出现一些常见错误。辅助函数的第二个和第三个参数指定正在排序的索引范围。该函数假设 last 是一个有效索引，且 quickSort 必须在第 42 行使用 len - 1。如果此行使用 len，则程序可能会访问无效内存位置，因为 len 不是有效索引。接下来，考虑第 22 行 (`arr[low] <= pivot`)。如果将其重写为 `arr[low] < pivot`，当数组中的某些元素与基准值相同时，这一微小差异可能会导致问题。当

