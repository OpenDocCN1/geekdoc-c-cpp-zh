

```
// Fig. 15.10: Fig15_10.cpp
// Standard Library vector class template.
#include <iostream>
#include <vector> // vector class-template definition
using namespace std;

// prototype for function template printVector
template < typename T > void printVector( const vector< T > &integers2 );

int main()
{
const size_t SIZE = 6; // define array size
int values[ SIZE ] = { 1, 2, 3, 4, 5, 6 }; // initialize values
vector< int > integers; // create vector of ints

cout << "The initial size of integers is: " << integers.size()
<< "\nThe initial capacity of integers is: " << integers.capacity();

// function push_back is in vector, deque and list
integers.push_back( 2 );
integers.push_back( 3 );
integers.push_back( 4 );

cout << "\nThe size of integers is: " << integers.size()
<< "\nThe capacity of integers is: " << integers.capacity();
cout << "\n\nOutput built-in array using pointer notation: ";

// display array using pointer notation
for ( const int *ptr = begin( values ); ptr != end( values ); ++ptr )
cout << *ptr << ' ';

cout << "\n\nOutput vector using iterator notation: ";
printVector( integers );
cout << "\n\nReversed contents of vector integers: ";

// display vector in reverse order using const_reverse_iterator
for ( auto reverseIterator = integers.crbegin();
reverseIterator != integers.crend(); ++reverseIterator )
cout << *reverseIterator << ' ';

cout << endl;
} // end main

// function template for outputting vector elements
template < typename T > void printVector( const vector< T > &integers2 )
{
// display vector elements using const_iterator
for ( auto constIterator = integers2.cbegin();
constIterator != integers2.cend(); ++constIterator )
cout << *constIterator << ' ';
} // end function printVector
```

图 15.10 | 标准库 vector 类模板。（第 1 部分，共 2 部分）。

```
The initial size of integers is: 0
The initial capacity of integers is: 0
The size of integers is: 3
The capacity of integers is: 4
Output built-in array using pointer notation: 1 2 3 4 5 6
Output vector using iterator notation: 2 3 4
Reversed contents of vector integers: 4 3 2
```

图 15.10 | 标准库 vector 类模板。（第 2 部分，共 2 部分）。

## 创建 vector

第 14 行定义了一个名为 integers 的类模板 vector 的实例，用于存储 int 值。实例化此对象时，会创建一个大小为 0（即 vector 中存储的元素数量）且容量为 0（即在无需为 vector 分配更多内存即可存储的元素数量）的空 vector。

## vector 成员函数 size 和 capacity

第 16 行和第 17 行演示了 size 和 capacity 函数；在本示例中，这两个函数最初对 vector v 都返回 0。函数 size（除了 forward_list 之外的每个容器都可用）返回容器中当前存储的元素数量。函数 capacity（特定于 vector 和 deque）返回在 vector 需要动态调整自身大小以容纳更多元素之前，vector 可以存储的元素数量。

## vector 成员函数 push_back

第 20–22 行使用函数 push_back（除了 array 和 forward_list 之外的序列容器都可用）在 vector 末尾添加一个元素。如果向已满的 vector 添加元素，vector 会增大其大小——有些实现会使 vector 将其容量加倍。除了 array 和 vector 之外的序列容器还提供 push_front 函数。

### 性能提示 15.7

当需要更多空间时，将 vector 的大小加倍可能会造成浪费。例如，一个包含 1,000,000 个元素的已满 vector 在添加新元素时会调整大小以容纳 2,000,000 个元素。这会留下 999,999 个未使用的元素。你可以使用 resize 和 reserve 来更好地控制空间使用。

## 修改 vector 后更新的 size 和 capacity

第 24 行和第 25 行使用 size 和 capacity 来说明三次 push_back 操作后 vector 的新大小和新容量。函数 size 返回 3——即添加到 vector 中的元素数量。函数 capacity 返回 4（不过这可能因编译器而异），表明在 vector 需要添加更多内存之前，我们还可以再添加一个元素。当我们添加第一个元素时，vector 为一个元素分配了空间，大小变为 1 以指示 vector 中仅包含一个元素。当我们添加第二个元素时，容量加倍为 2，大小也变为 2。当我们添加第三个元素时，容量再次加倍为 4。因此，在 vector 需要分配更多空间之前，我们实际上还可以再添加一个元素。当 vector 最终填满其分配的容量并且程序尝试向 vector 添加另一个元素时，vector 会将其容量加倍为八个元素。

## vector 增长

vector 为容纳更多元素而增长的方式——这是一项耗时的操作——未由 C++ 标准指定。C++ 库实现者使用各种巧妙方案来最小化调整 vector 大小的开销。因此，此程序的输出可能会有所不同，具体取决于编译器随附的 vector 版本。有些库实现者会分配较大的初始容量。如果 vector 存储的元素数量较少，这种容量可能会浪费空间。但是，如果程序向 vector 添加大量元素且无需重新分配内存来容纳这些元素，则可以大大提高性能。这是一种典型的空间-时间权衡。库实现者必须权衡所使用的内存量与执行各种 vector 操作所需的时间量。

## 使用指针输出内置数组内容

第 29–30 行演示了如何使用指针和指针运算输出内置数组 values 的内容。指向内置数组的指针可以用作迭代器。回顾第 8.5 节，C++11 函数 begin 和 end（第 29 行）来自 <iterator> 头文件，每个函数都将内置数组作为参数。函数 begin 返回指向内置数组第一个元素的迭代器，函数 end 返回表示内置数组末尾之后一个元素位置的迭代器。函数 begin 和 end 也可以将容器对象作为参数。请注意，我们在循环延续条件中使用 != 运算符。当使用指向内置数组元素的指针进行迭代时，循环延续条件通常会测试指针是否已到达内置数组的末尾。标准库算法通常使用此技术。

![](img/0310f3cd20c160f0738f75124d000f05_688_0.png)

## 使用迭代器输出 vector 内容

第 33 行调用函数 printVector（在第 45–51 行定义）以使用迭代器输出 vector 的内容。该函数接收 const vector 的引用。第 48–50 行的 for 语句使用 vector 的成员函数 cbegin（C++11 中的新函数）初始化控制变量 constIterator，该函数返回指向 vector 第一个元素的 const_iterator。我们使用 auto 关键字推断控制变量的类型（vector<int>::const_iterator）。在 C++11 之前，你会使用重载的 begin 成员函数来获取 const_iterator——当在 const 容器上调用时，begin 返回 const_iterator。begin 的另一个版本返回可用于非 const 容器的迭代器。

![](img/0310f3cd20c160f0738f75124d000f05_688_1.png)

只要 constIterator 未到达 vector 的末尾，循环就会继续。这是通过将 constIterator 与调用 vector 的成员函数 cend（也是 C++11 中的新函数）的结果进行比较来确定的，该函数返回一个 const_iterator，指示 vector 最后一个元素之后的位置。如果 constIterator 等于此值，则已到达 vector 的末尾。在 C++11 之前，你会使用重载的 end 成员函数来获取 const_iterator。函数 cbegin、begin、cend 和 end 适用于所有一流容器。

![](img/0310f3cd20c160f0738f75124d000f05_688_2.png)

循环体解引用 constIterator 以获取当前元素的值。请记住，迭代器就像指向元素的指针一样，并且运算符 * 被重载以返回对元素的引用。表达式 ++constIterator（第 49 行）

