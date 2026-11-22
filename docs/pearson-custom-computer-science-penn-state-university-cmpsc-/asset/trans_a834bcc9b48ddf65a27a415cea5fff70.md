

## 搜索和排序数组

此算法使用三个索引变量：first、last 和 middle。first 和 last 变量标记当前正在搜索的数组部分的边界。它们使用数组第一个和最后一个元素的下标进行初始化。first 和 last 之间中间元素的下标被计算并存储在 middle 变量中。如果数组中间的元素不包含搜索值，则会调整 first 或 last 变量，以便在下一次迭代中只搜索数组的上半部分或下半部分。每次循环未能定位搜索值时，这都会将正在搜索的数组部分减半。

以下示例中所示的 binarySearch 函数用于对整数数组执行二分查找。第一个参数 array（最多包含 numElems 个元素）将被搜索以查找存储在 value 中的数字的出现情况。如果找到该数字，则返回其数组下标。否则，返回 -1，指示该值未出现在数组中。

```cpp
int binarySearch(const int array[], int numElems, int value)
{
   int first = 0,
       last = numElems - 1,
       middle,
       position = -1;
   bool found = false; // Flag

   while (!found && first <= last)
   {
      middle = (first + last) / 2; // Calculate midpoint
      if (array[middle] == value) // If value is found at mid
      {
         found = true;
         position = middle;
      }
      else if (array[middle] > value) // If value is in lower half
         last = middle - 1;
      else // If value is in upper half
         first = middle + 1;
   }
   return position;
}
```

程序 2 是一个使用 binarySearch 函数的完整程序。它在员工 ID 号数组中搜索特定值。

### 程序 2

```cpp
// This program demonstrates the binarySearch function, which
// performs a binary search on an integer array.
#include <iostream>
using namespace std;

// Function prototype
int binarySearch(const int [], int, int);

const int SIZE = 20;

int main()
{
    // Array with employee IDs sorted in ascending order.
    int idNums[SIZE] = {101, 142, 147, 189, 199, 207, 222,
                        234, 289, 296, 310, 319, 388, 394,
                        417, 429, 447, 521, 536, 600};
    int results; // To hold the search results
    int empID; // To hold an employee ID

    // Get an employee ID to search for.
    cout << "Enter the employee ID you wish to search for: ";
    cin >> empID;

    // Search for the ID.
    results = binarySearch(idNums, SIZE, empID);

    // If results contains -1 the ID was not found.
    if (results == -1)
        cout << "That number does not exist in the array.\n";
    else
    {
        // Otherwise results contains the subscript of
        // the specified employee ID in the array.
        cout << "That ID is found at element " << results;
        cout << " in the array.\n";
    }

    return 0;
}

//********************************************************************
// The binarySearch function performs a binary search on an *
// integer array. array, which has a maximum of size elements, *
// is searched for the number stored in value. If the number is *
// found, its array subscript is returned. Otherwise, -1 is *
// returned indicating the value was not in the array. *
//********************************************************************

int binarySearch(const int array[], int size, int value)
{
    int first = 0, // First array element
        last = size - 1, // Last array element
        middle, // Midpoint of search
        position = -1; // Position of search value
    bool found = false; // Flag

    while (!found && first <= last)
    {
        middle = (first + last) / 2; // Calculate midpoint
        if (array[middle] == value) // If value is found at mid
        {
            found = true;
            position = middle;
        }
        else if (array[middle] > value) // If value is in lower half
            last = middle - 1;
        else
            first = middle + 1; // If value is in upper half
    }
    return position;
}
```

### 程序输出（示例输入以粗体显示）

请输入要搜索的员工 ID：199 [Enter]
该 ID 在数组中的元素 4 处找到。

> 警告！请注意，程序 2 中的数组已按升序初始化其值。除非数组中的值已排序，否则二分查找算法将无法正常工作。

### 二分查找的效率

显然，二分查找比线性查找高效得多。每次进行比较并未能找到所需项目时，它都会消除必须搜索的数组剩余部分的一半。例如，考虑一个包含 1,000 个元素的数组。如果二分查找在第一次尝试中未能找到某个项目，则剩余待搜索的元素数量为 500。如果在第二次尝试中仍未找到该项目，则剩余待搜索的元素数量为 250。此过程将持续进行，直到二分查找要么定位了所需项目，要么确定该项目不在数组中。对于 1,000 个元素，此过程最多只需 10 次比较。（与线性查找相比，线性查找平均需要进行 500 次比较！）

2 的幂用于计算二分查找在任意大小的数组上将进行的最大比较次数。（2 的幂是指 2 的某个次方。）只需找到大于或等于数组中元素数量的最小 2 的幂即可。例如，对于包含 50,000 个元素的数组，最多将进行 16 次比较（2^16 = 65,536）；对于包含 1,000,000 个元素的数组，最多将进行 20 次比较（2^20 = 1,048,576）。

### 侧重于问题求解和程序设计：案例研究

德梅特里斯领导中心（DLC, Inc.）出版了表 1 中列出的书籍、DVD 和音频 CD。

| 产品标题 | 产品描述 | 产品编号 | 单价 |
|---|---|---|---|
| 六步走向领导力 | 图书 | 914 | $12.95 |
| 六步走向领导力 | 音频 CD | 915 | $14.95 |
| 通往卓越之路 | DVD | 916 | $18.95 |
| 质量七课 | 图书 | 917 | $16.95 |
| 质量七课 | 音频 CD | 918 | $21.95 |
| 质量七课 | DVD | 919 | $31.95 |
| 团队是造就的，不是天生的 | 图书 | 920 | $14.95 |
| 面向未来的领导力 | 图书 | 921 | $14.95 |
| 面向未来的领导力 | 音频 CD | 922 | $16.95 |

电话营销小组的经理要求你编写一个程序，帮助订单录入操作员查找产品价格。程序应提示用户输入产品编号，然后显示产品的标题、描述和价格。

### 变量

表 2 列出了所需的变量：

| 变量 | 描述 |
|---|---|
| NUM_PRODS | 一个常量整数，初始化为德梅特里斯领导中心销售的产品数量。此值将用于程序数组的定义中。 |
| MIN_PRODNUM | 一个常量整数，初始化为最低产品编号。 |
| MAX_PRODNUM | 一个常量整数，初始化为最高产品编号。 |
| id | 整数数组。保存每个产品的编号。 |
| title | 字符串数组，初始化为产品的标题。 |
| description | 字符串数组，初始化为每个产品的描述。 |
| prices | 双精度浮点数数组。保存每个产品的价格。 |

### 模块

程序将由表 3 中列出的函数组成。

| 函数 | 描述 |
|---|---|
| main | 程序的主函数。它调用程序的其他函数。 |
| getProdNum | 提示用户输入产品编号。该函数验证输入并拒绝任何超出正确产品编号范围的值。 |
| binarySearch | 标准的二分查找例程。在数组中搜索指定值。如果找到该值，则返回其下标。如果未找到该值，则返回 -1。 |
| displayProd | 使用标题、描述和价格数组的共同下标来显示产品的标题、描述和价格。 |

