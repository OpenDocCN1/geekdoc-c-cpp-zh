

## 程序 16-8（续）

```cpp
// Get and swapVars two chars
cout << "Enter two characters: ";
cin >> firstChar >> secondChar;
swapVars(firstChar, secondChar);
cout << firstChar << " " << secondChar << endl;

// Get and swapVars two ints
cout << "Enter two integers: ";
cin >> firstInt >> secondInt;
swapVars(firstInt, secondInt);
cout << firstInt << " " << secondInt << endl;

// Get and swapVars two doubles
cout << "Enter two floating-point numbers: ";
cin >> firstDouble >> secondDouble;
swapVars(firstDouble, secondDouble);
cout << firstDouble << " " << secondDouble << endl;
return 0;
}
```

## 程序输出（示例输入以粗体显示）

Enter two characters: **A B** [回车]
B
A
Enter two integers: **5 10** [回车]
10
5
Enter two floating-point numbers: **1.2 9.6** [回车]
9.6 1.2

## 在函数模板中使用运算符

前面所示的 square 模板对 number 参数使用了 * 运算符。只要 number 是 int、float 等原始数据类型，这就能正常工作。但是，如果将用户定义的类对象传递给 square 函数，则该类必须包含重载 * 运算符的代码。否则，编译器将生成一个带有错误的函数。

请始终记住，传递给函数模板的类对象必须支持函数将对该对象执行的所有操作。例如，如果函数对对象执行比较（使用 >、<、== 或其他关系运算符），则这些运算符必须由类对象重载。

## 具有多种类型的函数模板

函数模板可以使用多个泛型类型。每种类型都必须有自己的参数，如程序 16-9 所示。该程序使用一个名为 largest 的函数模板。该模板使用两个类型参数：T1 和 T2。函数会比较参数 var1 和 var2 的大小，并返回两者中较大者所占的字节数。由于函数参数指定了不同的类型，从此模板生成的函数可以接受两个不同类型的参数。

## 程序 16-9

```cpp
// This program demonstrates a function template
// with two type parameters.
#include <iostream>
using namespace std;

template <class T1, class T2>
int largest(const T1 &var1, T2 &var2)
{
   if (sizeof(var1) > sizeof(var2))
      return sizeof(var1);
   else
      return sizeof(var2);
}

int main()
{
   int i = 0;
   char c = ' ';
   float f = 0.0;
   double d = 0.0;

   cout << "Comparing an int and a double, the largest\n"
        << "of the two is " << largest(i, d) << " bytes.\n";
   cout << "Comparing a char and a float, the largest\n"
        << "of the two is " << largest(c, f) << " bytes.\n";
   return 0;
}
```

### 程序输出

比较 int 和 double，两者中较大的
占用 8 个字节。
比较 char 和 float，两者中较大的
占用 4 个字节。

> 注意：模板前缀中声明的每个类型参数都必须在模板定义的某处使用。

## 使用函数模板进行重载

函数模板可以重载。与常规函数一样，函数模板通过具有不同的参数列表来重载。例如，程序 16-10 中有两个重载版本的 sum 函数。第一个版本接受两个参数，第二个版本接受三个参数。

## 程序 16-10

```cpp
// This program demonstrates an overloaded function template.
#include <iostream>
using namespace std;

template <class T>
T sum(T val1, T val2)
{
   return val1 + val2;
}

template <class T>
T sum(T val1, T val2, T val3)
{
   return val1 + val2 + val3;
}

int main()
{
   int num1, num2, num3;

   // Get two values and display their sum.
   cout << "Enter two values: ";
   cin >> num1 >> num2;
   cout << "Their sum is " << sum(num1, num2) << endl;

   // Get three values and display their sum.
   cout << "Enter three values: ";
   cin >> num1 >> num2 >> num3;
   cout << "Their sum is " << sum(num1, num2, num3) << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

Enter two values: **12.5 6.9 [回车]**
他们的和是 19.4
Enter three values: **45.76 98.32 10.51 [回车]**
他们的和是 154.59

使用函数模板进行重载还有其他方式。例如，一个程序可能同时包含一个函数的常规（非模板）版本和模板版本。只要它们各自具有不同的参数列表，就可以作为重载函数共存。

## 16.3 软件工程聚焦：定义模板时从何入手

通常，将现有函数转换为模板比从头编写模板更容易。本着这一原则，设计函数模板时应先将其编写为常规函数。例如，程序 16-8 中的 swapVars 模板最初可能类似于以下内容：

```cpp
void swapVars(int &var1, int &var2)
{
   int temp;

   temp = var1;
   var1 = var2;
   var2 = temp;
}
```

在该函数经过适当测试和调试后，将其转换为模板是一个简单的过程。首先添加 template <class T> 标头，然后将所有必须更改的 int 引用替换为数据类型参数 T。

![](img/cb50af9c16179642c9b2f83307a76847_1000_0.png)

## 检查点

myprogramminglab www.myprogramminglab.com

- 16.6 编译器何时实际为函数模板生成代码？

- 16.7 以下函数接受一个 int 参数，并将其值的一半作为 double 返回：

```cpp
double half(int number)
{
   return number / 2.0;
}
```

- 编写一个模板来实现此函数，以接受任何类型的参数。

- 16.8 当将类对象传递给使用运算符（如 * 或 ->）的函数模板时，必须确保什么？

- 16.9 编写函数模板的最佳方法是什么？

## 16.4 类模板

概念：模板也可用于创建泛型类和抽象数据类型。类模板允许创建一个类的通用版本，而无需重复代码来处理多种数据类型。

回顾第 14 章中的 IntArray 类。通过重载 [ ] 运算符，该类允许实现执行边界检查的 int 数组。但是，假设您希望为其他数据类型提供此类的版本？当然，您可以设计专门的类，例如 LongArray、FloatArray、DoubleArray 等等。更好的解决方案是设计一个可用于任何原始数据类型的单个类模板。在本节中，我们将把 IntArray 类转换为名为 SimpleVector 的泛型模板。

声明类模板与声明函数模板非常相似。首先，将模板前缀（例如 template<class T>）放在类声明之前。与函数模板一样，T（或您选择使用的任何标识符）是数据类型参数。然后，在整个类声明中，在希望支持任何数据类型的地方使用数据类型参数。以下是 SimpleVector 类模板声明。

### SimpleVector.h 的内容

```cpp
1 // SimpleVector class template
2 #ifndef SIMPLEVECTOR_H
3 #define SIMPLEVECTOR_H
4 #include <iostream>
5 #include <new> // Needed for bad_alloc exception
6 #include <cstdlib> // Needed for the exit function
7 using namespace std;
8
9 template <class T>
10 class SimpleVector
11 {
12 private:
13 T *aptr; // To point to the allocated array
14 int arraySize; // Number of elements in the array
15 void memError(); // Handles memory allocation errors
16 void subError(); // Handles subscripts out of range
17
18 public:
19 // Default constructor
20 SimpleVector()
21 { aptr = 0; arraySize = 0;}
22
23 // Constructor declaration
24 SimpleVector(int);
25
26 // Copy constructor declaration
27 SimpleVector(const SimpleVector &);
28
29 // Destructor declaration
30 ~SimpleVector();
31
32 // Accessor to return the array size
33 int size() const
34 { return arraySize; }
35
36 // Accessor to return a specific element
37 T getElementAt(int position);
38
39 // Overloaded [] operator declaration
40 T &operator[](const int &);
41 };
42
43 ****************************************************************
44 // Constructor for SimpleVector class. Sets the size of the *
45 // array and allocates memory for it. *
46 ****************************************************************
```

