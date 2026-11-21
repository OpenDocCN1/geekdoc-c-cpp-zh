

```cpp
// calculate cube of each element in a1; place results in cubes
transform( a1.begin(), a1.end(), cubes.begin(), calculateCube );
cout << "\nThe cube of every integer in a1 is:\n";
copy( cubes.begin(), cubes.end(), ostream_iterator< int >( cout, " " ) );
cout << endl;
}
// end main

// determine whether argument is greater than 9
bool greater9( int value )
{
   return value > 9;
}
// end function greater9

// output square of argument
void outputSquare( int value )
{
   cout << value * value << ' ';
}
// end function outputSquare

// return cube of argument
int calculateCube( int value )
{
   return value * value * value;
}
// end function calculateCube
```

a1 在 random_shuffle 之前: 1 2 3 4 5 6 7 8 9 10
a1 在 random_shuffle 之后: 9 2 10 3 1 6 8 4 5 7
a2 包含 100 2 8 1 50 3 8 8 9 10
匹配 8 的元素个数: 3
大于 9 的元素个数: 3

a2 中的最小元素是: 1
a2 中的最大元素是: 100
a2 中的最小元素和最大元素分别是 1 和 100

a1 中元素的总和是: 55

a1 中每个整数的平方是:
81 4 100 9 1 36 64 16 25 49

a1 中每个整数的立方是:
729 8 1000 27 1 216 512 64 125 343

图 16.5 | 标准库的数学算法。（第 3 部分，共 3 部分。）

## random_shuffle 算法

第 23 行使用 random_shuffle 算法对范围 a1.begin() 到 a1.end()（不包括 a1.end()）中的元素进行随机重新排序。该算法接受两个随机访问迭代器参数。此版本的 random_shuffle 使用 rand 进行随机化，除非您使用 srand 为随机数生成器设置种子，否则每次运行程序时都会产生相同的结果。random_shuffle 的另一个版本将其第三个参数作为 C++11 一致随机数生成器。

## count 算法

第 32 行使用 count 算法统计范围 a2.cbegin() 到 a2.cend()（不包括 a2.cend()）中值为 8 的元素个数。该算法要求其两个迭代器参数至少为输入迭代器。

## count_if 算法

第 36 行使用 count_if 算法统计范围 a2.cbegin() 到 a2.cend()（不包括 a2.cend()）中使谓词函数 greater9 返回 true 的元素个数。算法 count_if 要求其两个迭代器参数至少为输入迭代器。

## min_element 算法

第 41 行使用 min_element 算法定位范围 a2.cbegin() 到 a2.cend()（不包括 a2.cend()）中的最小元素。该算法返回一个指向第一个最小元素的前向迭代器，如果范围为空，则返回 a2.end()。该算法的两个迭代器参数必须至少为前向迭代器。此算法的第二个版本将其第三个参数作为比较序列中两个元素的二元函数。如果第一个参数小于第二个参数，该算法返回布尔值 true。

错误预防提示 16.1 检查传递给 min_element 的范围不为空且返回值不是“尾后”迭代器是一种良好做法。

## max_element 算法

第 45 行使用 max_element 算法定位范围 a2.cbegin() 到 a2.cend()（不包括 a2.cend()）中的最大元素。该算法返回一个指向第一个最大元素的前向迭代器。该算法的两个迭代器参数必须至少为前向迭代器。此算法的第二个版本将其第三个参数作为比较序列中元素的二元谓词函数。该二元函数接受两个参数，如果第一个参数小于第二个参数，则返回布尔值 true。

## C++11: minmax_element 算法

第 48 行使用新的 C++11 minmax_element 算法定位范围 a2.cbegin() 到 a2.cend()（不包括 a2.cend()）中的最小元素和最大元素。该算法返回一对分别位于最小元素和最大元素处的前向迭代器。如果存在重复的最小元素或最大元素，则迭代器位于第一个最小值和最后一个最大值处。该算法的两个迭代器参数必须至少为前向迭代器。此算法的第二个版本将其第三个参数作为比较序列中元素的二元谓词函数。该二元函数接受两个参数，如果第一个参数小于第二个参数，则返回布尔值 true。

## accumulate 算法

第 55 行使用 accumulate 算法（其模板位于头文件 <numeric> 中）对范围 a1.cbegin() 到 a1.cend()（不包括 a1.cend()）中的值求和。该算法的两个迭代器参数必须至少为输入迭代器，其第三个参数表示总和的初始值。此算法的第二个版本将其第四个参数作为确定元素如何累积的通用函数。该通用函数必须接受两个参数并返回一个结果。传递给该函数的第一个参数是累积的当前值。第二个参数是正在累积的序列中当前元素的值。

## for_each 算法

第 59 行使用 for_each 算法将通用函数应用于范围 a1.cbegin() 到 a1.cend()（不包括 a1.cend()）中的每个元素。通用函数将当前元素作为参数，并可以修改该元素（如果它是通过引用接收且不是 const 的）。算法 for_each 要求其两个迭代器参数至少为输入迭代器。

## transform 算法

第 63 行使用 transform 算法将通用函数应用于范围 a1.cbegin() 到 a1.cend()（不包括 a1.cend()）中的每个元素。通用函数（第四个参数）应将当前元素作为参数，不得修改该元素，并应返回转换后的值。算法 transform 要求其前两个迭代器参数至少为输入迭代器，第三个参数至少为输出迭代器。第三个参数指定转换后的值应放置的位置。请注意，第三个参数可以等于第一个。transform 的另一个版本接受五个参数——前两个参数是指定一个源容器中元素范围的输入迭代器，第三个参数是指定另一个源容器中第一个元素的输入迭代器，第四个参数是指定转换后的值应放置位置的输出迭代器，最后一个参数是接受两个参数的通用函数。此版本的 transform 从两个输入源中各取一个元素，将通用函数应用于该元素对，然后将转换后的值放置在第四个参数指定的位置。

## 16.3.6 基本搜索和排序算法

图 16.6 演示了一些基本的搜索和排序标准库算法，包括 find、find_if、sort、binary_search、all_of、any_of、none_of 和 find_if_not。

```cpp
// Fig. 16.6: fig16_06.cpp
// Standard Library search and sort algorithms.
#include <iostream>
#include <algorithm> // algorithm definitions
#include <array> // array class-template definition
#include <iterator>
using namespace std;

bool greater10( int value ); // predicate function prototype

int main()
{
   const size_t SIZE = 10;
   array< int, SIZE > a = { 10, 2, 17, 5, 16, 8, 13, 11, 20, 7 };
   ostream_iterator< int > output( cout, " " );
cout << "array a contains: ";
copy( a.cbegin(), a.cend(), ostream_iterator< int >( cout, " " ) ); // display output vector
cout << endl;

// locate first occurrence of 16 in a
auto location = find( a.cbegin(), a.cend(), 16 );

if ( location != a.cend() ) // found 16
cout << "\nFound 16 at location " << ( location - a.cbegin() );
else // 16 not found
cout << "\n16 not found";

// locate first occurrence of 100 in a
location = find( a.cbegin(), a.cend(), 100 );

if ( location != a.cend() ) // found 100
cout << "\nFound 100 at location " << ( location - a.cbegin() );
else // 100 not found
cout << "\n100 not found";

// locate first occurrence of value greater than 10 in a
location = find_if( a.cbegin(), a.cend(), greater10 );

if ( location != a.cend() ) // found value greater than 10
cout << "\nThe first value greater than 10 is " << *location
<< " at location " << ( location - a.cbegin() );
else // no values greater than 10 were found
cout << "\nNo values greater than 10 were found";

// sort elements of a
sort( a.begin(), a.end() );
cout << "\na after sort: ";
copy( a.cbegin(), a.cend(), ostream_iterator< int >( cout, " " ) );

// use binary_search to locate 13 in a
if ( binary_search( a.cbegin(), a.cend(), 13 ) )
cout << "\n13 was found in a";
else
cout << "\n13 was not found in a";

// use binary search to locate 100 in a
if ( binary_search( a.cbegin(), a.cend(), 100 ) )
cout << "\n100 was found in a";
else
cout << "\n100 was not found in a";

// determine whether all of the elements of a are greater than 10
if ( all_of( a.cbegin(), a.cend(), greater10 ) )
cout << "\nall_of determines the elements in a are greater than 10";
else
cout << "\nSome elements in a are not greater than 10";
}
```

图 16.6 | 标准库搜索和排序算法。（第 1 部分，共 3 部分。）

