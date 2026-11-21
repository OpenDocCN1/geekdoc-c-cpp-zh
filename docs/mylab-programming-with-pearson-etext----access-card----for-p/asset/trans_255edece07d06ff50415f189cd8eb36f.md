

## 显示 7.11 选择排序

| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
|---|---|---|---|---|---|---|---|---|---|
| 8 | 6 | 10 | 2 | 16 | 4 | 18 | 14 | 12 | 20 |
| 2 | 6 | 10 | 8 | 16 | 4 | 18 | 14 | 12 | 20 |
| 2 | 4 | 10 | 8 | 16 | 6 | 18 | 14 | 12 | 20 |

排序进行时，数组的开头元素会被设置为正确的排序值。数组的已排序部分通过从数组未排序端逐个添加元素而增长。请注意，算法不需要对最后一个索引变量 a[9] 的值做任何处理。这是因为一旦其他元素被正确定位，a[9] 也必须具有正确的值。毕竟，a[9] 的正确值是剩余待移动的最小值，而唯一剩余待移动的值就是已经位于 a[9] 中的值。

函数 sort 的定义（包含在演示程序中）如显示 7.12 所示。sort 使用函数 index_of_smallest 来查找数组未排序端中最小元素的索引，然后执行交换操作，将该元素移入数组的已排序部分。

函数 swap_values（如显示 7.12 所示）用于交换索引变量的值。例如，以下调用将交换 a[0] 和 a[3] 的值：

```
swap_values(a[0], a[3]);
```

函数 swap_values 在第 5 章中已解释。

## 显示 7.12 对数组进行排序（第 1 部分，共 2 部分）

```
//Tests the procedure sort.
#include <iostream>
using namespace std;

void fill_array(int a[], int size, int&number_used);
//Precondition: size is the declared size of the array a.
//Postcondition: number_used is the number of values stored in a.
//a[0] through a[number_used - 1] have been filled with
//nonnegative integers read from the keyboard.

void sort(int a[], int number_used);
//Precondition: number_used <= declared size of the array a.
//The array elements a[0] through a[number_used - 1] have values.
//Postcondition: The values of a[0] through a[number_used - 1]
//have been rearranged so that a[0] <= a[1] <= ... <= a[number_used - 1].

void swap_values(int& v1, int& v2);
//Interchanges the values of v1 and v2.

int index_of_smallest(const int a[], int start_index, int number_used);
//Precondition: 0 <= start_index < number_used. Referenced array elements have
//values.
//Returns the index i such that a[i] is the smallest of the values
//a[start_index], a[start_index + 1], ..., a[number_used - 1].

int main( )
{
    using namespace std;
    cout << "This program sorts numbers from lowest to highest.\n";

    int sample_array[10], number_used;
    fill_array(sample_array, 10, number_used);
    sort(sample_array, number_used);

    cout << "In sorted order the numbers are:\n";
    for (int index = 0; index < number_used; index++)
        cout << sample_array[index] << "  ";
    cout << endl;

    return 0;
}

//Uses iostream:
void fill_array(int a[], int size, int&number_used)
```

<fill_array 的其余定义在显示 7.9 中给出>

```
void sort(int a[], int number_used)
{
    int index_of_next_smallest;
    for (int index = 0; index < number_used - 1; index++)
```

## 显示 7.12 对数组进行排序（第 2 部分，共 2 部分）

```
//Place the correct value in a[index]:
index_of_next_smallest =
   index_of_smallest(a, index, number_used);
swap_values(a[index], a[index_of_next_smallest]);
//a[0] <= a[1] <= ...<= a[index] are the smallest of the original array
//elements. The rest of the elements are in the remaining positions.
}
}
```

```
void swap_values(int& v1, int& v2)
{
   int temp;
   temp = v1;
   v1 = v2;
   v2 = temp;
}
```

```
int index_of_smallest(const int a[], int start_index, int number_used)
{
   int min = a[start_index],
       index_of_min = start_index;
   for (int index = start_index + 1; index < number_used; index++)
      if (a[index] < min)
      {
         min = a[index];
         index_of_min = index;
      } //min is the smallest of a[start_index] through a[index]
   return index_of_min;
}
```

### 示例对话

本程序将数字从低到高排序。
最多输入 10 个非负整数。
用负数标记列表的末尾。
80 30 50 70 60 90 20 30 40 -1
按排序顺序，数字如下：
20 30 30 40 50 60 70 80 90

## 编程示例 冒泡排序

![](img/5a11fc34633840a56950175c34ea4b9c_451_0.png)

我们刚才描述的选择排序算法并非对数组进行排序的唯一方法。事实上，计算机科学家已经设计出了大量排序算法！其中一些算法比其他算法更高效，而一些仅适用于特定类型的数据。冒泡排序是一种简单且通用的排序算法，与选择排序相似。

如果使用冒泡排序将数组按升序排序，则最大值会被依次“冒泡”到数组末尾。例如，如果我们从由以下整数组成的未排序数组开始：

初始数组：{3, 10, 9, 2, 5}

第一趟之后，我们将最大值 10 移到了数组末尾：

第一趟之后：{3, 9, 2, 5, 10}

第二趟将第二大的值 9 移到数组倒数第二个索引处：

第二趟之后：{3, 2, 5, 9, 10}

第三趟将第三大的值 5 移到数组倒数第三个索引处（它已经在那里）：

第三趟之后：{2, 3, 5, 9, 10}

第四趟将第四大的值 3 移到数组倒数第四个索引处（它已经在那里）：

第四趟之后：{2, 3, 5, 9, 10}

此时算法完成。数组开头处的剩余数字无需检查，因为它是仅剩的数字，且必定是最小值。要设计基于冒泡排序的程序，请注意我们将最大项放在索引 length-1 处，第二大项放在 length-2 处，下一项放在 length-3 处，以此类推。这对应于一个从数组索引 length-1 开始并倒计数到索引 1 的循环。我们不需要包含索引 0，因为那里将包含最小元素。实现循环的一种方法是使用以下代码，其中变量 i 对应目标索引：

```
for (int i = length-1; i > 0; i--)
```

冒泡排序中“冒泡”部分发生在此循环的每次迭代内部。冒泡步骤包含另一个循环，用于将最大数移动到数组中的索引 i。首先，索引 0 到索引 i 之间的最大数会被冒泡到索引 i。我们通过比较索引 0 处的数字与索引 1 处的数字来启动冒泡过程。如果索引 0 处的数字大于索引 1 处的数字，则交换这两个值，最终使最大数位于索引 1。如果索引 0 处的数字小于或等于索引 1 处的数字，则不执行任何操作。从以下未排序数组开始：

初始数组：{3, 10, 9, 2, 5}

冒泡过程的第一步将比较 3 和 10。由于 10 > 3，什么都不发生，最终结果是数字 10 位于索引 1：

步骤 1 之后：{3, 10, 9, 2, 5}

该过程针对逐渐增大的值重复，直到达到 i。第二步将比较索引 1 和 2 处的数字，即值 10 和 9。由于 10 大于 9，我们交换这两个数字，得到以下结果：

步骤 2 之后：{3, 9, 10, 2, 5}

该过程再重复两次：

步骤 3 之后：{3, 9, 2, 10, 5}

步骤 4 之后：{3, 9, 2, 5, 10}

这结束了冒泡排序算法的第一次迭代。我们已将最大数冒泡到数组末尾。下一次迭代将把第二大的数冒泡到倒数第二个位置，以此类推，其中变量 i 表示被冒泡数字的目标索引。如果使用变量 j 来引用被冒泡项的索引，则循环代码如下：

```
for (int i = length-1; i > 0; i--)
for (int j = 0; j < i; j++)
```

在循环内部，我们必须比较索引 j 和索引 j+1 处的项。较大的项应移动到索引 j+1。完整的算法如下所示，完整示例在显示 7.13 中。

```
for (int i = length-1; i > 0; i--)
for (int j = 0; j < i; j++)
if (arr[j] > arr[j+1])
{
int temp = arr[j+1];
arr[j+1] = arr[j];
arr[j] = temp;
}
```

