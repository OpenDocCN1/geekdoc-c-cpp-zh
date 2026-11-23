

## 插入排序

插入排序的时间复杂度为 O(n²)，与冒泡排序相同，但性能略好于它。这是我们整理扑克牌的方式。我们维护一个已排序的子数组。每个值都会被插入到其左侧已排序子数组中的适当位置。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_185_0.png)

| 5 | 6 | 2 | 4 | 7 | 3 | 1 | 插入 5 |
|---|---|---|---|---|---|---|---|
| 5 | 6 | 2 | 4 | 7 | 3 | 1 | 插入 6 |
| 2 | 5 | 6 | 4 | 7 | 3 | 1 | 插入 2 |
| 2 | 4 | 5 | 6 | 7 | 3 | 1 | 插入 4 |
| 2 | 4 | 5 | 6 | 7 | 3 | 1 | 插入 7 |
| 2 | 3 | 4 | 5 | 6 | 7 | 1 | 插入 3 |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 插入 1 |

## 示例 6.3

```
void insertion(int *arr, int size)
{
    int temp,j;
    for(int i=1; i<size; i++)
    {
        temp=arr[i];
        for(j=i; j>0 && more(arr[j-1], temp); j--)
        {
            arr[j]=arr[j-1];
        }
        arr[j]=temp;
    }
}
```

### 分析

第 4 行：外层循环用于选择我们想要插入到已排序左侧数组中的值。

第 6 行：我们要插入的值已被选取并保存在临时变量中。

第 7-10 行：这些行实现了内层循环，并使用 more() 函数进行比较。值会向右移动，直到找到本次迭代中 temp 值的适当位置。

第 11 行：这一行实际上将 temp 值放置到适当位置。

第 4-12 行：在外层循环的每次迭代中，已排序数组的长度增加一。当退出外层循环时，整个数组已排序。

### 复杂度分析

| 最坏情况时间复杂度 | O(n²) |
| 最好情况时间复杂度 | O(n) |
| 平均情况时间复杂度 | O(n²) |
| 空间复杂度 | O(1) |
| 稳定排序 | 是 |

## 选择排序

选择排序会搜索整个未排序数组，并将最大值放在其末尾。该算法的时间复杂度相同，但由于所需的比较次数较少，其性能优于冒泡排序和插入排序。在选择排序中，已排序数组是从后向前创建的。

| 5 | 6 | 2 | 4 | 7 | 3 | 1 | 交换 |
|---|---|---|---|---|---|---|---|
| 5 | 6 | 2 | 4 | 1 | 3 | 7 | 交换 |
| 5 | 3 | 2 | 4 | 1 | 6 | 7 | 交换 |
| 1 | 3 | 2 | 4 | 5 | 6 | 7 | 不交换 |
| 1 | 3 | 2 | 4 | 5 | 6 | 7 | 交换 |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 不交换 |
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | |

## 示例 6.4

```
void SelectionSort(int* arr, int size)
{
    int i, j, max, temp;
    for (i = 0; i < size - 1; i++)
    {
        max = 0;
        for (j = 1; j < size - 1 - i ; j++)
        {
            if (arr[j] > arr[max])
            {
                max = j;
            }
        }
        temp = arr[size - 1 - i];
        arr[size - 1 - i] = arr[max];
        arr[max] = temp;
    }
}
```

### 分析

第 4-17 行：这是外层循环，用于从未排序数组中选取最大值。在每次迭代中，最大值将被放置在数组末尾。

第 6 行：最大值的索引始终设置为数组开头，我们将遍历数组以找到适当的索引。

第 7-10 行：这些是用于查找最大值适当索引的内层循环行。

第 14-17 行：这是将最大值最终替换到适当位置。已排序数组是从后向前创建的。

### 复杂度分析

| 最坏情况时间复杂度 | O(n²) |
| 最好情况时间复杂度 | O(n²) |
| 平均情况时间复杂度 | O(n²) |
| 空间复杂度 | O(1) |
| 稳定排序 | 否 |

同样的算法可以通过在数组前部创建已排序数组来实现。

## 示例 6.5

```
void SelectionSort(int* arr, int size)
{
    int i, j, min, temp;
    for (i = 0; i < size - 1; i++)
    {
        min = i;
        for (j = i + 1; j < size; j++)
        {
            if (arr[j] < arr[min])
            {
                min = j;
            }
        }
        temp = arr[i];
        arr[i] = arr[min];
        arr[min] = temp;
    }
}
```

## 归并排序

![](img/d30fe075b79bcfb1f5ef7440f98517d8_190_0.png)

![](img/d30fe075b79bcfb1f5ef7440f98517d8_190_1.png)

## 示例 6.6

```
#include<stdio.h>

void merge(int* arr,int* tempArray, int lowerIndex, int middleIndex,
   int upperIndex)
{
    int lowerStart=lowerIndex;
    int lowerStop=middleIndex;
    int upperStart=middleIndex+1;
    int upperStop=upperIndex;
    int count=lowerIndex;
    while(lowerStart<=lowerStop && upperStart<=upperStop)
    {
        if(arr[lowerStart]<arr[upperStart])
            tempArray[count++]=arr[lowerStart++];
        else
            tempArray[count++]=arr[upperStart++];
    }
    while(lowerStart<=lowerStop)
    {
        tempArray[count++]=arr[lowerStart++];
    }
    while( upperStart<=upperStop)
    {
        tempArray[count++]=arr[upperStart++];
    }
    for(int i=lowerIndex;i<=upperIndex;i++)
    arr[i]=tempArray[i];
}
```

```
void mergeSrt(int *arr,int * tempArray, int lowerIndex, int upperIndex)
{
    if(lowerIndex >= upperIndex)
    return;
    int middleIndex=(lowerIndex+upperIndex)/2;
    mergeSrt(arr,tempArray,lowerIndex,middleIndex);
    mergeSrt(arr,tempArray,middleIndex+1,upperIndex);
    merge(arr,tempArray,lowerIndex,middleIndex,upperIndex);
}
```

```
void mergeSort(int *arr, int size)
{
    int *tempArray=(int*)malloc(size*sizeof(int));
    mergeSrt(arr,tempArray,0,size-1);
}
```

```
void printArray(int* arr, int size)
{
    for(int i=0;i<size;i++)
    printf("%d ",arr[i]);
}
```

```
int main()
{
    int arr[10]={3,4,2,1,6,5,7,8,1,1};
    mergeSort(arr,10);
    printArray(arr,10);
}
```

- 归并排序在所有 3 种情况（最好、平均和最坏）下的时间复杂度均为 **O(nlogn)**，因为归并排序始终将数组分为两半，并以线性时间合并两半。
- 它需要与未排序列表相等的额外空间。因此，不推荐用于搜索大型未排序列表。
- 它是对链表进行排序的最佳排序技术。

### 复杂度分析

| 最坏情况时间复杂度 | O(nlogn) |
| 最好情况时间复杂度 | O(nlogn) |
| 平均时间复杂度 | O(nlogn) |
| 空间复杂度 | O(n) |
| 稳定排序 | 是 |

## 快速排序

![](img/d30fe075b79bcfb1f5ef7440f98517d8_193_0.png)

![](img/d30fe075b79bcfb1f5ef7440f98517d8_193_1.png)

## 示例 6.7

```
int main()
{
    int arr[10] = { 4, 5, 3, 2, 6, 7, 1, 8, 9, 10 };
    printArray(arr, sizeof(arr) / sizeof(int));
    quickSort(arr, sizeof(arr) / sizeof(int));
    printArray(arr, sizeof(arr) / sizeof(int));
}
```

```
void swap(int arr[], int first, int second)
{
    int temp = arr[first];
    arr[first] = arr[second];
    arr[second] = temp;
}
```

```
void printArray(int arr[], int size)
{
    for (int i = 0; i<size; i++)
        printf("%d ", arr[i]);
    printf("\n");
}
```

```
void quickSort(int arr[], int size)
{
    quickSortUtil (arr, 0, size - 1);
}
```

```
void quickSortUtil (int arr[], int lower, int upper)
{
    if (upper<=lower)
        return;

    int pivot = arr[lower];

    int start = lower;
    int stop = upper;

    while (lower < upper)
    {
        while (arr[lower] <= pivot)
        {
            lower++;
        }
        while (arr[upper] > pivot)
        {
            upper--;
        }
        if (lower < upper)
        {
            swap(arr,upper,lower);
        }
    }
    swap(arr, upper, start); // upper is the pivot position
    quickSortUtil (arr, start, upper - 1); // pivot -1 is the upper for left sub array.
    quickSortUtil (arr, upper + 1, stop); // pivot + 1 is the lower for right sub array.
}
```

- 快速排序所需的空间非常少，只需要 O(nlogn) 的额外空间。
- 快速排序不是一种稳定的排序技术，因此在排序过程中可能会改变列表中两个相似元素的出现顺序。

### 复杂度分析

| 最坏情况时间复杂度 | O(n²) |
| 最好情况时间复杂度 | O(nlogn) |
| 平均时间复杂度 | O(nlogn) |
| 空间复杂度 | O(nlogn) |
| 稳定排序 | 否 |

