

```cpp
else if (arr[mid - 1] < arr[mid] && arr[mid] < arr[mid + 1]) // increasing
{
    start = mid + 1;
}
else if (arr[mid - 1] > arr[mid] && arr[mid] > arr[mid + 1]) // increasing
{
    end = mid - 1;
}
else
{
    break;
}
}
printf("error");
return 0;
}
```

```cpp
int BinarySearch(int arr[], int start, int end, int key, int isInc)
{
    int mid;
    if (end < start)
        return -1;
    mid = (start + end) / 2;
    if (key == arr[mid])
        return mid;
    if (isInc && key < arr[mid] ||
        !isInc && key > arr[mid])
    {
        return BinarySearch(arr, start, mid - 1, key, isInc);
    }
    else
    {
        return BinarySearch(arr, mid + 1, end, key, isInc);
    }
}
```

}

## 排序数组中的出现次数

给定一个排序数组 arr[]，找出某个数字出现的次数。

第一种方法：暴力法，遍历数组，在线性时间内即可得到该数字的出现次数。这通过一个循环完成。

时间复杂度为 O(n)，空间复杂度为 O(1)。

### Example 5.24

```cpp
int findKeyCount(int arr[], int size, int key)
{
    int i, count = 0;
    for (i = 0; i < size ; i++)
    {
        if (arr[i] == key)
            count++;
    }
    return count;
}
```

第二种方法：由于数组已排序，我们应该考虑使用二分查找。

- 1. 首先，我们应该找到键的第一次出现位置。
- 2. 然后，我们应该找到键的最后一次出现位置。
- 3. 计算这两个值的差，即可得到解。

### Example 5.25

```cpp
int findKeyCount(int arr[], int size, int key)
{
    int firstIndex, lastIndex;
    firstIndex = findFirstIndex(arr, 0, size -1, key);
    lastIndex = findLastIndex(arr, 0, size - 1, key);
    return (lastIndex - firstIndex + 1);
}
```

}
int findFirstIndex(int arr[], int start, int end, int key)
{
    int mid;
    if (end < start)
        return -1;

    mid = (start + end) / 2;

    if (key == arr[mid] && (mid == start || arr[mid - 1] != key))
        return mid;
    if (key <= arr[mid])// <= is used to find the number in sorted array.
    {
        return findFirstIndex(arr, start, mid - 1, key);
    }
    else
    {
        return findFirstIndex(arr, mid + 1, end, key);
    }
}

int findLastIndex(int arr[], int start, int end, int key)
{
    int mid;
    if (end < start)
        return -1;

    mid = (start + end) / 2;

    if (key == arr[mid] && (mid == end || arr[mid + 1] != key))
        return mid;

    if (key < arr[mid])// <
    {
        return findLastIndex(arr, start, mid - 1, key);
    }
    else
    {
        return findLastIndex(arr, mid + 1, end, key);
    }
}
```

## 数组中分离偶数和奇数

给定一个包含偶数和奇数的数组，编写一个程序将偶数与奇数分开。

第一种方法：分配一个单独的数组，然后扫描给定的数组，从开头填充偶数，从末尾填充奇数。

第二种方法：算法如下。

- 1. 初始化两个变量 left 和 right。变量 left=0，right= size-1。
- 2. 不断增加 left 索引，直到该索引处的元素是偶数。
- 3. 不断减小 right 索引，直到该索引处的元素是奇数。
- 4. 交换 left 和 right 索引处的数字。
- 5. 重复步骤 2 到 4，直到 left 小于 right。

### Example 5.26

```cpp
void swap(int *first, int *second)
{
  int temp = *first;
  *first = *second;
  *second = temp;
}
```

```cpp
void separateEvenAndOdd(int arr[], int size)
{
  int left = 0, right = size - 1;

  while (left < right)
  {
    if (arr[left] % 2 == 0 )
    {
        left++;
    }
    else if(arr[right] % 2 == 1)
    {
        right--;
    }
    else
    {
        swap(&arr[left], &arr[right]);
        left++;
        right--;
    }
  }
}
```

## 股票买卖问题

给定一个数组，其第 n 个元素是第 n 天的股票价格。要求买入一次并卖出一次，在什么日期买入、什么日期卖出可以获得最大利润。

或者，给定一个数字数组，你需要最大化两个数字之间的差值，即用后出现的数字减去先出现的数字。

第一种方法：暴力法，对数组中的每个元素，查找是否存在另一个元素使得差值最大。这通过两个 for 循环完成，第一个循环用于选择买入日期索引，第二个循环用于查找其卖出日期条目。

时间复杂度为 O(n^2)，空间复杂度为 O(1)。

第二种方法：另一个巧妙的解法是从开头开始跟踪目前为止遇到的最小值。在每个点上，我们可以计算差值并跟踪最大利润。这是一个线性解法。该算法的时间复杂度为 **O(n)** 时间。创建计数数组的空间复杂度也为 **O(1)**。

### Example 5.27

```c
void maxProfit(int stocks[], int size)
{
    int buy = 0, sell = 0;
    int curMin = 0;
    int currProfit=0;
    int maxProfit = 0;
    int i;

    for (i = 0; i < size; i++)
    {
        if (stocks[i] < stocks[curMin])
            curMin = i;

        currProfit = stocks[i] - stocks[curMin];

        if (currProfit > maxProfit)
        {
            buy = curMin;
            sell = i;
            maxProfit = currProfit;
        }
    }
    printf("\nPurchase day is- %d at price %d", buy, stocks[buy]);
    printf("\nSell day is- %d at price %d", sell, stocks[sell]);
}
```

## 查找数组的中位数

给定一个大小为 n 的数字数组，如果数组的所有元素都已排序，则找出位于索引 n/2 处的元素。

第一种方法：对数组排序并返回中间的元素。

排序算法耗时 O(n.log n)。
该算法的时间复杂度为 O(n.log n)，空间复杂度为 O(1)。

### Example 5.28

```cpp
int getMedian(int arr[], int size)
{
    sort(arr, size);
    return arr[size / 2];
}
```

第二种方法：使用 QuickSelect 算法。该算法我们将在下一章中介绍。在 QuickSort 算法中，只需跳过不需要的递归调用。
该算法的平均时间复杂度为 O(n)。

## 查找两个排序数组的中位数

第一种方法：跟踪两个数组的索引，假设索引为 i 和 j。不断增加值较小的那个数组的索引。使用一个计数器来跟踪已经遍历过的元素。

该算法的时间复杂度为 O(n)，空间复杂度为 O(1)。

### Example 5.29

```cpp
int findMedian(int arrFirst[], int sizeFirst, int arrSecond[], int sizeSecond)
{
    //cealing function.
    int medianIndex = ((sizeFirst + sizeSecond) + (sizeFirst + sizeSecond) % 2) / 2;
    int i = 0, j = 0;
    int count = 0;
    while (count < medianIndex - 1)
    {
        if (i < sizeFirst - 1 && arrFirst[i] < arrSecond[j])
            i++;
        else
            j++;
        count++;
    }
    if (arrFirst[i] < arrSecond[j])
        return arrFirst[i];
    else
        return arrSecond[j];
}
```

## 查找两个排序数组的第 k 个元素

### 在两个排序数组的并集中查找第 k 小的元素

### Example 5.30

```cpp
#define ERROR -999
int min(int a, int b)
{
    return a > b ? b : a;
}
int find_kth(int first[], int second[], int sizeFirst, int sizeSecond, int k)
{
    if (sizeFirst + sizeSecond < k)
        return ERROR;

    if (sizeFirst == 0)
        return second[k - 1];

    if (sizeSecond == 0)
        return first[k - 1];

    if (k == 1)
        return min(first[0], second[0]);
/* Now divide and conquer */
int i = min(sizeFirst, k / 2);
int j = min(sizeSecond, k / 2);
if (first[i - 1] > second[j - 1])
    return find_kth(first, second + j, i, sizeSecond - j, k - j);
else
    return find_kth(first + i, second, sizeFirst - i, j, k - i);
}
```

## 搜索 01 数组

给定一个由 0 和 1 组成的数组。所有的 0 都在 1 之前。编写一个算法来找到第一个 1 的索引。

或者，给定一个包含 0 或 1 的数组，且它们是排序好的，例如 a[] = {1,1,1,1,0,0,0}。你将如何统计 1 和 0 的数量？

第一种方法：二分查找，由于数组已排序，使用二分查找来找到所需的索引。
该算法的时间复杂度为 O(log n)，空间复杂度为 O(1)。

### Example 5.31

```cpp
int BinarySearch01Wrapper(int arr[], int size)
{
    if (size == 1 && arr[0] == 1)
        return 0;

    return BinarySearch01(arr, 0, size - 1);
}
```

```cpp
int BinarySearch01(int arr[], int start, int end)
```

