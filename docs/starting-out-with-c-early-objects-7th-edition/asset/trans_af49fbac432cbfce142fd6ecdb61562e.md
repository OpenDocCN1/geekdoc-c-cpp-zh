

在一次遍历中执行所有比较和所需的交换。如果两个元素被交换，交换标志变量将被设置为 true。外层循环将继续迭代，导致进行额外的遍历，除非交换标志为 false，这意味着上一次遍历中没有交换任何元素。这表明数组现在已完全排序。

```
Do
    Set swap flag to false
    For count = 0 to (size - 2) // compare each array element
        If the array element at array[count] is greater than the array element at array[count + 1]
        Swap the contents of array[count] and array[count + 1]
        Set swap flag to true
    End For
Until the swap flag is false // a swap occurred on the previous pass
```

以下 C++ 代码将冒泡排序实现为一个函数。参数 array 引用要排序的整数数组。参数 size 包含数组中元素的数量。

```
void bubbleSort(int array[], int size)
{
    int temp;
    bool swap;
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

让我们更仔细地查看处理一次遍历期间比较和交换的 for 循环。以下是其起始行：

```
for (int count = 0; count < (size - 1); count++)
```

变量 count 保存数组下标。它从零开始，只要小于 size - 1 就会递增。size 的值是数组中的元素数量，count 在接近此值之前停止，因为以下行将每个元素与其后的元素进行比较：

```
if (array[count] > array[count + 1])
```

当 `array[count]` 是倒数第二个元素时，它将与最后一个元素进行比较。如果允许 for 循环将 count 递增超过 size - 1，则数组中的最后一个元素将与数组外的值进行比较。

以下是 `if` 语句的完整内容：

```
if (array[count] > array[count + 1])
{
    temp = array[count];
    array[count] = array[count + 1];
    array[count + 1] = temp;
}
```

如果 `array[count]` 大于 `array[count + 1]`，则必须交换这两个元素。首先，将 `array[count]` 的内容复制到变量 `temp`。然后，将 `array[count + 1]` 的内容复制到 `array[count]`。当 `temp`（保存 `array[count]` 之前的内容）被复制到 `array[count + 1]` 时，交换完成。最后，将 `swap` 标志变量设置为 `true`。这表明已进行交换。

程序 9-4 在完整程序中演示了冒泡排序函数。

Program 9-4

```
// This program uses the bubble sort algorithm to sort an array
// of integers in ascending order.
#include <iostream>
using namespace std;

// Function prototypes
void bubbleSortArray(int [], int);
void showArray(const int [], int);

int main()
{
    const int SIZE = 6;
    int values[SIZE] = {9, 2, 0, 11, 5};
    // Display the values
    cout << "The unsorted values are:\n";
    showArray(values, SIZE);
    // Sort the values
    bubbleSortArray(values, SIZE);
    // Display the values
    cout << "The sorted values are:\n";
    showArray(values, SIZE);
    return 0;
}

//******************************************************************
// Definition of function bubbleSortArray. *
// This function performs an ascending-order bubble sort on *
// array. The parameter size holds the number of elements *
// in the array. *
//******************************************************************
void bubbleSortArray(int array[], int size)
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

/********************************************************************
* Definition of function displayArray. *
* This function displays the contents of array. The *
* parameter size holds the number of elements in the array. *
********************************************************************/
void displayArray(const int array[], int size)
{
    for (int count = 0; count < size; count++)
        cout << array[count] << " ";
    cout << endl;
}
```

程序输出
未排序的值为：
7 2 3 8 9 1
排序后的值为：
1 2 3 7 8 9

## 选择排序

冒泡排序对于大型数组效率较低，因为它比其他排序算法造成更多的数据移动。要将单个项目放置在其正确位置，选择排序（如同冒泡排序）在每次遍历中仅将一个项目放置在其正确位置。然而，它通常执行更少的交换，因为它会立即将项目移动到数组中的正确位置。与任何排序一样，它可以修改为以降序以及升序进行排序。升序排序的工作原理如下：找到数组中最小的值并将其移动到元素 0。然后找到下一个最小的值并将其移动到元素 1。此过程持续进行，直到所有元素都按正确顺序排列。

让我们看看选择排序在排列以下数组元素时的工作原理：

| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |
|-----------|-----------|-----------|-----------|-----------|-----------|
| 5         | 7         | 2         | 8         | 9         | 1         |

选择排序扫描数组，从元素 0 开始，找到值最小的元素。该元素的内容与元素 0 的内容交换。在此示例中，包含值 1 的元素是最小值，因此它与存储在元素 0 中的 5 进行交换。这完成了第一次遍历，数组现在显示为

| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |
|-----------|-----------|-----------|-----------|-----------|-----------|
| 1         | 7         | 2         | 8         | 9         | 5         |

然后算法重复该过程，但由于元素 0 已经包含数组中最小的值，因此可以将其排除在过程之外。对于第二次遍历，算法从元素 1 开始扫描并在元素 2 处找到最小值。包含值 2 的元素位于元素 2。随后，元素 2 与元素 1 交换。数组现在显示为

| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |
|-----------|-----------|-----------|-----------|-----------|-----------|
| 1         | 2         | 7         | 8         | 9         | 5         |

再次重复该过程，但这次扫描从元素 2 开始。算法将发现元素 5 包含下一个最小值，并将交换该元素的内容与元素 2 的内容，导致数组显示为

| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |
|-----------|-----------|-----------|-----------|-----------|-----------|
| 1         | 2         | 5         | 8         | 9         | 7         |

接下来，扫描从元素 3 开始。其内容与元素 5 的内容交换，导致数组显示为：

| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |
|-----------|-----------|-----------|-----------|-----------|-----------|
| 1         | 2         | 5         | 7         | 8         | 9         |

此时只剩下两个元素需要排序。算法发现元素 5 中的值小于元素 4 中的值，因此交换这两个元素。这使数组达到最终排列：

| 元素 0 | 元素 1 | 元素 2 | 元素 3 | 元素 4 | 元素 5 |
|-----------|-----------|-----------|-----------|-----------|-----------|
| 1         | 2         | 5         | 7         | 8         | 9         |

以下是选择排序算法的伪代码：

```
for counter = 0 to the next-to-last array subscript
    set index to counter
    set minValue to array[counter]
    for count = counter + 1 to the last subscript in
        the array
        if array[count] is less than minValue
            set minValue to array[count]
            set index to count
    End If
    Next count
    call swap(array[counter], array[index])
    set array[index] to minValue
Next counter
```

以下 C++ 代码实现了选择排序函数。它接受两个参数：array 和 size。参数 array 是整数数组，size 是数组中元素的数量。该函数使用选择排序将数组中的值按升序排列。

