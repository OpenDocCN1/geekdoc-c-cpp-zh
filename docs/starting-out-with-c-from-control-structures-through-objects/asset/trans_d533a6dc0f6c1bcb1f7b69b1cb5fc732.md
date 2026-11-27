

- 程序还应为用户提供一个选项，以查看已售出座位数、每行可用座位数以及整个礼堂可用座位数的列表。

*输入验证：* 出售门票时，不接受不存在的行号或座位号。当有人请求特定座位时，程序应确保该座位可用后再出售。

- 8.1 关注软件工程：搜索算法简介
- 8.2 关注问题求解与程序设计：案例研究
- 8.3 关注软件工程：排序算法简介
- 8.4 关注问题求解与程序设计：案例研究
- 8.5 如果你打算继续学习计算机科学：排序和搜索向量

## 搜索和排序数组

### 关注软件工程：搜索算法简介

**概念：** 搜索算法是在较大的数据集合中定位特定项目的方法。本节讨论两种用于搜索数组内容的算法。

程序不仅通常用于存储和处理数组中的数据，还用于在数组中搜索特定项目。本节将向你展示两种搜索数组的方法：线性搜索和二分搜索。每种方法都有其优缺点。

#### 线性搜索

线性搜索是一种非常简单的算法。有时也称为顺序搜索，它使用循环从第一个元素开始依次遍历数组。它将每个元素与要搜索的值进行比较，并在找到该值或到达数组末尾时停止。如果要搜索的值不在数组中，算法将一直搜索到数组末尾而未找到。

下面是执行线性搜索的函数的伪代码：

```
Set found to false.
Set position to -1.
Set index to 0.
While found is false and index < number of elements
    If list[index] is equal to search value
        found = true.
        position = index.
    End If
    Add 1 to index.
End While.
Return position.
```

下面显示的 searchList 函数是用于对整数数组执行线性搜索的 C++ 代码示例。数组 list 最多包含 numElems 个元素，程序会在其中搜索 value 中存储的数字。如果找到该数字，则返回其数组下标。否则，返回 -1 表示该值未出现在数组中。

```
int searchList(const int list[], int numElems, int value)
{
   int index = 0;       // Used as a subscript to search array
   int position = -1;   // To record position of search value
   bool found = false;  // Flag to indicate if the value was found

   while (index < numElems && !found)
   {
      if (list[index] == value)     // If the value is found
      {
         found = true;   // Set the flag
         position = index; // Record the value's subscript
      }
      index++;    // Go to the next element
   }
   return position;   // Return the position, or -1
}
```

> 注意：当搜索值在数组中未找到时返回 -1 的原因是 -1 不是有效的下标。

程序 8-1 是一个使用 searchList 函数的完整程序。它在五个元素的数组 tests 中搜索分数为 100 的项。

## 程序 8-1

```
// This program demonstrates the searchList function, which
// performs a linear search on an integer array.
#include <iostream>
using namespace std;

// Function prototype
int searchList(const int [], int, int);
const int SIZE = 5;

int main()
{
   int tests[SIZE] = {87, 75, 98, 100, 82};
   int results;

   // Search the array for 100.
   results = searchList(tests, SIZE, 100);

   // If searchList returned -1, then 100 was not found.
   if (results == -1)
      cout << "You did not earn 100 points on any test\n";
   else
   {
      // Otherwise results contains the subscript of
      // the first 100 found in the array.
      cout << "You earned 100 points on test ";
      cout << (results + 1) << endl;
   }

   return 0;
}
/********************************************************************
* The searchList function performs a linear search on an *
* integer array. The array list, which has a maximum of numElems *
* elements, is searched for the number stored in value. If the *
* number is found, its array subscript is returned. Otherwise, *
* -1 is returned indicating the value was not in the array. *
********************************************************************/

int searchList(const int list[], int numElems, int value)
{
   int index = 0;       // Used as a subscript to search array
   int position = -1;   // To record position of search value
   bool found = false;  // Flag to indicate if the value was found

   while (index < numElems && !found)
   {
      if (list[index] == value) // If the value is found
      {
         found = true;     // Set the flag
         position = index; // Record the value's subscript
      }
      index++;       // Go to the next element
   }

   return position;   // Return the position, or -1
}
```

**程序输出**
你在第 4 次测试中获得了 100 分

## 线性搜索的低效性

线性搜索的优点在于其简单性。它非常容易理解和实现。此外，它不要求数组中的数据按任何特定顺序存储。然而，其缺点是效率低下。如果被搜索的数组包含 20,000 个元素，算法必须查看所有 20,000 个元素才能找到存储在最后一个元素中的值（因此算法实际上读取了数组元素 20,000 次）。

在平均情况下，某个项目出现在数组开头附近的可能性与出现在结尾附近的可能性相同。通常，对于包含 N 个项目的数组，线性搜索将在 N/2 次尝试中找到一个项目。如果数组有 50,000 个元素，在典型情况下，线性搜索将与其中的 25,000 个元素进行比较。当然，这是假设搜索项目始终存在于数组中。（N/2 是平均比较次数。最大比较次数始终为 N。）

当线性搜索未能找到某个项目时，它必须与数组中的每个元素进行比较。随着失败尝试次数的增加，平均比较次数也会增加。显然，如果速度很重要，就不应该在大型数组上使用线性搜索。

![](img/cb50af9c16179642c9b2f83307a76847_481_0.png)

## 二分搜索

*二分搜索* 是一种巧妙的算法，其效率远高于线性搜索。它唯一的要求是数组中的值已按顺序排序。与测试数组的第一个元素不同，此算法从中间元素开始。如果该元素恰好包含所需值，则搜索结束。否则，如果中间元素中的值大于或小于要搜索的值。如果它更大，那么所需值（如果在列表中）将在数组的前半部分某处找到。如果它更小，那么所需值（同样，如果在列表中）将在数组的后半部分某处找到。无论哪种情况，数组的一半元素都已被排除在进一步搜索之外。

如果未在中间元素中找到所需值，则对数组中可能包含该值的一半重复该过程。例如，如果要搜索数组的后半部分，算法会立即测试其中间元素。如果在那里未找到所需值，搜索范围将缩小到该元素之前或之后的数组四分之一部分。此过程将持续进行，直到找到要搜索的值或不再有元素可测试为止。

下面是对数组执行二分搜索的函数的伪代码：

```
Set first index to 0.
Set last index to the last subscript in the array.
Set found to false.
Set position to -1.
While found is not true and first is less than or equal to last
    Set middle to the subscript halfway between array[first]
    and array[last].
    If array[middle] equals the desired value
```

