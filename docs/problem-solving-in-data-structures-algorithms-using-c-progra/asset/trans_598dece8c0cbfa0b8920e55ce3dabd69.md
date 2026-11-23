

{
int mid;
if (end < start)
    return -1;

mid = (start + end) / 2;

if (1 == arr[mid] && 0 == arr[mid - 1])
    return mid;

if (0 == arr[mid])
{
    return BinarySearch01(arr, mid + 1, end);
}
else
{
    return BinarySearch01(arr, start, mid - 1);
}
}

## 在已排序旋转数组中搜索

给定一个包含 n 个整数的已排序数组，该数组被旋转了未知次数。在数组中查找一个元素。

第一种方法：由于数组已排序，我们可以使用修改后的二分查找来查找元素。

算法的时间复杂度为 O(log n)，空间复杂度为 O(1)。

### 示例 5.32

```
int BinarySearchRotateArray(int arr[], int start, int end, int key)
{
    int mid;
    if (end < start)
        return -1;
    mid = (start + end) / 2;
    if(key == arr[mid])
        return mid;
    if(arr[mid] > arr[start])
    {
        if(arr[start] <= key && key < arr[mid])
        {
            return BinarySearchRotateArray(arr, start, mid - 1, key);
        }
        else
        {
            return BinarySearchRotateArray(arr, mid + 1, end, key);
        }
    }
    else
    {
        if(arr[mid] < key && key <= arr[end])
        {
            return BinarySearchRotateArray(arr, mid + 1, end, key);
        }
        else
        {
            return BinarySearchRotateArray(arr, start, mid - 1, key);
        }
    }
}

int BinarySearchRotateArrayWrapper(int arr[], int size, int key)
{
    return BinarySearchRotateArray(arr, 0, size - 1, key);
}
```

## 数组中第一个重复元素

给定一个包含 n 个元素的未排序数组，找出第一个重复的元素。

第一种方法：穷举搜索或暴力法，对数组中的每个元素，查找是否存在其他具有相同值的元素。这通过两个 for 循环完成，第一个循环用于选择元素，第二个循环用于查找其重复项。

时间复杂度为 O(n^2)，空间复杂度为 O(1)。

### 示例 5.33

```
int FirstRepeated(int* arr, int size)
{
    int i, j;
    for (i = 0; i < size; i++)
        for (j = i + 1; j < size; j++)
            if (arr[i] == arr[j])
                return arr[i];

    return 0;
}
```

第二种方法：哈希表，使用哈希表，我们可以跟踪特定元素在数组中出现的次数。第一次扫描仅填充哈希表。第二次扫描查看哈希表中元素的出现情况。如果某个元素的出现次数更多，那么我们就得到了解决方案和第一个重复元素。

哈希表的插入和查找需要常数时间 O(1)，因此算法的总时间复杂度为 O(n)。空间复杂度也为 O(n)，用于维护哈希表。

## 转换数组

如何交换类似 [a1 a2 a3 a4 b1 b2 b3 b4] 的数组中的元素，将其转换为 [a1 b1 a2 b2 a3 b3 a4 b4]？

### 方法：

- 首先交换中间一对元素
- 接下来交换中间两对元素
- 接下来交换中间三对元素
- 迭代 n-1 步。

示例：n = 4 时。

```
a1 a2 a3 a4 b1 b2 b3 b4
a1 a2 a3 b1 a4 b2 b3 b4
a1 a2 b1 a3 b2 a4 b3 b4
a1 b1 a2 b2 a3 b3 a4 b4
```

### 示例 5.34

```
void transformArrayAB1(int arr[], int size)
{
     int N = size/2, i, j;
     for (i = 1; i < N; i++)
     {
         for (j = 0; j < i; j++)
         {
             swap(&arr[N-i+2*j], &arr[N-i+2*j+1]);
         }
     }
}
void swap(int *a,int *b)
{
     int t=*a;
     *a=*b;
     *b=t;
}
}
```

## 用最少比较次数查找数组中第二大的数字

假设给定一个包含 n 个不同元素的未排序数组。你将如何用最少的比较次数识别第二大的元素？

第一种方法：在数组中找到最大元素。然后用最大元素替换最后一个元素。然后在剩余的 n-1 个元素中搜索第二大的元素。
总比较次数为：(n-1) + (n-2)

第二种方法：对数组排序，然后取第 (n-1) 个元素。这种方法仍然更低效。

第三种方法：使用优先队列/堆。这种方法我们将在堆章节中介绍。使用 buildHeap() 函数从数组构建堆。这需要 n 次比较。Arr[0] 是最大数字，arr[1] 和 arr[2] 中较大的一个是第二大的数字。
总比较次数为：(n-1) + 1 = n

## 检查两个数组是否互为排列

给定两个整数数组。你需要检查它们是否互为排列。

第一种方法：排序，对两个数组的所有元素进行排序，并从头到尾比较两个数组的每个元素。如果没有不匹配，返回 true。否则，false。
排序算法需要 O(n log n) 时间，比较需要 O(n) 时间。
算法的时间复杂度为 O(n log n)，空间复杂度为 O(1)。

### 示例 5.35

```
int checkPermutation(int array1[], int size1, int array2[], int size2)
{
    if (size1 != size2)
        return 0;

    sort(array1, size1);
    sort(array2, size2);

    for (int i = 0; i < size1; i++){
        if (array1[i] != array2[i])
            return 0;
    }
    return 1;
}
```

### 第二种方法：哈希表（假设：无重复）。

步骤如下：

- 1. 为第一个数组的所有元素创建一个哈希表。
- 2. 从头到尾遍历另一个数组，并在哈希表中搜索每个元素。
- 3. 如果所有元素都在哈希表中找到，则返回 true，否则返回 false。

哈希表的插入和查找需要常数时间 O(1)，因此算法的总时间复杂度为 O(n)。空间复杂度也为 O(n)。

时间复杂度 = O(n)（用于创建哈希表和查找），
空间复杂度 = O(n)（用于创建哈希表）。

### 示例 5.36

```
int checkPermutation(int array1[], int size1, int array2[], int size2)
{
    int i;
    if (size1 != size2)
        return 0;
    Hashtable h;
    for (i = 0; i < size1; i++)
        insert(h, array1[i]);

    for (i = 0; i < size2; i++)
    {
        if (!containsValue(h, array2[i]))
            return false;
    }
    return true;
}
```

## 删除整数数组中的重复项

第一种方法：排序

步骤如下：

- 1. 对数组进行排序。
- 2. 使用两个指针。将创建一个子数组，包含从 0 到第一个指针的所有唯一元素（第一个指针指向子数组的最后一个索引）。第二个指针从 1 遍历到数组末尾。唯一数字将从第二个指针位置复制到第一个指针位置，相同元素将被忽略。

时间复杂度计算：
对数组排序的时间 = O(n log n)。
删除重复项的时间 = O(n)。总体时间复杂度 = O(n log n)。
不需要额外空间，因此空间复杂度为 O(1)。

### 示例 5.37

```
int removeDuplicates(int array[], int size)
{
    int j = 0;
    int i;
    if (size == 0)
        return 0;
    sort(array, size);
    for (i = 1; i < size; i++) {
        if (array[i] != array[j]) {
            j++;
            array[j] = array[i];
        }
    }
    return j + 1;
}
```

## 在二维已排序数组中搜索元素

给定一个二维数组。每行和每列都按升序排列。你将如何在其中查找一个元素？

算法的工作原理如下：

- 1. 从最后一列第一行的元素开始
- 2. 如果该元素是我们要查找的值，返回 true。
- 3. 如果该元素大于我们要查找的值，转到同一行的前一列元素。
- 4. 如果该元素小于我们要查找的值，转到同一列的下一行元素。
- 5. 如果在到达第一列最后一行的元素后仍未找到该元素，则返回 false。条件 row < r && column >= 0 为 false。

运行时间 = O(N)。

### 示例 5.38

```
int FindElementIn2DArray(int* arr[], int r, int c, int value)
{
    int row = 0;
    int column = c - 1;

    while (row < r && column >= 0) {
        if (arr[row][column] == value)
            return 1;
        else if (arr[row][column] > value)
            column--;
        else
            row++;
    }
    return 0;
}
```

