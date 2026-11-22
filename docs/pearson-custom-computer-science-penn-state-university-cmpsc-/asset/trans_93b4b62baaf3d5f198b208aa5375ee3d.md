

- 3. 对于包含 20,000 个元素的数组，二分查找最多会执行多少次比较？

- 4. 如果对数组执行线性查找，且已知某些项目被查找的频率高于其他项目，如何重新排列数组的内容以提高查找的平均性能？

## 软件工程聚焦：排序算法简介

### 概念：排序算法用于将数据排列成某种顺序。

通常，数组中的数据必须按某种顺序排序。例如，客户列表通常按字母顺序排序。学生成绩可能按从高到低排序。产品代码可以排序，以便相同颜色的所有产品存储在一起。要对数组中的数据进行排序，程序员必须使用合适的排序算法。排序算法是一种扫描数组并将其内容重新排列成特定顺序的技术。本节将介绍两种简单的排序算法：冒泡排序和选择排序。

## 冒泡排序

冒泡排序是一种以升序或降序排列数据的简单方法。如果数组按升序排序，则表示数组中的值从低到高存储。如果值按降序排序，则从高到低存储。让我们看看如何使用冒泡排序将以下数组的元素按升序排列：

| 7 | 2 | 3 | 8 | 9 | 1 |
| --- | --- | --- | --- | --- | --- |
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

冒泡排序首先比较数组中的前两个元素。如果元素 0 大于元素 1，则交换它们。交换后，上面所示的数组将变为：

| 2 | 7 | 3 | 8 | 9 | 1 |
| --- | --- | --- | --- | --- | --- |
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

此方法对元素 1 和 2 重复。如果元素 1 大于元素 2，则交换它们。上面的数组将变为：

| 2 | 3 | 7 | 8 | 9 | 1 |
| --- | --- | --- | --- | --- | --- |
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

接下来，比较元素 2 和 3。在此数组中，这两个元素已经按正确顺序排列（元素 2 小于元素 3），因此不进行交换。

随着循环继续，比较元素 3 和 4。同样，不需要交换，因为它们已经按正确顺序排列。

然而，当比较元素 4 和 5 时，必须进行交换，因为元素 4 大于元素 5。数组现在显示为：

| 2 | 3 | 7 | 8 | 1 | 9 |
| --- | --- | --- | --- | --- | --- |
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

此时，整个数组已被扫描，但其内容尚未完全按正确顺序排列。因此，排序从元素 0 和 1 重新开始。因为这两个元素按正确顺序排列，所以不进行交换。接下来比较元素 1 和 2，但同样不进行交换。此过程持续到比较元素 3 和 4。因为元素 3 大于元素 4，所以交换它们。数组现在显示为：

| 2 | 3 | 7 | 1 | 8 | 9 |
| --- | --- | --- | --- | --- | --- |
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

到现在，你应该能看到排序最终会使元素按正确顺序排列。排序会反复遍历数组，直到不再进行任何交换。最终，数组将显示为：

| 1 | 2 | 3 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- |
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

以下是冒泡排序的伪代码：

```
Do
    Set swap flag to false.
    For count is set to each subscript in array from 0 through the
        next-to-last subscript
        If array[count] is greater than array[count + 1]
            Swap the contents of array[count] and array[count + 1].
            Set swap flag to true.
        End If.
    End For.
While any elements have been swapped.
```

以下 C++ 代码将冒泡排序实现为一个函数。参数 array 是要排序的整数数组。size 包含数组中元素的数量。

```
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
```

函数内部是一个嵌套在 do-while 循环中的 for 循环。for 循环遍历整个数组，将每个元素与其邻居进行比较，并在必要时交换它们。每当交换两个元素时，标志变量 swap 就会设置为 true。

for 循环必须反复执行，直到它能够遍历整个数组而无需进行任何交换。这就是为什么它嵌套在 do-while 循环中的原因。do-while 循环将 swap 设置为 false，然后执行 for 循环。如果 for 循环完成后 swap 被设置为 true，则 do-while 循环重复。

以下是 for 循环的起始行：

```
for (int count = 0; count < size - 1; count++)
```

变量 count 保存数组下标值。它从零开始，只要小于 size - 1 就会递增。size 的值是数组中元素的数量，count 在接近此值之前停止，因为下一行将每个元素与其后面的元素进行比较：

```
if (array[count] > array[count + 1])
```

当 array[count] 是倒数第二个元素时，它将与最后一个元素进行比较。如果允许 for 循环将 count 递增超过 size - 1，则数组中的最后一个元素将与数组外部的值进行比较。

让我们完整查看 if 语句：

```
if (array[count] > array[count + 1])
{
    temp = array[count];
    array[count] = array[count + 1];
    array[count + 1] = temp;
    swap = true;
}
```

如果 array[count] 大于 array[count + 1]，则必须交换这两个元素。首先，将 array[count] 的内容复制到变量 temp。然后，将 array[count + 1] 的内容复制到 array[count]。当 temp 的内容（array[count] 的先前内容）复制到 array[count + 1] 时，交换完成。最后，将标志变量 swap 设置为 true。这表示已进行交换。

程序 4 在完整程序中演示了冒泡排序函数。

## 程序 4

```
// This program uses the bubble sort algorithm to sort an
// array in ascending order.
#include <iostream>
using namespace std;

// Function prototypes
void sortArray(int [], int);
void showArray(const int [], int);

int main()
{
    // Array of unsorted values
    int values[6] = {7, 2, 3, 8, 9, 1};

    // Display the values.
    cout << "The unsorted values are: \n";
    showArray(values, 6);

    // Sort the values.
    sortArray(values, 6);

    // Display them again.
    cout << "The sorted values are: \n";
    showArray(values, 6);
    return 0;
}

//**************************************************************
// Definition of function sortArray *
// This function performs an ascending order bubble sort on *
// array. size is the number of elements in the array. *
//**************************************************************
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

//**************************************************************
// Definition of function showArray. *
// This function displays the contents of array. size is the *
// number of elements. *
//**************************************************************

