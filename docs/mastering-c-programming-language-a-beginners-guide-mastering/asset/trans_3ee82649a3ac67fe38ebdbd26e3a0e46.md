

对于 `<algorithm>` 库函数，STL 提供了海量的算法：有关更多信息，请参阅此页面。

以下是一些最常用的向量算法，以及在竞赛编程中最有用的一些算法：

不操作数据的算法：

- 要对提供的向量进行排序，请使用 sort(第一个迭代器, 最后一个迭代器)。
- 要反转向量，请使用 reverse(第一个迭代器, 最后一个迭代器)。
- *max_element(第一个迭代器, 最后一个迭代器)：返回向量的最大元素。
- *min_element(第一个迭代器, 最后一个迭代器)：返回向量的最小元素。
- accumulate(第一个迭代器, 最后一个迭代器, 求和起始值)：对向量元素求和。

### 示例:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <numeric>
using namespace std;

int main()
{
    // Initializing array values
    int arr[] = {20, 30, 15, 32,
    54, 25};
    int num = sizeof(arr) /
    sizeof(arr[0]);
    vector<int> vect(arr, arr+num);

    cout << "Vector: ";
    for (int i=0; i<num; i++)
    cout << vect[i] << " ";

    // Sorting in Ascending order
    sort(vect.begin(), vect.end());

    cout << "\nVector after sorting is: ";
    for (int i=0; i<num; i++)
    cout << vect[i] << " ";

    // Reversing
    reverse(vect.begin(), vect.end());

    cout << "\nVector after reversing is: ";
    for (int i=0; i<6; i++)
    cout << vect[i] << " ";

    cout << "\nMaximum element: ";
    cout << *max_element(vect.begin(), vect.end());

    cout << "\nMinimum element: ";
    cout << *min_element(vect.begin(), vect.end());

    return 0;
}
```

### 输出:

```
Vector is: 50, 40, 30, 20, 10, 5
Vector after sorting is: 5 10 20 30 40 50
Vector after reversing is: 50 40 230 15 10 5
Maximum element of vector is: 50
Minimum element of vector is: 5
```

- count(第一个迭代器, 最后一个迭代器, x)：统计 x 在向量中出现的次数。
- find(第一个迭代器, 最后一个迭代器, x)：返回指向向量中 x 第一次出现位置的迭代器；如果元素不在向量中，则返回向量的末尾地址 (vector.end())。

### 示例:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    // array values
    int arr[] = {30, 20, 5, 32, 24,
    72, 51};
    int num = sizeof(arr) /
    sizeof(arr[0]) ;
    vector<int> vect (arr, arr+num) ;

    cout << "Occurrences of 32 in vector : ";
    cout << count(vect.begin(), vect.end(), 20);
    // find() returns iterator to last address
    find(vect.begin(), vect.end(), 5) != vect.end() ? cout << "\nfound" : cout << "\n not found";
    return 0;
}
```

### 输出:

向量中 32 的出现次数：4

- binary_search(第一个迭代器, 最后一个迭代器, x)：判断 x 是否存在于已排序的向量中。
- lower_bound(第一个迭代器, 最后一个迭代器, x)：返回指向范围 [first, last] 中第一个值大于或等于 x 的元素的迭代器。
- upper_bound(第一个迭代器, 最后一个迭代器, x)：生成指向范围 [first, last] 中第一个值大于 "x" 的元素的迭代器。

### 示例:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main()
{
// Initializing array values
int arr[] = {30, 20, 5, 32, 24,
72, 42, 45};
int num = sizeof(arr) /
sizeof(arr[0]);
vector<int> vect (arr, arr+num);

// Sort the array
sort (vect.begin(), vect.end());

// Returns the first occurrence
auto q = lower_bound(vect.begin(), vect.end(), 20);

auto p = upper_bound(vect.begin(), vect.end(), 20);

cout << "The lower bound is at position: ";
cout << q-vect.begin() << endl;

cout << "The upper bound is at position: ";
cout << p-vect.begin() << endl;

return 0;
}
```

### 输出:

下界位于位置：1
上界位于位置：2

## 用于操作的算法

- arr.erase(要移除的位置)：从向量中移除选定的元素，并适当调整大小和向量元素。
- arr.erase(unique(arr.begin(),arr.end()),arr.end())：这将在一行中删除已排序向量中的重复出现项。

### 示例:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    // Initializing vector with array
    int arr[] = {30, 20, 5, 32, 24,
        72, 42, 45};
    int num = sizeof(arr) /
        sizeof(arr[0]);
    vector<int> vect (arr, arr+num);

    cout << "The vector is :";
    for (int c=0; c<6; c++)
    cout << vect[c]<< " ";

    // Delete second element of vector
    vect.erase(vect.begin()+1);

    cout << "\nVector after erasing element : ";
    for (int c=0; c<vect.size(); c++)
        cout << vect[c] << " ";

    // sorting to enable use of unique()
    sort(vect.begin(), vect.end());

    cout << "\nVector before removing duplicate occurrences : ";
    for (int c=0; c<vect.size(); c++)
        cout << vect[c] << " ";

    // Deletes the duplicate occurrences
    vect.erase(unique(vect.begin(),vect.end()),vect.end());

    cout << "\nVector after deleting duplicates : ";
    for (int c=0; c< vect.size(); c++)
        cout << vect[c] << " ";

    return 0;
}
```

### 输出:

向量为：30 20 5 32 24 72
删除元素后的向量：30 5 32 24 72 42 45
删除重复出现项之前的向量：5 24 30 32 42 45 72
删除重复项后的向量：5 24 30 32 42 45 72

- next_permutation(第一个迭代器, 最后一个迭代器)：此函数将向量的排列更改为下一个排列。
- prev_permutation(第一个迭代器, 最后一个迭代器)：这将向量的排列更改为上一个排列。
- distance(第一个迭代器, 所需位置)：返回第一个迭代器与所需位置之间的距离。在查找索引时，此方法非常有用。

### 示例:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    // Initializing array values
    int arr[] = {30, 20, 5, 32, 24,
    72, 42, 45};
    int num = sizeof(arr) /
    sizeof(arr[0]);
    vector<int> vect(arr, arr+num);

    // Return distance of first to maximum element
    cout << "Distance between first to max element : ";
    cout << distance(vect.begin(), max_element(vect.begin(), vect.end()));
    return 0;
}
```

### 输出:

从第一个到最大元素的距离：5

## 可变参数函数

可变参数函数接受可变数量的参数，例如 std::printf。

省略号出现在参数列表之后，例如 int printf(const char * format...)，前面可以跟一个可选的逗号，用于声明可变参数函数。有关语法、自动参数转换和替代方案的更多信息，请参阅可变参数。

以下库设施用于从函数体中访问可变参数：

| va_start | 启用对可变参数函数参数的访问 |
| :--- | :--- |
| va_arg | 访问可变参数函数的下一个参数 |
| va_copy | 复制可变参数函数的参数 |
| va_end | 可变参数函数参数的遍历结束 |
| va_list | 包含 va_start、va_arg、va_end 和 va_copy (typedef) 所需的数据 |

### 语法:

```
template<typename arg, typename... args>
return_type func_name (arg variable1, args... variable2)
```

### 示例:

```cpp
#include <iostream>
using namespace std;

// To handle recursive Variadic function Template
void print()
{
    cout << "Empty function and called at last\n" ;
}

// Variadic function takes variable number of arguments and prints
template <typename T, typename... Types>
void print(T var1, Types... var2)
{
    cout << var1 << endl ;

    print(var2...) ;
}

// Driver code
int main()
{
    print(2, 3, 4.14, "Pass any number of arguments");
    return 0;
}
```

### 输出:

```
2
3
4.14
Pass any number of arguments
Empty function and called at last
```

## 表达式

本节介绍 C++ 表达式，即运算符和操作数的集合，用于实现以下一个或多个目的：

- 操作数用于计算一个值。
- 指定对象或函数。
- 产生“意外后果”（副作用是除求值表达式之外的任何活动，例如更改对象的值。）

C++ 中的运算符可以重载，其语义可以自定义。但是，它们的优先级顺序和接受的操作数数量不能更改。本节在不重载的情况下，讨论语言提供的运算符的语法和语义。

