

冒泡排序首先比较数组中的前两个元素。如果元素 0 大于元素 1，则交换它们。交换后，数组如下所示

| 2 | 7 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

此过程对元素 1 和 2 重复。如果元素 1 大于元素 2，则交换它们。数组现在如下所示

| 2 | 3 | 7 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

接下来，比较元素 2 和 3。但是，在此数组中，这两个元素已经按正确顺序排列（元素 2 小于元素 3），因此不进行交换。

随着循环继续，比较元素 3 和 4。同样，因为它们已经按正确顺序排列，所以不需要交换。然而，当比较元素 4 和 5 时，必须进行交换，因为元素 4 大于元素 5。数组现在如下所示

| 2 | 3 | 7 | 8 | 1 | 9 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

此时，整个数组已被扫描。这称为排序的第一遍。请注意，最大值现在已正确放置在数组的最后一个元素中。但是，数组的其余部分尚未排序。因此，排序再次从元素 0 和 1 开始。因为它们按正确顺序排列，所以不进行交换。接下来比较元素 1 和 2，但同样，不进行交换。此过程持续到比较元素 3 和 4。因为元素 3 大于元素 4，所以交换它们。数组现在如下所示

| 2 | 3 | 7 | 1 | 8 | 9 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

请注意，此第二遍对数组元素的扫描已将第二大的数字放置在倒数第二个数组元素中。此过程将继续，排序反复遍历数组，并在每遍上至少将一个数字按顺序排列，直到数组完全排序。最终，数组将如下所示

| 1 | 2 | 3 | 7 | 8 | 9 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

以下是冒泡排序的伪代码。请注意，它使用一对嵌套循环。外层循环（do-while 循环）对排序的每遍迭代一次。内层循环（for 循环）包含在每遍中执行所有比较和所需交换的代码。如果交换了两个元素，则交换标志变量设置为 true。外层循环继续迭代，导致进行更多遍，直到它发现交换标志为 false，这意味着上一遍中没有交换任何元素。这表明数组现在已完全排序。

```
Do
    Set swap flag to false
    For count = 0 to the next-to-last array subscript
        If array[count] is greater than array[count + 1]
            Swap the contents of array[count] and array[count + 1]
            Set swap flag to true
        End If
    End For
While the swap flag is true   // A swap occurred on the previous pass.
```

以下 C++ 代码将冒泡排序实现为一个函数。参数 array 引用要排序的整数数组。参数 size 包含 array 中的元素数量。

```
void sortArray(int array[], int size)
{
    int temp;
    bool swap;

    do
    {   swap = false;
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
    } while (swap);   // Loop again if a swap occurred on this pass.
}
```

让我们更仔细地查看处理每遍比较和交换的 for 循环。以下是其起始行：

```
for (int count = 0; count < (size - 1); count++)
```

变量 count 保存数组下标。它从零开始，只要小于 size - 1 就递增。size 的值是数组中的元素数量，count 在接近此值之前停止，因为以下行将每个元素与其后的元素进行比较：

```
if (array[count] > array[count + 1])
```

当 array[count] 是倒数第二个元素时，它将与最后一个元素进行比较。如果允许 for 循环将 count 递增超过 size - 1，则数组的最后一个元素将与数组外的值进行比较。

以下是 if 语句的完整内容：

```
if (array[count] > array[count + 1])
{
    temp = array[count];
    array[count] = array[count + 1];
    array[count + 1] = temp;
    swap = true;
}
```

如果 array[count] 大于 array[count + 1]，则必须交换这两个元素。首先，将 array[count] 的内容复制到变量 temp。然后，将 array[count + 1] 的内容复制到 array[count]。当 temp（保存 array[count] 的先前内容）复制到 array[count + 1] 时，交换完成。最后，将交换标志变量设置为 true。这表明已进行交换。

程序 9-4 在完整程序中演示了冒泡排序函数。

## 程序 9-4

```
// This program uses the bubble sort algorithm to sort an array
// of integers in ascending order.
#include <iostream>
using namespace std;

// Function prototypes
void sortArray(int [], int);
void showArray(const int [], int);

int main()
{
    const int SIZE = 6;

    // Array of unsorted values
    int values[SIZE] = {7, 2, 3, 8, 9, 1};

    // Display the values
    cout << "The unsorted values are:\n";
    showArray(values, SIZE);

    // Sort the values
    sortArray(values, SIZE);

    // Display them again
    cout << "The sorted values are:\n";
    showArray(values, SIZE);
    return 0;
}
```

/***************************************************************
 *                     sortArray                     *
 * This function performs an ascending-order bubble sort on *
 * array. The parameter size holds the number of elements *
 * in the array.                                           *
***************************************************************/
void sortArray(int array[], int size)
{
   int temp;
   bool swap;

   do
   {  swap = false;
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
   } while (swap);   // Loop again if a swap occurred on this pass.
}

/***************************************************************
 *                     showArray                     *
 * This function displays the contents of array. The *
 * parameter size holds the number of elements in the array. *
***************************************************************/
void showArray(const int array[], int size)
{
   for (int count = 0; count < size; count++)
      cout << array[count] << " ";
   cout << endl;
}

## 程序输出

未排序的值为：
7 2 3 8 9 1
排序后的值为：
1 2 3 7 8 9

## 选择排序

冒泡排序对大型数组效率低下，因为通常需要反复交换数据才能将单个项目放置在其正确位置。选择排序与冒泡排序类似，每遍仅将一个项目放置在其正确位置。但是，它通常执行的交换更少，因为它会立即将项目移动到数组中的正确位置。

与任何排序一样，它可以修改为按升序或降序排序。升序排序的工作原理如下：找到数组中的最小值并将其移动到元素 0。然后找到下一个最小值并将其移动到元素 1。此过程持续进行，直到所有元素都按正确顺序排列。

让我们看看选择排序在排列以下数组元素时的工作原理：

| 5 | 7 | 2 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

选择排序从元素 0 开始扫描数组，并找到值最小的元素。然后将此元素的内容与元素 0 的内容交换。在此示例中，元素 5 中的 1 是最小值，因此它与元素 0 中的 5 交换。这完成了第一遍，数组现在如下所示

| 1 | 7 | 2 | 8 | 9 | 5 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

然后算法重复此过程，但因为元素 0 已经包含数组中的最小值，可以将其排除在过程之外。对于第二遍，算法从元素 1 开始扫描。它找到数组未排序部分中的最小值，即元素 2 中的 2。因此，元素 2 与元素 1 交换。数组现在如下所示

| 1 | 2 | 7 | 8 | 9 | 5 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

再次重复此过程，但这次扫描从元素 2 开始。算法将发现元素 5 包含下一个最小值，并将此元素的内容与元素 2 的内容交换，导致数组如下所示

| 1 | 2 | 5 | 8 | 9 | 7 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

接下来，扫描从元素 3 开始。其内容与元素 5 的内容交换，导致数组如下所示

| 1 | 2 | 5 | 7 | 9 | 8 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

此时，只剩下两个元素需要排序。算法发现元素 5 中的值小于元素 4 中的值，因此交换这两个元素。这使数组处于最终排列：

| 1 | 2 | 5 | 7 | 8 | 9 |
|---|---|---|---|---|---|
| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |

