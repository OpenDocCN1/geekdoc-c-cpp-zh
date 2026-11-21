

```cpp
// function main begins program execution
int main()
{
   // two-dimensional array of student grades
   array< array< int, GradeBook::tests >, GradeBook::students > grades =
      { { 87, 96, 70 },
         { 68, 87, 90 },
         { 94, 100, 90 },
         { 100, 81, 82 },
         { 83, 65, 85 },
         { 78, 87, 65 },
         { 85, 75, 83 },
         { 91, 94, 100 },
         { 76, 72, 84 },
         { 87, 93, 73 } };
   GradeBook myGradeBook(
      "CS101 Introduction to C++ Programming", grades );
   myGradeBook.displayMessage();
   myGradeBook.processGrades();
} // end main
```

图 7.24 | 使用二维成绩数组创建 GradeBook 对象，然后调用成员函数 processGrades 来分析它们。（第 2 部分，共 2 部分）

## 7.10 C++ 标准库类模板 vector 简介

我们现在介绍 C++ 标准库类模板 vector，它与类模板 array 相似，但也支持动态调整大小。除了修改 vector 的功能之外，图 7.25 中显示的其他功能也适用于数组。标准类模板 vector 定义在头文件 <vector>（第 5 行）中，并属于命名空间 std。第 15 章讨论了 vector 的完整功能。在本节末尾，我们将演示类 vector 的边界检查功能，并介绍 C++ 的异常处理机制，该机制可用于检测和处理越界的 vector 索引。

```cpp
// Fig. 7.25: fig07_25.cpp
// Demonstrating C++ Standard Library class template vector.
#include <iostream>
#include <iomanip>
#include <vector>
using namespace std;

void outputVector( const vector< int > & ); // display the vector
void inputVector( vector< int > & ); // input values into the vector

int main()
{
   vector < int > integers1( 7 ); // 7-element vector< int >
   vector < int > integers2( 10 ); // 10-element vector< int >

   // print integers1 size and contents
   cout << "Size of vector integers1 is " << integers1.size()
      << "\nvector after initialization:" << endl;
   outputVector( integers1 );

   // print integers2 size and contents
   cout << "\nSize of vector integers2 is " << integers2.size()
      << "\nvector after initialization:" << endl;
   outputVector( integers2 );

   // input and print integers1 and integers2
   cout << "\nEnter 17 integers:" << endl;
   inputVector( integers1 );
   inputVector( integers2 );

   cout << "\nAfter input, the vectors contain:\n"
      << "integers1:" << endl;
   outputVector( integers1 );
   cout << "integers2:" << endl;
   outputVector( integers2 );

   // use inequality (!=) operator with vector objects
   cout << "\nEvaluating: integers1 != integers2" << endl;

   if ( integers1 != integers2 )
      cout << "integers1 and integers2 are not equal" << endl;

   // create vector integers3 using integers1 as an
   // initializer; print size and contents
   vector < int > integers3( integers1 ); // copy constructor

   cout << "\nSize of vector integers3 is " << integers3.size()
      << "\nvector after initialization:" << endl;
   outputVector( integers3 );

   // use overloaded assignment (=) operator
   cout << "\nAssigning integers2 to integers1:" << endl;
   integers1 = integers2; // assign integers2 to integers1

   cout << "integers1:" << endl;
   outputVector( integers1 );
   cout << "integers2:" << endl;
   outputVector( integers2 );

   // use equality (==) operator with vector objects
   cout << "\nEvaluating: integers1 == integers2" << endl;

   if ( integers1 == integers2 )
      cout << "integers1 and integers2 are equal" << endl;

   // use square brackets to use the value at location 5 as an rvalue
   cout << "integers1[5] is " << integers1[ 5 ];

   // use square brackets to create lvalue
   cout << "\n\nAssigning 1000 to integers1[5]" << endl;
   integers1[ 5 ] = 1000;
   cout << "integers1:" << endl;
   outputVector( integers1 );

   // attempt to use out-of-range subscript
   try
   {
      cout << "\nAttempt to display integers1.at( 15 )" << endl;
      cout << integers1.at( 15 ) << endl; // ERROR: out of range
   } // end try
   catch ( out_of_range &ex )
   {
      cerr << "An exception occurred: " << ex.what() << endl;
   } // end catch

   // changing the size of a vector
   cout << "\nCurrent integers3 size is: " << integers3.size() << endl;
   integers3.push_back( 1000 ); // add 1000 to the end of the vector
   cout << "\nNew integers3 size is: " << integers3.size() << endl;
   cout << "integers3 now contains: ";
   outputVector( integers3 );

} // end main

// output vector contents
void outputVector( const vector< int > &array )
{
   for ( int item : array )
      cout << item << " ";

   cout << endl;
} // end function outputVector

// input vector contents
void inputVector( vector< int > &array )
{
   for ( int &item : array )
      cin >> item;

} // end function inputVector
```

```
Size of vector integers1 is 7
vector after initialization:
0 0 0 0 0 0 0
Size of vector integers2 is 10
vector after initialization:
0 0 0 0 0 0 0 0 0 0

Enter 17 integers:
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17
After input, the vectors contain:
integers1:
1 2 3 4 5 6 7
integers2:
8 9 10 11 12 13 14 15 16 17
Evaluating: integers1 != integers2
integers1 and integers2 are not equal
Size of vector integers3 is 7
vector after initialization:
1 2 3 4 5 6 7
Assigning integers2 to integers1:
integers1:
8 9 10 11 12 13 14 15 16 17
integers2:
8 9 10 11 12 13 14 15 16 17
Evaluating: integers1 == integers2
integers1 and integers2 are equal
integers1[5] is 13
Assigning 1000 to integers1[5]
integers1:
8 9 10 11 12 1000 14 15 16 17
Attempt to display integers1.at( 15 )
An exception occurred: vector::at
Current integers3 size is: 7
New integers3 size is: 8
integers3 now contains: 1 2 3 4 5 6 7 1000
```

图 7.25 | 演示 C++ 标准库类模板 vector。（第 4 部分，共 4 部分）

### 创建 vector 对象

第 14–15 行创建两个存储 int 类型值的 vector 对象——integers1 包含七个元素，integers2 包含 10 个元素。默认情况下，每个 vector 对象的所有元素都设置为 0。与数组一样，可以通过将 vector<int> 中的 int 替换为适当的类型来定义存储大多数数据类型的 vector。

### vector 成员函数 size；函数 outputVector

第 18 行使用 vector 成员函数 size 获取 integers1 的大小（即元素个数）。第 20 行将 integers1 传递给函数 outputVector（第 96–102 行），该函数使用基于范围的 for 语句来获取 vector 中每个元素的值以进行输出。与类模板 array 一样，您也可以使用计数器控制的循环和下标（[]）运算符来完成此操作。第 23 行和第 25 行为 integers2 执行相同的任务。

### 函数 inputVector

第 29–30 行将 integers1 和 integers2 传递给函数 inputVector（第 105–109 行），以从用户读取每个 vector 元素的值。该函数使用带有引用 int 的范围变量的基于范围的 for 语句来形成左值，用于将输入值存储在每个 vector 元素中。

### 比较 vector 对象的不等性

第 41 行演示了可以使用 != 运算符相互比较 vector 对象。如果两个 vector 的内容不相等，则运算符返回 true；否则返回 false。

### 使用另一个 vector 的内容初始化一个 vector

C++ 标准库类模板 vector 允许您创建一个新的 vector 对象，并使用现有 vector 的内容对其进行初始化。第 46 行创建 vector 对象 integers3，并使用 integers1 的副本对其进行初始化。这会调用 vector 所谓的拷贝构造函数来执行复制操作。您将在第 10 章详细了解拷贝构造函数。第 48–50 行输出 integers3 的大小和内容，以证明其已正确初始化。

### 赋值 vector 并比较 vector 的相等性

第 54 行将 integers2 赋值给 integers1，演示了赋值（=）运算符可用于 vector 对象。第 56–59 行输出两个对象的内容，以显示它们现在包含相同的值。然后，第 64 行使用相等（==）运算符将 integers1 与 integers2 进行比较，以确定第 54 行的赋值后两个对象的内容是否相等（确实相等）。

### 使用 [] 运算符访问和修改 vector 元素

第 68 行和第 70 行使用方括号（[]）来获取 vector 元素，并分别将其用作右值和左值。回顾第 5.9 节，右值不能修改，但左值可以。与数组一样，C++ 不要求在使用方括号访问 vector 元素时执行边界检查。因此，您必须确保使用 [] 的操作不会意外尝试操作 vector 边界之外的元素。然而，标准类模板 vector 在其成员函数 at 中提供边界检查（类模板 array 也是如此），我们将在第 80 行使用它，并稍后进行讨论。

### 异常处理：处理越界下标

异常指示程序执行过程中发生的问题。“异常”这一名称表明该问题很少发生——如果“规则”是语句通常能正确执行，那么问题就代表“规则之外的例外”。异常处理使您能够创建容错程序，这些程序可以解决（或处理）异常。在许多情况下，这允许程序继续执行，仿佛未遇到任何问题。例如，图 7.25 仍能运行至完成，尽管曾尝试访问越界的下标。更严重的问题可能会阻止程序继续正常执行，而是要求程序通知用户问题，然后终止。当函数检测到问题时，例如

- 有些编译器提供边界检查选项，以帮助防止缓冲区溢出。

