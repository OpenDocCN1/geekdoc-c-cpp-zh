

```
class LessThan
{
public:
    bool operator()(int a, int b)
    {
        return a < b;
    }
}
```

表达式 LessThan() 是函数对象，而 LessThan()(x, y) 表示用参数 x 和 y 调用函数对象的结果。

## 作为函数参数的函数对象

与其他任何对象一样，函数对象可以作为参数传递给另一个函数。确实，C++ 库定义了可用于定义函数对象的类，以及将此类对象作为参数的库函数。这些库函数（大部分在 <algorithm> 头文件中声明）可以对数组和向量进行排序和搜索，并执行许多其他有用任务。

## 对数组和向量进行排序

例如，考虑库函数

```
void sort(begin, end, compare)
```

该函数旨在对数组或向量中的一组元素进行排序。前两个参数 begin 和 end 指定数组（或向量）中要排序的元素范围的起始和结束位置。begin 参数指向范围的第一个元素，而 end 参数指向范围最后一个元素之后的位置。第三个参数 compare 是一个谓词，用于比较两个值 x 和 y，仅当排序操作应将 x 放在 y 之前时返回 true。以下代码片段展示了如何使用此函数对五个整数的数组进行排序。

```
int arr[] { 12, 89, 34, 15, 11};
sort(arr, arr + 5, LessThan());
```

请注意，arr 是数组中第一个元素的地址，而 arr + 5 是数组末尾之后内存位置的地址。

您可以使用相同的函数对向量进行排序。向量使用称为迭代器的对象来表示向量元素的位置。给定向量 vec，成员函数 vec.begin() 返回指向第一个元素的迭代器，而 vec.end() 返回指向最后一个元素之后的迭代器。以下是对整数向量进行排序的方法：

```
vector<int> vec { 12, 89, 34, 15, 11};
sort(vec.begin(), vec.end(), LessThan());
```

C++ 库的标准命名空间定义了两个函数，begin() 和 end()，可用于获取数组和向量的起始和结束位置。对于数组 arr，表达式 begin(arr) 的值与 arr 相同，end(arr) 的值与 arr + size 相同，其中 size 是数组的大小。对于向量 vec，表达式 begin(vec) 和 end(vec) 的值分别与 vec.begin() 和 vec.end() 相同。因此，我们的数组和向量示例可以这样写：

```
int arr[] {12, 89, 34, 15, 11};
sort(begin(arr), end(arr), LessThan());
```

```
vector<int> vec {12, 89, 34, 15, 11};
sort(begin(vec), end(vec), LessThan());
```

## 从向量中移除元素

另一个有用的库函数是 remove_if 函数

```
remove_if(begin, end, unary_predicate)
```

该函数有助于从向量的一组元素中移除满足一元谓词的元素。与 sort 函数一样，begin 和 end 参数指定元素范围的起始和结束。尽管名为 remove_if，但该函数并不实际移除任何元素。相反，它只是重新组织向量，使得所有不满足谓词的元素子序列覆盖向量开头的元素。

例如，假设我们要使用此函数从向量 vec 中移除所有偶数元素。使用谓词 IsEven()，代码

```
vector<int> vec {12, 25, 36, 8, 11, 15, 89, 32, 71};
auto rem_start = remove_if(begin(vec), end(vec), IsEven());
```

将选出不满足偶数条件的元素子序列 25, 11, 15, 89, 71，并用其覆盖向量的前五个元素，使向量变为

```
{25, 11, 15, 89, 71, 15, 89, 32, 71}
```

该函数返回一个指向要保留范围末尾之后的迭代器。上面的示例将此迭代器存储在变量 rem_start 中。这意味着 rem_start 将指向第五个元素之后的位置。要完成移除操作，必须调用向量的 erase() 函数，并指示它从 rem_start 到向量末尾移除元素：

```
vec.erase(rem_start, end(vec));
```

在此代码示例中，我们将 rem_start 的类型声明为 auto。这告诉编译器，rem_start 的类型与 remove_if 函数的返回类型相同。

程序 11-16 演示了将函数对象作为 sort 和 remove_if 函数参数的用法。

## predicates.h 的内容

```
1 class IsEven
2 {
3 public:
4     bool operator()(int x)
5     {
6         return x % 2 == 0;
7     }
8 };
9
10 class LessThan
11 {
12 public:
13     bool operator()(int x, int y)
14     {
15         return x < y;
16     }
17 }
```

## 程序 11-16

```
// This program demonstrates the use of function objects
// with the sort and remove_if functions.
#include "predicates.h"
#include <vector>
#include <algorithm>
#include <iostream>
using namespace std;

int main()
{
   int arr[] { 12, 25, 36, 8, 11, 15, 89, 32, 71 };
   vector<int> vec { 12, 25, 36, 8, 11, 15, 89, 32, 71 };

   // Display array and vector in their original form
   cout << "Original form of both array and vector:\n" ;
   for (int e : arr) { cout << e << " " ; }

   // Sort the array
   sort(begin(arr), end(arr), LessThan());

   // Print the sorted array
   cout << "\nHere is the sorted array:\n " ;
   for (int e : arr) { cout << e << " " ; }

   // Call remove_if for even values
   auto start_removed = remove_if(begin(vec), end(vec), IsEven());
   cout << "\nHere is the vector after call to remove_if:\n";
   for (int e : vec) { cout << e << " " ; }

   // Erase the remove_if'd elements
   vec.erase(start_removed, end(vec));
   cout << "\nHere is the vector after call to erase:\n";
   for (int e : vec) { cout << e << " " ; }

   cout << endl;
   return 0;
}
```

## 程序输出

数组和向量的原始形式：
12 25 36 8 11 15 89 32 71
排序后的数组如下：
8 11 12 15 25 32 36 71 89
调用 remove_if 后的向量如下：
25 11 15 89 71 15 89 32 71
调用 erase 后的向量如下：
25 11 15 89 71

## 带存储值的函数对象

使函数对象比普通函数更有用的一点是，重载的函数调用运算符可以引用类的成员变量。假设，作为我们之前示例的推广，我们希望能够从向量中移除所有能被给定整数 d 整除的整数，其中 d 在程序运行时由用户提供。一个简单的解决方案可能是编写类 IsEven、isDivisibleBy3、IsDivisibleBy4、IsDivisibleBy5 等等。这种方法显然不切实际。更现实的方法是编写一个单一类，其构造函数接受一个整数参数，在测试整数是否可整除时将其用作除数。

```
class IsDivisibleBy
{
    int divisor;
public:
    // Constructor stores parameter for use as divisor
    IsDivisibleBy(int d){ divisor = d; }

    // Check if x is divisible by the divisor
    bool operator()( int x)
    {
        return x % divisor == 0;
    }
}
```

有了这样的类，您可以创建函数对象 IsDivisibleBy(7) 来测试整数是否能被 7 整除，创建函数对象 IsDivisibleBy(12) 来测试是否能被 12 整除，依此类推。请注意，如果 d 和 x 是整数，则表达式 IsDivisibleBy(d) 是一个函数对象，而表达式 IsDivisibleBy(d)(x) 是用参数 x 调用函数对象的布尔结果。在此最后表达式中，d 是构造函数参数，而 x 是函数对象的参数。

以下代码要求用户输入一个整数，然后从 vec 中移除所有能被该整数整除的元素：

```
int d;
cout << "Enter a divisor: ";
cin >> d;
auto rem_start = remove_if(begin(vec), end(vec), IsDivisibleBy(d));
vec.erase(rem_start, end(vec));
```

## 返回 void 的函数对象

函数对象的返回类型可以是 void。接受单个参数且返回类型为 void 的函数称为一元函数。以下是一个可用于创建一元函数函数对象的类。该函数对象只打印其参数的平方。

```
class PrintSquare
{
public:
    void operator()(int a) { cout << a * a << " "; }
}
```

有时，我们希望对数组或向量中的每个元素调用一元函数。<algorithm> 头文件中声明的 for_each 库函数

```
for_each(begin, end, unary_function)
```

正是这样做的。它将元素范围的起始和结束以及一个一元函数作为参数，并将该函数应用于范围中的每个元素。程序 11-17 演示了使用此函数打印向量中存储的数字的平方。

