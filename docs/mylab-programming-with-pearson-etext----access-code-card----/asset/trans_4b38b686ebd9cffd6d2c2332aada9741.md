

容器中所有未被移除的元素。该算法返回一个定位于最后一个未被移除元素之后的迭代器。从迭代器位置到容器末尾的所有元素都具有未定义的值。

## remove_copy_if 算法

第 53 行使用 remove_copy_if 算法，将 a4 在从 a4.begin() 到（但不包括）a4.cend() 范围内且一元谓词函数 greater9 返回 true 的所有元素复制出来。这些元素从 c2.begin() 位置开始放置在 c2 中。作为前两个参数提供的迭代器必须是输入迭代器。作为第三个参数提供的迭代器必须是输出迭代器，以便被复制的元素可以赋值给复制位置。该算法返回一个定位于最后一个复制到 c2 中的元素之后的迭代器。

## 16.3.4 replace, replace_if, replace_copy and replace_copy_if

图 16.4 演示了使用算法 replace、replace_if、replace_copy 和 replace_copy_if 从序列中替换值。

```cpp
// Fig. 16.4: fig16_04.cpp
// Algorithms replace, replace_if, replace_copy and replace_copy_if.
#include <iostream>
#include <algorithm>
#include <array>
#include <iterator> // ostream_iterator
using namespace std;

bool greater9( int ); // predicate function prototype

int main()
{
   const size_t SIZE = 10;
   array< int, SIZE > init = { 10, 2, 10, 4, 16, 6, 14, 8, 12, 10 };
   ostream_iterator< int > output( cout, "" );

   array< int, SIZE > a1{ init }; // initialize with copy of init
   cout << "a1 before replacing all 10s:\n ";
   copy( a1.cbegin(), a1.cend(), output );

   // replace all 10s in a1 with 100
   replace( a1.begin(), a1.end(), 10, 100 );
   cout << "\na1 after replacing 10s with 100s:\n ";
   copy( a1.cbegin(), a1.cend(), output );

   array< int, SIZE > a2{ init }; // initialize with copy of init
   cout << "\na2 before replacing all 10s and copying:\n ";
   copy( a2.cbegin(), a2.cend(), output );

   // copy from a2 to c1, replacing 10s with 100s
   replace_copy_if( a2.cbegin(), a2.cend(), c1.begin(), 10, 100 );
   cout << "\n\nc1 after replacing all 10s in a2:\n ";
   copy( c1.cbegin(), c1.cend(), output );
   array< int, SIZE > a3( init ); // initialize with copy of init
   cout << "\n\na3 before replacing values greater than 9:\n ";
   copy( a3.cbegin(), a3.cend(), output );
   // replace values greater than 9 in a3 with 100
   replace_if( a3.begin(), a3.end(), greater9, 100 );
   cout << "\n\na3 after replacing all values greater"
      << "\nthan 9 with 100s:\n ";
   copy( a3.cbegin(), a3.cend(), output );
   array< int, SIZE > a4( init ); // initialize with copy of init
   array< int, SIZE > c2; // instantiate c2
   cout << "\n\na4 before replacing all values greater "
      << "\nthan 9 and copying:\n ";
   copy( a4.cbegin(), a4.cend(), output );
   // copy a4 to c2, replacing elements greater than 9 with 100
   replace_copy_if( a4.cbegin(), a4.cend(), c2.begin(), greater9, 100 );
   cout << "\n\nc2 after replacing all values greater than 9 in a4:\n ";
   copy( c2.cbegin(), c2.end(), output );
   cout << endl;
} // end main
// determine whether argument is greater than 9
bool greater9( int x )
{
   return x > 9;
} // end function greater9
```

```
a1 before replacing all 10s:
10 2 10 4 16 6 14 8 12 10
10 2 10 4 16 6 14 8 12 100s:
100 2 100 4 16 6 14 8 12 100

a2 before replacing all 10s and copying:
10 2 10 4 16 6 14 8 12 10
c1 after replacing all 10s in a2:
100 2 100 4 16 6 14 8 12 100

a3 before replacing all values greater than 9:
10 2 10 4 16 6 14 8 12 10
a3 after replacing all values greater
than 9 with 100s:
100 2 100 4 100 6 100 8 100 100

a4 before replacing all values greater than 9 and copying:
10 2 10 4 16 6 14 8 12 10
c2 after replacing all values greater than 9 in a4:
100 2 100 4 100 6 100 8 100 100
```

## replace 算法

第 22 行使用 replace 算法，将范围 a1.begin() 到（但不包括）a1.end() 中所有值为 10 的元素替换为新值 100。作为前两个参数提供的迭代器必须是前向迭代器，以便算法可以修改序列中的元素。

## replace_copy 算法

第 32 行使用 replace_copy 算法，复制范围 a2.cbegin() 到（但不包括）a2.cend() 中的所有元素，并将所有值为 10 的元素替换为新值 100。这些元素从 c1.begin() 位置开始复制到 c1 中。作为前两个参数提供的迭代器必须是输入迭代器。作为第三个参数提供的迭代器必须是输出迭代器，以便被复制的元素可以赋值给复制位置。该函数返回一个定位于最后一个复制到 c1 中的元素之后的迭代器。

## replace_if 算法

第 41 行使用 replace_if 算法，替换从 a3.begin() 到（但不包括）a3.end() 中所有使一元谓词函数 greater9 返回 true 的元素。函数 greater9（在第 60–63 行定义）在传递给它的值大于 9 时返回 true；否则返回 false。值 100 替换每个大于 9 的值。作为前两个参数提供的迭代器必须是前向迭代器。

## replace_copy_if 算法

第 53 行使用 replace_copy_if 算法，复制从 a4.cbegin() 到（但不包括）a4.cend() 的所有元素。使一元谓词函数 greater9 返回 true 的元素将被替换为值 100。这些元素从 c2.begin() 位置开始放置在 c2 中。作为前两个参数提供的迭代器必须是输入迭代器。作为第三个参数提供的迭代器必须是输出迭代器，以便被复制的元素可以赋值给复制位置。该算法返回一个定位于最后一个复制到 c2 中的元素之后的迭代器。

## 16.3.5 Mathematical Algorithms

图 16.5 演示了几种常见的数学算法，包括 random_shuffle、count、count_if、min_element、max_element、minmax_element、accumulate、for_each 和 transform。

```cpp
// Fig. 16.5: fig16_05.cpp
// Mathematical algorithms of the Standard Library.
#include <iostream>
#include <array> // algorithm definitions
#include <algorithm> // accumulate is defined here
#include <array>
#include <iterator>
using namespace std;

bool greater9( int ); // predicate function prototype

void outputSquare( int ); // output square of a value
int calculateCube( int ); // calculate cube of a value

int main()
{
const size_t SIZE = 10;
array< int, SIZE > a1 = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
ostream_iterator< int > output( cout, " " );

cout << "a1 before random_shuffle: ";
copy( a1.begin(), a1.end(), output );

random_shuffle( a1.begin(), a1.end() ); // shuffle elements of a1
cout << "\na1 after random_shuffle: ";
copy( a1.begin(), a1.end(), output );

array< int, SIZE > a2 = { 100, 2, 8, 1, 50, 3, 8, 8, 9, 10 };
cout << "\n\na2 contains: ";
copy( a2.begin(), a2.end(), output );

// count number of elements in a2 with value 8
result = count( a2.cbegin(), a2.cend(), 8 );
cout << "\nNumber of elements matching 8: " << result;

// count number of elements in a2 that are greater than 9
result = count_if( a2.cbegin(), a2.cend(), greater9 );
cout << "\nNumber of elements greater than 9: " << result;

// locate minimum element in a2
cout << "\n\nMinimum element in a2 is: ";
cout << *min_element( a2.cbegin(), a2.cend() );

// locate maximum element in a2
cout << "\n\nMaximum element in a2 is: ";
cout << *max_element( a2.cbegin(), a2.cend() );

// locate minimum and maximum elements in a2
auto minAndMax = minmax_element( a2.cbegin(), a2.cend() );
cout << "\nThe minimum and maximum elements in a2 are "
<< *minAndMax.first << " and " << *minAndMax.second
<< ", respectively;";

// calculate sum of elements in a1
cout << "\n\nThe total of the elements in a1 is: "
<< accumulate( a1.cbegin(), a1.cend(), 0 );

// output square of every element in a1
cout << "\n\nThe square of every integer in a1 is:\n";
for_each( a1.cbegin(), a1.cend(), outputSquare );

array< int, SIZE > cubes; // instantiate cubes
```

