

第 \( i^{th} \) 次迭代，最小的 \( i \) 个值将按递增顺序排列在前 \( i \) 个数组元素中。

### 第一次迭代

第 32–33 行声明并初始化名为 data 的数组，其值如下：

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| 34 | 56 | 4 | 10 | 77 | 51 | 93 | 30 | 5 | 52 |

选择排序首先确定数组中的最小值（4），它位于元素 2。算法将 4 与元素 0（34）中的值交换，结果为

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| 4 | 56 | 34 | 10 | 77 | 51 | 93 | 30 | 5 | 52 |

### 第二次迭代

算法然后确定剩余元素（除 4 以外的所有元素）中的最小值，即 5，包含在元素 8 中。程序将 5 与元素 1 中的 56 交换，结果为

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| 4 | 5 | 34 | 10 | 77 | 51 | 93 | 30 | 56 | 52 |

### 第三次迭代

在第三次迭代中，程序确定下一个最小值 10，并将其与元素 2（34）中的值交换。

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| 4 | 5 | 10 | 34 | 77 | 51 | 93 | 30 | 56 | 52 |

该过程持续进行，直到数组完全排序。

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| 4 | 5 | 10 | 30 | 34 | 51 | 52 | 56 | 77 | 93 |

第一次迭代后，最小元素位于第一个位置；第二次迭代后，两个最小元素按顺序位于前两个位置，以此类推。

### 函数模板 selectionSort

函数模板 selectionSort 在第 13–26 行执行排序。循环迭代 size - 1 次。第 15 行声明并初始化变量 indexOfSmallest，它存储数组未排序部分中最小元素的索引。第 18–20 行遍历剩余数组元素。对于每个元素，第 19 行将当前元素的值与 indexOfSmallest 处的值进行比较。如果当前元素更小，第 20 行将当前元素的索引赋给 indexOfSmallest。当此循环结束时，indexOfSmallest 包含数组中剩余最小元素的索引。然后，第 23–25 行交换位置 i 和 indexOfSmallest 处的元素，使用临时变量 hold 存储 items[i] 的值，同时将该元素赋为 items[indexOfSmallest]。

### 选择排序的效率

选择排序算法迭代 n - 1 次，每次将最小的剩余元素交换到其排序位置。查找最小的剩余元素在第一次迭代中需要 n - 1 次比较，第二次迭代中需要 n - 2 次，然后是 n - 3，..., 3, 2, 1。这总共产生 n(n - 1)/2 或 (n^2 - n)/2 次比较。在 Big O 表示法中，较小的项被舍弃且常数被忽略，剩下 Big O 为 O(n^2)。我们能开发出比 O(n^2) 性能更好的排序算法吗？

## 20.3.3 归并排序（递归实现）

归并排序是一种高效的排序算法，但在概念上比插入排序和选择排序更复杂。归并排序算法通过将数组分割为两个大小相等的子数组，对每个子数组进行排序，然后将它们合并为一个更大的数组来对数组进行排序。当元素数量为奇数时，算法创建两个子数组，使其中一个比另一个多一个元素。

归并排序通过查看每个子数组的第一个元素（也是该子数组中的最小元素）来执行合并。归并排序取其中最小的一个，并将其放入合并后排序数组的第一个元素。如果子数组中仍有元素，归并排序会查看该子数组中的第二个元素（现在是剩余的最小元素），并将其与另一个子数组的第一个元素进行比较。归并排序继续此过程，直到合并后的数组填满。一旦子数组没有更多元素，合并就会将另一个数组的剩余元素复制到合并后的数组中。

### 合并示例

假设算法已经合并了较小的数组以创建排序后的数组 A：

| | | | | |
|---|---|---|---|---|
| 4 | 10 | 34 | 56 | 77 |

和 B：

| | | | | |
|---|---|---|---|---|
| 5 | 30 | 51 | 52 | 93 |

归并排序将这些数组合并为一个排序数组。A 中的最小值是 4（位于 A 的第 0 个元素）。B 中的最小值是 5（位于 B 的第 0 个元素）。为了确定较大数组中的最小元素，算法比较 4 和 5。来自 A 的值较小，因此 4 成为合并后数组中第一个元素的值。算法继续比较 10（A 中第二个元素的值）和 5（B 中第一个元素的值）。来自 B 的值较小，因此 5 成为较大数组中第二个元素的值。算法继续比较 10 和 30，10 成为数组中第三个元素的值，以此类推。

### 递归实现

我们的归并排序实现是递归的。基本情况是包含一个元素的数组。这样的数组当然是已排序的，因此当归并排序用于一个元素的数组时会立即返回。递归步骤将两个或更多元素的数组分割为两个大小相等的子数组，递归地对每个子数组进行排序，然后将它们合并为一个更大的已排序数组。[同样，如果元素数量为奇数，一个子数组比另一个多一个元素。]

### 演示归并排序

图 20.6 实现并演示了归并排序算法。在程序执行过程中，我们使用函数模板 displayElements（第 10–21 行）来显示当前正在分割和合并的数组部分。函数模板 mergeSort（第 24–49 行）和 merge（第 52–98 行）实现了归并排序算法。函数 main（第 100–125 行）创建一个数组，用随机整数填充它，执行算法（第 120 行）并显示排序后的数组。该程序的输出显示归并排序执行的分割和合并，展示了算法每个步骤的排序进度。

```
// Fig. 20.6: Fig20_06.cpp
// Sorting an array into ascending order with merge sort.
#include <array>
#include <ctime>
#include <iostream>
#include <random>
using namespace std;

// display array elements from index low through index high
template < typename T, size_t size >
void displayElements( const array< T, size > &items,
size_t low, size_t high )
{
for ( size_t i = 0; i < items.size() && i < low; ++i )
cout << ""; // display spaces for alignment

for ( size_t i = low; i < items.size() && i <= high; ++i )
cout << items[ i ] << " "; // display element

cout << endl;
} // end function displayElements

// split array, sort subarrays and merge subarrays into sorted array
template < typename T, size_t size >
void mergeSort( array< T, size > &items, size_t low, size_t high )
{
// test base case; size of array equals 1
if ( ( high - low ) >= 1 ) // if not base case
{
int middle1 = ( low + high ) / 2; // calculate middle of array
int middle2 = middle1 + 1; // calculate next element over

// output split step
cout << "split: ";
displayElements( items, low, high );
cout << endl;
displayElements( items, low, middle1 );
cout << endl;
displayElements( items, middle2, high );
cout << endl;

// split array in half; sort each half (recursive calls)
mergeSort( items, low, middle1 ); // first half of array
mergeSort( items, middle2, high ); // second half of array

// merge two sorted arrays after split calls return
merge( items, low, middle1, middle2, high );
} // end if
} // end function mergeSort

```

```
// merge two sorted subarrays into one sorted subarray
template < typename T, size_t size >
void merge( array< T, size > &items,
size_t left, size_t middle1, size_t middle2,
size_t right )
{
size_t leftIndex = left; // index into left subarray
size_t rightIndex = middle2; // index into right subarray
size_t combinedIndex = left; // index into temporary working array
array< T, size > combined; // working array

// output two subarrays before merging
cout << "<merge: ";
displayElements( items, left, middle1 );
cout << " ";
displayElements( items, middle2, right );
cout << endl;

// merge arrays until reaching end of either
while ( leftIndex < middle1 && rightIndex < right )
{
// place smaller of two current elements into result
// and move to next space in array
if ( items[ leftIndex ] < items[ rightIndex ] )
combined[ combinedIndex++ ] = items[ leftIndex++ ];
else
combined[ combinedIndex++ ] = items[ rightIndex++ ];
} // end while

if ( leftIndex == middle2 ) // if at end of left array
{
while ( rightIndex < right ) // copy rest of right array
combined[ combinedIndex++ ] = items[ rightIndex++ ];
} // end if
else // at end of right array
{
while ( leftIndex < middle1 ) // copy in rest of left array
combined[ combinedIndex++ ] = items[ leftIndex++ ];
} // end else

// copy values back into original array
for ( size_t i = left; i < right; ++i )
items[ i ] = combined[ i ];

// output merged array
cout << " ";
displayElements( items, left, right );
cout << endl;
} // end function merge

int main()
{
// use the default random-number generation engine to produce
// uniformly distributed pseudorandom int values from 10 to 99
```

图 20.6 将数组按升序排列的归并排序。（第 2 部分，共 4 部分）。

