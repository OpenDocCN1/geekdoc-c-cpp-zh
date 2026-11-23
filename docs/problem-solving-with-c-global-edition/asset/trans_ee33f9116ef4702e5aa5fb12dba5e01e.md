

- 2. 每个停止情况都返回该情况的正确值：唯一的停止情况是 power(x, 0)。形式为 power(x, 0) 的调用始终返回 1，x^0 的正确值为 1。因此停止情况返回正确值。

- 3. 对于涉及递归的情况——如果所有递归调用都返回正确值，那么函数返回的最终值就是正确值：唯一涉及递归的情况是 n > 1 时。当 n > 1 时，power(x, n) 返回 power(x, n - 1) * x

要看出这是应返回的正确值，请注意：如果 power(x, n-1) 返回正确值，那么 power(x, n-1) 返回 x^(n-1)，因此 power(x, n) 返回

x^(n-1) * x，即 x^n

而这是 power(x, n) 的正确值。

这就是你需要检查的全部内容，以确定 power 的定义是正确的。（这种技术称为数学归纳法，这是一个你可能在数学课上听说过的概念。但是，你不需要熟悉这个术语就可以使用这种技术。）

我们给出了三个标准，用于检查返回值的递归函数的正确性。基本上，同样的规则可以应用于递归 void 函数。如果你能证明你的递归 void 函数定义满足以下三个标准，那么你就会知道你的 void 函数执行正确：

## void 函数的标准

- 1. 没有无限递归。

- 2. 每个停止情况都执行该情况的正确操作。

- 3. 对于每个涉及递归的情况：如果所有递归调用都正确执行其操作，那么整个情况就执行正确。

## 案例研究 二分查找——递归思维的一个示例

在本案例研究中，我们将开发一个递归函数，用于搜索数组以查找它是否包含指定值。例如，数组可能包含一组不再有效的信用卡号码。商店店员需要搜索列表以查看客户的卡片是有效还是无效。在第 7 章（显示 7.10）中，我们讨论了一种简单的搜索数组的方法，即简单地检查每个数组元素。在本节中，我们将开发一种用于搜索已排序数组的更快方法。

数组 a 的索引是从 0 到 final_index 的整数。为了使搜索数组的任务更容易，我们假设数组已排序。因此，我们知道以下内容：

```
a[0] <= a[1] <= a[2] <= ... <= a[final_index]
```

在搜索数组时，你可能既想知道该值是否在列表中，又想知道如果在，它在列表中的位置。例如，如果我们正在搜索信用卡号码，那么数组索引可以作为记录编号。另一个由相同索引索引的数组可能保存电话号码或其他信息，用于报告可疑卡片。因此，如果所查找的值在数组中，我们希望我们的函数能告诉我们该值在数组中的位置。

### 问题定义

我们将设计函数使用两个按引用传递的参数来返回搜索结果。一个名为 found 的参数将是 bool 类型。如果找到该值，则 found 将被设置为 true。如果找到该值，则另一个名为 location 的参数将被设置为找到的值的索引。如果我们使用 key 表示正在搜索的值，那么要完成的任务可以精确地表述如下：

前置条件：a[0] 到 a[final_index] 按递增顺序排序。

后置条件：如果 key 不是 a[0] 到 a[final_index] 中的值之一，则 found == false；否则，a[location] == key 且 found == true。

### 算法设计

现在让我们继续制定解决此任务的算法。用非常具体的术语来可视化问题将有所帮助。假设数字列表很长，以至于需要一本书来列出它们全部。这正是无效信用卡号码分发给没有计算机访问权限的商店的方式。如果你是一名店员，有人递给你一张信用卡，你必须检查它是否在列表中，因此无效。

你会如何操作？将书翻到中间，看看数字是否在那里。如果不在那里，且比中间数字小，则向书的开头方向逆向查找。如果数字比中间数字大，则向书的末尾方向查找。这个想法产生了我们算法的第一个草稿：

```
found = false; //so far.
mid = approximate midpoint between 0 and final_index;
if (key == a[mid])
{
    found = true;
    location = mid;
}
else if (key < a[mid])
    search a[0] through a[mid - 1];
else if (key > a[mid])
    search a[mid + 1] through a[final_index];
```

由于较短列表的搜索是我们正在设计算法来执行的任务的较小版本，因此该算法自然适合使用递归。较短的列表可以通过对算法本身的递归调用来搜索。

我们的伪代码不够精确，难以轻松翻译成 C++ 代码。问题在于递归调用。显示了两个递归调用：

```
search a[0] through a[mid - 1];
```

和

```
search a[mid + 1] through a[final_index];
```

### 更多参数

为了实现这些递归调用，我们需要两个额外参数。递归调用指定要搜索数组的一个子范围。在一种情况下，它是索引为 0 到 mid-1 的元素。在另一种情况下，它是索引为 mid+1 到 final_index 的元素。这两个额外参数将指定搜索的第一个和最后一个索引，因此我们将它们称为 first 和 last。使用这些参数作为最低和最高索引，而不是 0 和 final_index，我们可以更精确地表达伪代码，如下所示：

### 算法——第一次改进

```
To search a[first] through a[last] do the following:
    found = false; // so far.
    mid = approximate midpoint between first and last;
    if ( key == a[mid] )
    {
        found = true;
        location = mid;
    }
    else if ( key < a[mid] )
        search a[first] through a[mid - 1];
    else if ( key > a[mid] )
        search a[mid + 1] through a[last];
```

要搜索整个数组，算法将以 first 设置为 0 且 last 设置为 final_index 来执行。递归调用将使用 first 和 last 的其他值。例如，第一个递归调用将 first 设置为 0，last 设置为计算出的 mid-1 值。

### 停止情况算法——最终版本

与任何递归算法一样，我们必须确保我们的算法结束，而不是产生无限递归。如果所查找的数字在列表中被找到，则没有递归调用且过程终止，但我们需要一种方法来检测数字不在列表中的情况。在每次递归调用中，first 的值会增加或 last 的值会减少。如果它们互相超过，并且 first 实际上变得大于 last，那么我们就会知道没有更多索引需要检查，且数字 key 不在数组中。如果我们将此测试添加到伪代码中，我们就得到了一个完整的解决方案，如显示 14.5 所示。

### 编码

现在我们可以常规地将伪代码翻译成 C++ 代码。结果如显示 14.6 所示。函数 search 是显示 14.5 中给出的递归算法的实现。函数在示例数组上执行情况的图表如显示 14.7 所示。

### 显示 14.5 二分查找的伪代码

```
int a[Some_Size_Value];

Algorithm to search a[first] through a[last]

1   //Precondition:
2   //a[first]<= a[first + 1] <= a[first + 2] <= ... <= a[last]

To locate the value key:

1   if (first > last) //A stopping case
2       found = false;
3   else
4   {
5       mid = approximate midpoint between first and last;
6       if (key == a[mid]) //A stopping case
7       {
8           found = true;
9           location = mid;
10      }
11      else if (key < a[mid]) //A case with recursion
12          search a[first] through a[mid - 1];
13      else if (key > a[mid]) //A case with recursion
14          search a[mid + 1] through a[last];
15  }
```

### 显示 14.6 二分查找的递归函数（第 1 部分，共 2 部分）

```
//Program to demonstrate the recursive function for binary search.
#include <iostream>
using namespace std;
const int ARRAY_SIZE = 10;

void search(const int a[], int first, int last,
            int key, bool& found, int& location);
//Precondition: a[first] through a[last] are sorted in increasing order.
//Postcondition: if key is not one of the values a[first] through a[last],
//then found == false; otherwise, a[location] == key and found == true.

int main()
{
    int a[ARRAY_SIZE];
    const int final_index = ARRAY_SIZE - 1;
```

