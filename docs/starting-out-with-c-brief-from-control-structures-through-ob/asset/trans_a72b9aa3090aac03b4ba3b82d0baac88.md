

## 程序 8-4（续）

```
// Display them again.
cout << "The sorted values are:\n";
showArray(values, 6);
return 0;
}
//***************************************************************
// Definition of function sortArray
// This function performs an ascending order bubble sort on
// array. size is the number of elements in the array.
//***************************************************************

void sortArray(int array[], int size)
{
bool swap;
int temp;

do
{
swap = false;
for (int count = 0; count < (size - 1); count++)
{
if (array[count] > array[count + 1])
{
temp = array[count];
array[count] = array[count + 1];
array[count + 1] = temp;
swap = true;
}
}
} while (swap);
}
//***************************************************************
// Definition of function showArray.
// This function displays the contents of array. size is the
// number of elements.
//***************************************************************

void showArray(int array[], int size)
{
for (int count = 0; count < size; count++)
cout << array[count] << " ";
cout << endl;
}
```

## 程序输出

The unsorted values are:
7 2 3 8 9 1
The sorted values are:
1 2 3 7 8 9

## 选择排序

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_494_0.png)

冒泡排序在处理大型数组时效率低下，因为数据项每次只能移动一个元素。然而，选择排序通常执行的交换次数更少，因为它会立即将数据项移动到数组中的最终位置。其工作原理如下：找到数组中的最小值并将其移动到元素 0，然后找到下一个最小值并将其移动到元素 1。此过程持续进行，直到所有元素都被放置到正确的顺序中。

让我们看看选择排序在对以下数组元素排序时是如何工作的：

| 5 | 0 | 7 | 2 | 8 | 9 | 1 |
|---|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

选择排序从元素 0 开始扫描数组，并找到值最小的元素。随后将该元素的内容与元素 0 的内容进行交换。在本示例中，元素 5 中存储的 1 与元素 0 中存储的 5 交换。交换后，数组将显示为

| 1 | 7 | 2 | 8 | 9 | 5 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

算法随后重复该过程，但由于元素 0 已经包含数组中的最小值，因此可以将其排除在过程之外。此次，算法从元素 1 开始扫描。在本示例中，元素 2 的内容与元素 1 的内容交换。数组将显示为

| 1 | 2 | 7 | 8 | 9 | 5 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

过程再次重复，但此次扫描从元素 2 开始。算法将发现元素 5 包含下一个最小值。该元素的内容与元素 2 的内容交换，导致数组显示为

| 1 | 2 | 5 | 8 | 9 | 7 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

接下来，扫描从元素 3 开始。其内容与元素 5 的内容交换，导致数组显示为

| 1 | 2 | 5 | 7 | 9 | 8 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

此时仅剩两个元素需要排序。算法发现元素 5 中的值小于元素 4 中的值，因此交换这两个元素。这使数组达到最终排列：

| 1 | 2 | 5 | 7 | 8 | 9 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

以下是选择排序算法的伪代码：

```
For startScan is set to each subscript in array from 0 through the
    next-to-last subscript
    Set index variable to startScan.
    Set minIndex variable to startScan.
    Set minValue variable to array[startScan].
    For index is set to each subscript in array from (startScan + 1)
        through the last subscript
        If array[index] is less than minValue
            Set minValue to array[index].
            Set minIndex to index.
        End If.
    End For.
    Set array[minIndex] to array[startScan].
    Set array[startScan] to minValue.
End For.
```

以下 C++ 代码在一个函数中实现了选择排序。它接受两个参数：array 和 size。array 是一个整数数组，size 是数组中的元素个数。该函数使用选择排序将数组中的值按升序排列。

```
void selectionSort(int array[], int size)
{
    int startScan, minIndex, minValue;
    for (startScan = 0; startScan < (size - 1); startScan++)
    {
        minIndex = startScan;
        minValue = array[startScan];
        for(int index = startScan + 1; index < size; index++)
        {
            if (array[index] < minValue)
            {
                minValue = array[index];
                minIndex = index;
            }
        }
    }
}
```

函数内部包含两个 for 循环，一个嵌套在另一个之中。内部循环从 array[startScan + 1] 开始遍历数组，搜索值最小的元素。找到该元素后，其下标存储在变量 minIndex 中，其值存储在 minValue 中。随后外部循环将该元素的内容与 array[startScan] 交换，并递增 startScan。此过程重复进行，直到每个元素的内容都被移动到其正确位置。

程序 8-5 在一个完整的程序中演示了选择排序函数。

## 程序 8-5

```
// This program uses the selection sort algorithm to sort an
// array in ascending order.
#include <iostream>
using namespace std;

// Function prototypes
void selectionSort(int [], int);
void showArray(int [], int);

int main()
{
   // Define an array with unsorted values
   const int SIZE = 6;
   int values[SIZE] = {5, 7, 2, 8, 9, 1};

   // Display the values.
   cout << "The unsorted values are\n";
   showArray(values, SIZE);

   // Sort the values.
   selectionSort(values, SIZE);

   // Display the values again.
   cout << "The sorted values are\n";
   showArray(values, SIZE);
   return 0;
}

////////////////////////////////////////////////////////////
// Definition of function selectionSort. *
// This function performs an ascending order selection sort on *
// array. size is the number of elements in the array. *
////////////////////////////////////////////////////////////

void selectionSort(int array[], int size)
{
   int startScan, minIndex, minValue;

   for (startScan = 0; startScan < (size - 1); startScan++)
   {
      minIndex = startScan;
      minValue = array[startScan];
      for(int index = startScan + 1; index < size; index++)
      {
         if (array[index] < minValue)
         {
            minValue = array[index];
            minIndex = index;
         }
      }
      array[minIndex] = array[startScan];
      array[startScan] = minValue;
   }
}

//////////////////////////////////////////////////////////////
// Definition of function showArray.
// This function displays the contents of array. size is the
// number of elements.
//////////////////////////////////////////////////////////////
void showArray(int array[], int size)
{
   for (int count = 0; count < size; count++)
      cout << array[count] << " ";
   cout << endl;
}
```

## 程序输出

The unsorted values are
5 7 2 8 9 1
The sorted values are
1 2 5 7 8 9

## 8.4 侧重问题求解与程序设计：案例研究

与之前的案例研究一样，这是为德梅特里斯领导中心开发的一个程序。请回顾，DLC, Inc. 出版书籍、DVD 和音频 CD。（有关产品完整列表，包括标题、描述、产品编号和价格，请参见表 8-1。）表 8-4 显示了过去六个月每种产品销售的单位数量。

## 表 8-4

| 产品编号 | 销售数量 |
|---|---|
| 914 | 842 |
| 915 | 416 |
| 916 | 127 |
| 917 | 514 |
| 918 | 437 |
| 919 | 269 |
| 920 | 97 |
| 921 | 492 |
| 922 | 212 |

