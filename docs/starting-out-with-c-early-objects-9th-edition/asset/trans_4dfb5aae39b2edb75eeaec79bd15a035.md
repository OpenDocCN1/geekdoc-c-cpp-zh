

## 14.5 递归二分查找函数

### 概念：二分查找算法可以定义为递归函数。

在第 9 章中，你学习了二分查找算法以及如何使用它在有序数组中查找给定值。让我们来看看如何使用递归来表述二分查找算法。假设我们要编写的函数原型如下：

```cpp
int binarySearch(const int array[], int first, int last, int value)
```

其中，参数 array 是要搜索的数组；参数 first 保存搜索范围中第一个元素的下标（即要搜索的数组部分）；参数 last 保存搜索范围中最后一个元素的下标；参数 value 保存要查找的值。如果在数组中找到 value，函数将返回其下标，否则返回 -1。

为了使用递归，我们需要找到一种方法，将在有序数组范围内查找给定值的问题分解为同类型的更小问题。我们首先将 value 与搜索范围的中间元素进行比较。如果 value 等于中间元素，则完成查找并返回中间元素的下标。否则，如果 value 小于中间元素，则必须在原范围的下半部分中查找它（对同类型更小问题进行递归调用）；但如果 value 大于中间元素，则必须在原范围的上半部分中查找它。请注意，每次进行递归调用时，搜索范围都会变小。基准情况是搜索范围为空时。以下是该函数：

```cpp
int binarySearch(const int array[], int first, int last, int value)
{
   int middle;     // mid point of search
   if (first > last)  // base case
      return -1;
   middle = (first + last) / 2;
   if (array[middle] == value)
      return middle;
   if (array[middle] < value)
      return binarySearch(array, middle+1,last,value);
   else
      return binarySearch(array, first,middle-1,value);
}
```

该函数在程序 14-7 中演示。

```cpp
// This program demonstrates a recursive function that
// performs a binary search on an integer array.
#include <iostream>
using namespace std;
// Function prototype
```

![](img/b0fd593dc94af7459b788a558d2ae110_961_0.png)

## 程序 14-7（续）

```cpp
int binarySearch(const int [], int, int, int);
const int SIZE = 20;
int main()
{
   int tests[SIZE] = { 101, 142, 147, 189, 199, 207, 222,
                      234, 289, 296, 310, 319, 388, 394,
                      417, 429, 447, 521, 536, 600};
   int result; // Result of the search
   int empID; // What to search for
   cout << "Enter the Employee ID you wish to search for: ";
   cin >> empID;
   result = binarySearch(tests, 0, SIZE - 1, empID);
   if (result == -1)
      cout << "That number does not exist in the array.\n";
   else
   {
      cout << "That ID is found at element " << result;
      cout << " in the array\n";
   }
   return 0;
}
/** *************************************************************
// The binarySearch function performs a recursive binary
// search on a range of elements of an integer array. The *
// parameter first holds the subscript of the range's *
// starting element, and last holds the subscript of the *
// range's last element. The parameter value holds the *
// search value. If the search value is found, its *
// array subscript is returned. Otherwise, -1 is returned *
// indicating the value was not in the array. *
*************************************************************/
int binarySearch(const int array[], int first, int last, int value)
{
   int middle; // Mid point of search
   if (first > last) // Base case
      return -1;
   middle = (first + last)/2;
   if (array[middle]==value)
      return middle;
   if (array[middle]<value)
      return binarySearch(array, middle+1,last,value);
   else
      return binarySearch(array, first,middle-1,value);
}
```

## 程序输出（示例输入以粗体显示）

Enter the Employee ID you wish to search for: 521 [Enter] That ID is found at element 17 in the array

## 14.6 侧重于问题求解与程序设计：快速排序算法

**概念：** 快速排序算法使用递归来高效地对列表进行排序。

快速排序是一种递归排序算法，由 C. A. R. Hoare 于 1960 年发明。它非常高效，常用于对存储在数组中的项目列表进行排序。快速排序通常编写为带有三个参数的递归函数，这三个参数定义了要排序的数组的一部分。这三个参数是包含项目列表的数组 arr 以及两个下标 start 和 end，分别表示 arr 中要排序的片段的开头和结尾。我们将这三个参数写为 arr[start .. end]。要对整个数组进行排序，请将 start 设置为 0，将 end 设置为数组大小减 1。

![](img/b0fd593dc94af7459b788a558d2ae110_963_0.png)

快速排序的工作原理如下。如果 start 大于或等于 end，则要排序的 arr 片段最多只有一个元素，因此已经是有序的。在这种情况下，快速排序会立即返回。否则，快速排序通过选择 arr[start .. end] 中的一个元素作为枢轴元素，然后重新排列 arr[start .. end]，使得所有小于枢轴的项都位于枢轴左侧，所有大于或等于枢轴的项都位于枢轴右侧，从而对 arr[start .. end] 进行分区。实际上，分区步骤重新排列 arr[start .. end]，使其由子列表 1、枢轴元素和子列表 2 组成，如图 14-4 所示。

### 图 14-4

![](img/b0fd593dc94af7459b788a558d2ae110_963_1.png)

取决于选择的枢轴元素的值，两个子列表中可能有一个为空。例如，如果枢轴元素恰好是数组中的最小元素，则不会有小于枢轴的数组项，子列表 1 将为空。

请注意，一旦分区阶段完成并且出现图 14-4 所示的情况，枢轴元素就会位于正确的位置。通过对两个子列表递归应用快速排序过程，每个子列表都将被分区，将为该子列表选择的枢轴元素放置在正确的位置。该过程将持续进行，直到子列表的长度最多为一。此时，原始数组将被排序。

让我们假设有一个函数

```cpp
int partition(int arr[], int start, int end)
```

调用该函数将

- 1. 从 arr[start .. end] 中选择一个枢轴元素
- 2. 将 arr[start .. end] 重新排列为子列表 1、枢轴元素和子列表 2（参见图 14-4），使得枢轴元素位于位置 p，子列表 1 和子列表 2 分别为 arr[start .. p-1] 和 arr[p+1 .. end]，
- 3. 返回枢轴的位置 p。

然后我们可以按以下方式在 C++ 中实现快速排序：

```cpp
void quickSort(int arr[], int start, int end)
{
    if (start < end)
    {
        // Partition the array and get the pivot point
        int p = partition(arr, start, end);

        // Sort the portion before the pivot point
        quickSort(arr, start, p - 1);

        // Sort the portion after the pivot point
        quickSort(arr, p + 1, end);
    }
}
```

现在让我们考虑对数组片段 arr[start .. end] 进行分区的过程。分区算法选择 arr[start] 作为枢轴元素，然后分阶段在枢轴元素的左右两侧构建两个子列表。最初，已分区的数组部分仅由枢轴元素本身组成。实际上，初始情况将如图 14-4 所示，子列表 1 和子列表 2 为空，所有尚未添加到已分区部分的数组项都位于子列表 2 的右侧。

主要思想是一次一个元素地扩展数组的已分区部分，方法是考虑位于子列表 2 正右侧的元素 X。如果这样的 X 大于或等于枢轴，则通过保持其原位并继续考虑下一个元素，将其添加到子列表 2 的末尾。如果 X 小于枢轴元素，则通过将其放置在枢轴元素正左侧，将其添加到子列表 1 的末尾。一种方法是将 X 存储在临时位置，将子列表 2 中的每个元素向上移动一个位置，将枢轴元素向上移动一个位置，然后将 X 放入枢轴元素刚刚腾出的数组位置。这种简单的策略移动了太多数组元素，无法产生高效的算法。相反，我们可以先将 X 与枢轴元素正右侧的数组项 Y 交换，然后再将 X 与枢轴元素交换，从而更高效地将 X 放置在枢轴左侧。第一次交换将 Y（大于或等于枢轴元素）放置在子列表 2 的末尾，同时将 X 放置在与枢轴相邻的位置。第二次交换则将 X 放置在枢轴左侧。重复此过程，直到整个列表都被分区。partition 函数的代码是

```cpp
int partition(int arr[], int start, int end)
{
    // The pivot element is taken to be the element at
    // the start of the subrange to be partitioned
    int pivotValue = arr[start];
    int pivotPosition = start;

    // Rearrange the rest of the array elements to
    // partition the subrange from start to end
    for (int pos = start + 1; pos <= end; pos++)
```

