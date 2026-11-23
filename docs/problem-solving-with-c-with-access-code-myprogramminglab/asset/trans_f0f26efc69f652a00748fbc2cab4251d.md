
这本身涉及递归的使用。较小的列表可以通过对算法本身的递归调用来搜索。

我们的伪代码不够精确，难以轻易翻译成 C++ 代码。问题在于递归调用。所示有两个递归调用：

```
search a[0] through a[mid - 1];
```

和

```
search a[mid + 1] through a[final_index];
```

## 更多参数

要实现这些递归调用，我们需要两个额外参数。递归调用指定要搜索数组的一个子范围。在一种情况下，它是索引为 0 到 mid-1 的元素；在另一种情况下，它是索引为 mid+1 到 final_index 的元素。这两个额外参数将指定搜索的第一个和最后一个索引，因此我们将它们命名为 first 和 last。使用这些参数表示最低和最高索引，而不是 0 和 final_index，我们可以更精确地表达伪代码，如下所示：

## 算法——第一次改进

```
To search a[first] through a[last] do the following:
  found = false; //so far.
  mid = approximate midpoint between first and last;
  if (key == a[mid])
    {
      found = true;
      location = mid;
    }
  else if (key < a[mid])
    search a[first] through a[mid - 1];
  else if (key > a[mid])
    search a[mid + 1] through a[last];
```

要搜索整个数组，算法将 first 设置为 0、last 设置为 final_index 来执行。递归调用将使用 first 和 last 的其他值。例如，第一个递归调用将 first 设置为 0，last 设置为计算出的 mid-1。

## 停止情况算法——最终版本

与任何递归算法一样，我们必须确保算法结束，而不是产生无限递归。如果所查找的数字在列表中找到，则没有递归调用，过程终止，但我们需要一种方法来检测数字不在列表中的情况。在每次递归调用中，first 的值会增加或 last 的值会减少。如果它们互相超过，并且 first 实际上变得大于 last，那么我们将知道没有更多索引需要检查，且数字 key 不在数组中。如果我们将此测试添加到伪代码中，则得到如显示 14.5 所示的完整解决方案。

## 编码

现在我们可以常规地将伪代码翻译成 C++ 代码。结果如显示 14.6 所示。函数 search 是显示 14.5 中给出的递归算法的一个实现。函数在示例数组上执行情况的图表如显示 14.7 所示。

## 显示 14.5 二分查找的伪代码

```
int a[Some_Size_Value];

Algorithm to search a[first] through a[last]

1  //Precondition:
2  //a[first] <= a[first + 1] <= a[first + 2] <= ... <= a[last]

To Locate the value key:

1  if (first > last)  //A stopping case
2      found = false;
3  else
4  {
5      mid = approximate midpoint between first and last;
6      if (key == a[mid])  //A stopping case
7      {
8          found = true;
9          location = mid;
10     }
11     else if key < a[mid]  //A case with recursion
12         search a[first] through a[mid - 1];
13     else if key > a[mid]  //A case with recursion
14         search a[mid + 1] through a[last];
15  }
```

## 显示 14.6 二分查找的递归函数（第 1 部分，共 2 部分）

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


int main( )
{
    int a[ARRAY_SIZE];
    const int final_index = ARRAY_SIZE - 1;
```

## 显示 14.6 二分查找的递归函数（第 2 部分，共 2 部分）

<此部分程序包含一些用于填充和排序数组 a 的代码。确切细节与此示例无关。>

```
int key, location;
bool found;
cout << "Enter number to be located: ";
cin >> key;
search(a, 0, final_index, key, found, location);

if (found)
  cout << key << " is in index location "
      << location << endl;
else
  cout << key << " is not in the array." << endl;

return 0;
}

void search(const int a[], int first, int last,
            int key, bool& found, int& location)
{
  int mid;
  if (first > last)
    found = false;
  else
  {
    mid = (first + last)/2;

    if (key == a[mid])
    {
      found = true;
      location = mid;
    }
    else if (key < a[mid])
    {
      search(a, first, mid - 1, key, found, location);
    }
    else if (key > a[mid])
    {
      search(a, mid + 1, last, key, found, location);
    }
  }
}
```

## 显示 14.7 函数 search 的执行

key 为 63

a[0] 15 <- first = 0
a[1] 20
a[2] 35
a[3] 41
a[4] 57 <- mid = (0 + 9)/2
a[5] 63
a[6] 75
a[7] 80
a[8] 85
a[9] 90 <- last = 9

a[0] 15
a[1] 20
a[2] 35 <- 不在此半部分
a[3] 41
a[4] 57
a[5] 63 <- first = 5
a[6] 75
a[7] 80 <- mid = (5 + 9)/2
a[8] 85
a[9] 90 <- last = 9

a[0] 15
a[1] 20
a[2] 35
a[3] 41
a[4] 57
a[5] 63 <- first = 5
a[6] 75 <- last = 6
a[7] 80
a[8] 85 <- 不在此处
a[9] 90 <- 不在此处

mid = (5 + 6)/2 即 5
a[mid] 是 a[5] == 63
found = true;
location = mid;

请注意，函数 search 解决的问题比原始任务更一般。我们的目标是设计一个搜索整个数组的函数。然而，该函数允许我们通过指定索引边界 first 和 last 来搜索数组的任何区间。在设计递归函数时，这很常见。经常需要解决一个更一般的问题，才能表达递归算法。在此例中，我们只希望在 first 和 last 分别等于 0 和 final_index 时得到答案。然而，递归调用会将它们设置为 0 和 final_index 以外的值。

## 检查递归

在标题为“递归设计技术”的小节中，我们给出了三个应检查的标准，以确保递归 void 函数定义正确。让我们针对显示 14.6 中给出的函数 search 检查这三点。

- 1. 没有无限递归：在每次递归调用中，first 的值会增加或 last 的值会减少。如果递归调用链没有以其他方式结束，那么最终函数将以 first 大于 last 的方式被调用，而这是一种停止情况。

- 2. 每个停止情况都为该情况执行正确的操作：有两个停止情况：当 first > last 时和当 key==a[mid] 时。让我们分别考虑每种情况。

如果 first > last，则 a[first] 和 a[last] 之间没有数组元素，因此 key 不在此数组片段中。（此数组片段中什么都没有！）所以，如果 first > last，函数 search 正确地将 found 设置为 false。

如果 key==a[mid]，算法正确地将 found 设置为 true 并将 location 设置为 mid。因此，两个停止情况都正确。

- 3. 对于涉及递归的每种情况，如果所有递归调用都正确执行其操作，那么整个情况就正确：有两种情况包含递归调用：当 key < a[mid] 时和当 key > a[mid] 时。我们需要检查这两种情况。

首先假设 key < a[mid]。在此情况下，由于数组已排序，我们知道如果 key 在数组中的任何位置，那么 key 就是 a[first] 到 a[mid-1] 之间的一个元素。因此，函数只需搜索这些元素，这正是递归调用

```
search(a, first, mid - 1, key, found, location);
```

所做的。因此，如果递归调用正确，那么整个操作就是正确的。

接下来，假设 key > a[mid]。在此情况下，由于数组已排序，我们知道如果 key 在数组中的任何位置，那么 key 就是 a[mid+1] 到 a[last] 之间的一个元素。因此，函数只需搜索这些元素，这正是递归调用
