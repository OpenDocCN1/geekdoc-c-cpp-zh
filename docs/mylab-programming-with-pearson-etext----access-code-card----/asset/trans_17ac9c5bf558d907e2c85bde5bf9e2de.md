

```cpp
// Fig. 6.24: fig06_24.cpp
// Name mangling to enable type-safe linkage.

// function square for int values
int square( int x )
{
   return x * x;
} // end function square

// function square for double values
double square( double y )
{
   return y * y;
} // end function square

// function that receives arguments of types
// int, float, char and int &
void nothing( int a, float b, char c, int &d )
{ // empty function body
} // end function nothing1

// function that receives arguments of types
// char, int, float & double &
int nothing2( char a, int b, float &c, double &d )
{
   return 0;
} // end function nothing2

int main()
{
   return 0;
} // end main
```

```
_Z6squarei
_Z6squared
_Z8nothingiicRi
_Z8nothing2cifRd
main
```

## 图 6.24 | 启用类型安全链接的名称修饰

编译器仅使用参数列表来区分重载函数。此类函数不必具有相同数量的参数。在使用默认参数重载函数时需谨慎，因为这可能导致歧义。

> **常见编程错误 6.11**
> _带有省略默认参数的函数可能以与另一个重载函数相同的方式被调用；这是一个编译错误。例如，如果程序中同时包含一个显式不接受参数的函数和一个同名且所有参数均为默认参数的函数，则在尝试使用该函数名进行不传递参数的调用时会导致编译错误。编译器无法确定应选择哪个函数版本。_

## 重载运算符

在第 10 章中，我们将讨论如何重载运算符以定义它们应如何对用户定义数据类型的对象进行操作。事实上，到目前为止，我们一直在使用许多重载运算符，包括针对所有基本类型重载的流插入 `<<` 和流提取 `>>` 运算符。我们将在第 10 章中详细介绍重载 `<<` 和 `>>`，以便能够处理用户定义类型的对象。

## 6.19 函数模板

重载函数通常用于执行类似操作，但针对不同数据类型涉及不同的程序逻辑。如果每种数据类型的程序逻辑和操作都相同，则可以使用函数模板以更紧凑、更方便的方式进行重载。你只需编写一个函数模板定义。根据对此函数调用中提供的参数类型，C++会自动生成单独的函数模板特例化，以适当地处理每种类型的调用。因此，定义单个函数模板本质上定义了一整组重载函数。

图 6.25 显示了一个最大值函数模板（第 3–17 行），用于确定三个值中的最大值。所有函数模板定义都以模板关键字（第 3 行）开头，后跟用尖括号（`<` 和 `>`）括起来的函数模板模板参数列表。模板参数列表中的每个参数（通常称为形式类型参数）前面都有关键字 `typename` 或关键字 `class`（在此上下文中它们是同义词）。形式类型参数是基本类型或用户定义类型的占位符。这些占位符（在此例中为 `T`）用于指定函数参数的类型（第 4 行）、指定函数的返回类型（第 4 行）以及在函数定义体内声明变量（第 6 行）。函数模板的定义方式与其他函数相同，但使用形式类型参数作为实际数据类型的占位符。

```cpp
// Fig. 6.25: maximum.h
// Function template maximum header.
template < typename T > // or template< class T >
T maximum( T value1, T value2, T value3 )
{
   T maximumValue = value1; // assume value1 is maximum

   // determine whether value2 is greater than maximumValue
   if ( value2 > maximumValue )
      maximumValue = value2;

   // determine whether value3 is greater than maximumValue
   if ( value3 > maximumValue )
      maximumValue = value3;

   return maximumValue;
} // end function template maximum
```

图 6.25 | 函数模板 maximum 头。

函数模板声明一个单一的形式类型参数 `T`（第 3 行），作为函数 `maximum` 要测试的数据类型的占位符。类型参数的名称在特定模板定义的模板参数列表中必须是唯一的。当编译器在程序源代码中检测到 `maximum` 调用时，传递给 `maximum` 的数据类型会在整个模板定义中替换 `T`，并且 C++ 会创建一个完整函数来确定指定数据类型三个值中的最大值——所有三个值必须具有相同的类型，因为在此示例中我们只使用一个类型参数。然后编译新创建的函数——模板是一种代码生成手段。

图 6.26 使用最大值函数模板分别确定三个 `int` 值、三个 `double` 值和三个 `char` 值中的最大值（第 17、27 和 37 行）。第 17、27 和 37 行的调用会创建单独的函数——分别期望三个 `int` 值、三个 `double` 值和三个 `char` 值。

```cpp
1 // Fig. 6.26: fig06_26.cpp
2 // Function template maximum test program.
3
4 #include <iostream>
5 //#include "maximum.h" // include definition of function template maximum
6 using namespace std;
7
8 int main()
9 {
10 // demonstrate maximum with int values
11 int int1, int2, int3;
12
13 cout << "Input three integer values: ";
14 cin >> int1 >> int2 >> int3;
15
16 // invoke int version of maximum
17 cout << "The maximum integer value is: "
18 << maximum( int1, int2, int3 );
19
20 // demonstrate maximum with double values
21 double double1, double2, double3;
22
23 cout << "\n\nInput three double values: ";
24 cin >> double1 >> double2 >> double3;
25
26 // invoke double version of maximum
27 cout << "The maximum double value is: "
28 << maximum( double1, double2, double3 );
29
30 // demonstrate maximum with char values
31 char char1, char2, char3;
32
33 cout << "\n\nInput three characters: ";
34 cin >> char1 >> char2 >> char3;
35
36 // invoke char version of maximum
37 cout << "The maximum character value is: "
38 << maximum( char1, char2, char3 ) << endl;
39 } // end main
```

```
Input three integer values: 1 2 3
The maximum integer value is: 3

Input three double values: 3.3 2.2 1.1
The maximum double value is: 3.3

Input three characters: A C B
The maximum character value is: C
```

图 6.26 | 函数模板最大值测试程序。（第 2 部分，共 2 部分）。

为类型 `int` 创建的函数模板特例化将每个 `T` 替换为 `int`，如下所示：

```cpp
int maximum( int value1, int value2, int value3 )
{
   int maximumValue = value1; // assume value1 is maximum

   // determine whether value2 is greater than maximumValue
   if ( value2 > maximumValue )
      maximumValue = value2;

   // determine whether value3 is greater than maximumValue
   if ( value3 > maximumValue )
      maximumValue = value3;

   return maximumValue; } // end function template maximum
```

## C++11—函数的后置返回类型

C++11 引入了函数的后置返回类型。要指定后置返回类型，请在函数名前放置关键字 `auto`，然后在函数参数列表后跟上 `->` 和返回类型。例如，要为函数模板 `maximum`（图 6.25）指定后置返回类型，你可以编写

```cpp
template < typename T >
auto maximum( T x, T y, T z ) -> T
```

在构建更复杂的函数模板时，有些情况只允许使用后置返回类型。此类复杂函数模板超出了本书的范围。

## 6.20 递归

对于某些问题，让函数调用自身很有用。递归函数是直接或间接（通过另一个函数）调用自身的函数。[注意：C++ 标准文档指出，`main` 不应在程序中或递归地被调用。其唯一目的是作为程序执行的起点。] 本节和下一节将介绍递归的简单示例。递归在高级计算机科学课程中有详细讨论。图 6.32（第 6.22 节末尾）总结了本书中广泛的递归示例和练习。

### 递归概念

我们首先从概念上考虑递归，然后检查包含递归函数的程序。递归问题求解方法有许多共同元素。

