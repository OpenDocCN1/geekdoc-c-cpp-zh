

## push_heap Algorithm

第 40 行使用 **push_heap** 算法来 *将新值添加到堆中*。我们一次取一个数组元素，*将其追加到* 向量 v 的末尾 并执行 **push_heap** 操作。如果追加的元素是向量中唯一的元素，则该向量已经是一个堆。否则，**push_heap** 将向量元素重新排列为堆。每次调用 push_heap 时，它假设向量中当前的最后一个元素（即 **push_heap** 调用之前追加的元素）是正在添加到堆中的元素，并且向量中的所有其他元素已经排列为堆。传递给 **push_heap** 的两个迭代器参数必须是 *随机访问迭代器*。此算法的第二个版本将 *二元谓词函数* 作为第三个参数用于比较值。

## pop_heap Algorithm

第 51 行使用 **pop_heap** 来移除 **堆顶** 堆元素。此算法假设由其两个 *随机访问迭代器* 参数指定的范围中的元素已经是一个堆。反复移除 *堆顶* 堆元素会得到一个有序值序列。算法 **pop_heap** 将第一个堆元素 (v.begin()) 与 *最后一个堆元素* (v.end() - 1 之前的元素) 互换，然后确保直到但不包括最后一个元素的元素仍然构成一个堆。请注意在输出中，在 **pop_heap** 操作之后，向量是 *按升序排序* 的。此算法的第二个版本将 *二元谓词函数* 作为第三个参数用于比较值。

## C++11: is_heap and is_heap_until Algorithms

除了图 16.12 中介绍的 make_heap、sort_heap、push_heap 和 pop_heap 算法外，C++11 现在还包含新算法 is_heap 和 is_heap_until。**is_heap** 算法如果指定范围中的元素表示一个堆，则返回 true。此算法的第二个版本将 *二元谓词函数* 作为第三个参数用于比较值。

![](img/0310f3cd20c160f0738f75124d000f05_759_0.png)

![](img/0310f3cd20c160f0738f75124d000f05_759_1.png)

**is_heap_until** 算法检查指定的值范围，并返回一个指向该范围中最后一个项目的迭代器，该迭代器之前（不包括该迭代器）的元素表示一个堆。

## 16.3.13 min, max, minmax and minmax_element

图 16.13 演示了算法 min、max、minmax 和 minmax_element。

```cpp
// Fig. 16.13: fig16_13.cpp
// Algorithms min, max, minmax and minmax_element.
#include <iostream>
#include <array>
#include <algorithm>
using namespace std;

int main()
{
   cout << "The minimum of 12 and 7 is: " << min( 12, 7 );
   cout << "\nThe maximum of 12 and 7 is: " << max( 12, 7 );
   cout << "\nThe minimum of 'G' and 'Z' is: " << min( 'G', 'Z' );
   cout << "\nThe maximum of 'G' and 'Z' is: " << max('G', 'Z');
   // determine which argument is the min and which is the max
   auto result1 = minmax({12, 7});
   cout << "\n\nThe minimum of 12 and 7 is: " << result1.first
   << "\nThe maximum of 12 and 7 is: " << result1.second;
   array< int, 10 > items = {3, 100, 52, 77, 22, 31, 1, 98, 13, 40};
   ostream_iterator< int > output(cout, " ");
   cout << "\n\nArray items contains: ";
   copy(items.cbegin(), items.cend(), output);
   auto result2 = minmax_element(items.cbegin(), items.cend());
   cout << "\n\nThe minimum element in items is: " << *result2.first
   << "\nThe maximum element in items is: " << *result2.second
   << endl; // end main
} // end main
```

12 和 7 的最小值是: 7
12 和 7 的最大值是: 12
'G' 和 'Z' 的最大值是: Z
'G' 和 'Z' 的最小值是: G
12 和 7 的最小值是: 7
12 和 7 的最大值是: 12

数组 items 包含: 3 100 52 77 22 31 1 98 13 40
items 中的最小元素是: 1
items 中的最大元素是: 100

### 图 16.13 | 算法 min、max、minmax 和 minmax_element。（第 2 部分，共 2 部分）

### 带两个参数的算法 min 和 max

算法 min 和 max（在第 10-13 行中演示）分别确定两个元素的最小值和最大值。

### C++11：带 initializer_list 参数的 min 和 max 算法

C++11 现在包含算法 min 和 max 的重载版本，它们各自接收一个 initializer_list 参数，并返回作为参数传递的列表初始化器中最小或最大的项目。例如，以下语句返回 7：

```cpp
int minimum = min({10, 7, 14, 21, 17});
```

这些新的 min 和 max 算法各自都有一个重载版本，其第二个参数是用于比较值的二元谓词函数。

### C++11：minmax 算法

C++11 现在包含 minmax 算法（第 16 行），它接收两个项目并返回一个 pair，其中较小的项目存储在 first 中，较大的项目存储在 second 中。此算法的第二个版本将用于比较值的二元谓词函数作为第三个参数。

### C++11：minmax_element 算法

C++11 现在包含 minmax_element 算法（第 26 行），它接收表示元素范围的两个输入迭代器，并返回一对迭代器，其中 first 指向范围中最小的元素，second 指向最大的元素。此算法的第二个版本将用于比较值的二元谓词函数作为第三个参数。

## 16.4 函数对象

许多标准库算法允许你将函数指针传递给算法，以帮助算法执行其任务。例如，我们在第 16.3.6 节中讨论的 binary_search 算法有一个重载版本，其第四个参数是一个函数指针，该指针接受两个参数并返回一个 bool 值。算法使用此函数将搜索键与集合中的元素进行比较。如果搜索键与正在比较的元素相等，则该函数返回 true；否则，该函数返回 false。这使得 binary_search 能够搜索元素类型未提供重载相等 < 运算符的元素集合。

任何可以接收函数指针的算法也可以接收一个类的对象，该类用名为 operator() 的函数重载了函数调用运算符（括号），前提是重载的运算符满足算法的要求——以 binary_search 为例，它必须接受两个参数并返回一个 bool。这样的类的对象称为函数对象，可以在语法和语义上像函数或函数指针一样使用——通过使用函数对象的名称后跟包含函数参数的括号来调用重载的括号运算符。大多数算法可以互换使用函数对象和函数。如您将在第 16.5 节中了解到的，C++11 的 lambda 表达式也可以在使用函数指针和函数对象的地方使用。

### 函数对象相对于函数指针的优势

函数对象相对于函数指针提供了多项优势。编译器可以内联函数对象的重载 operator() 以提高性能。此外，由于它们是类的对象，函数对象可以拥有 operator() 可用于执行其任务的数据成员。

### 标准模板库中的预定义函数对象

许多预定义函数对象可以在头文件 <functional> 中找到。图 16.14 列出了几十个标准库函数对象中的几个，它们都实现为类模板。C++ 标准第 20.8 节包含函数对象的完整列表。我们在 set、multiset 和 priority_queue 示例中使用了函数对象 less<T>，以指定容器中元素的排序顺序。

### 使用 accumulate 算法

图 16.15 使用 accumulate 数值算法（在图 16.5 中介绍）来计算数组中元素平方的和。传递给 accumulate 的第四个参数是一个二元函数对象（即 operator() 接受两个参数的函数对象）或一个二元函数（即接受两个参数的函数）。函数 accumulate 演示了两次——一次使用函数指针，一次使用函数对象。

