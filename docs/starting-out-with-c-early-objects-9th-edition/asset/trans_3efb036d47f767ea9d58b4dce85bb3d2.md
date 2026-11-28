

## VideoNote 编写函数模板

Here is a function template for the square function:

```
template <class T>
T square(T number)
{
    return number * number;
}
```

函数模板的开头由一个*模板前缀*标记，它以关键字*template*开始。接下来是一组尖括号，其中包含模板中使用的一个或多个泛型数据类型。泛型数据类型以关键字*class*开头，后跟一个代表数据类型的参数名称。刚才给出的示例只使用了一个，名为 T。（如果有更多，它们将由逗号分隔。）之后，函数定照常编写，只是用类型参数替换实际数据类型名称。在示例中，函数头读作

```
T square(T number)
```

T 是类型参数，或泛型数据类型。该头定义 square 为一个返回类型 T 值的函数，并使用一个名为 *number* 的参数，该参数也是类型 T。

如前所述，编译器检查对 square 的每次调用，并为 T 填充适当的数据类型。例如，以下调用使用 *int* 参数：

```
int y, x = 4;
y = square(x);
```

此代码将导致编译器生成以下函数：

```
int square(int number)
{
    return number * number;
}
```

而语句

```
double y, d = 6.2;
y = square(d);
```

将导致生成以下函数

```
double square(double number)
{
    return number * number;
}
```

程序 16-6 演示了如何使用此函数模板。

## 程序 16-6

```
1 // This program uses a function template.
2 #include <iostream>
3 #include <iomanip>
4 using namespace std;
```

### 程序 16-6（续）

```
// Template definition for square function
template <class T>
T square(T number)
{
    return number * number;
}

int main()
{
    cout << setprecision(5);

    // Get an integer and compute its square
    cout << "Enter an integer: ";
    int iValue;
    cin >> iValue;

    // The compiler creates int square(int) at the first
    // occurrence of a call to square with an int argument
    cout << "The square is " << square(iValue);

    // Get a double and compute its square
    cout << "\nEnter a double: ";
    double dValue;
    cin >> dValue;

    // The compiler creates double square(double) at the first
    // occurrence of a call to square with a double argument
    cout << "The square is " << square(dValue) << endl;

    return 0;
}
```

### 程序输出，示例输入以粗体显示

请输入一个整数：3[Enter]
平方是 9
请输入一个双精度浮点数：8.3[Enter]
平方是 68.89

> NOTE: 函数模板中定义的所有类型参数必须在函数参数列表中至少出现一次。

由于编译器在程序 16-6 中遇到了两次对 square 的调用，每次的参数类型都不同，因此它生成了该函数的两个实例代码：一个具有 int 参数和 int 返回类型，另一个具有 double 参数和 double 返回类型。图 16-1 对此进行了说明。

## 图 16-1

![](img/b0fd593dc94af7459b788a558d2ae110_1036_0.png)

请注意，在程序 16-6 中，模板出现在对 square 的所有调用之前。与常规函数一样，编译器在遇到对模板函数的调用时，必须已经知道模板的内容。因此，模板应放置在程序顶部附近或头文件中。

> **注意：** 函数模板仅是函数的规范，本身不会导致内存使用。当编译器遇到对模板函数的调用时，才会在内存中创建该函数的实际实例。

## swap 函数模板

在许多应用程序中，需要交换同类型两个变量的内容。例如，在对整数数组进行排序时，需要以下函数：

```
void swap(int &a, int &b)
{
    int temp = a;
    a = b;
    b = temp;
}
```

而在对字符串对象数组进行排序时，需要以下函数：

```
void swap(string &a, string &b)
{
    string temp = a;
    a = b;
    b = temp;
}
```

因为这两个函数在编码上的唯一区别在于被交换变量的类型，所以这两个函数以及所有类似函数的逻辑都可以用一个模板函数来捕获：

```
template <class T>
void swap(T &a, T &b)
{
   T temp = a;
   a = b;
   b = temp;
}
```

此类模板函数可在标准 C++ 编译器附带的库中找到。该函数在 algorithm 头文件中声明。程序 16-7 演示了使用此库模板函数交换变量对的内容。

## 程序 16-7

```
1 // This program demonstrates the use of the swap
2 // function template.
3 #include <iostream>
4 #include <string>
5 #include <algorithm> // Needed for swap
6 using namespace std;
7
8 int main()
9 {
10 // Get and swap two chars
11 char firstChar, secondChar;
12 cout << "Enter two characters: ";
13 cin >> firstChar >> secondChar;
14 swap(firstChar, secondChar);
15 cout << firstChar << " " << secondChar << endl;
16
17 // Get and swap two ints
18 int firstInt, secondInt;
19 cout << "Enter two integers: ";
20 cin >> firstInt >> secondInt;
21 swap(firstInt, secondInt);
22 cout << firstInt << " " << secondInt << endl;
23
24 // Get and swap two strings
25 cout << "Enter two strings: ";
26 string firstString, secondString;
27 cin >> firstString >> secondString;
28 swap(firstString, secondString);
29 cout << firstString << " " << secondString << endl;
30 return 0;
31 }
```

### 程序输出，示例输入以粗体显示

请输入两个字符：a b[Enter]
b a
请输入两个整数：12 45[Enter]
45 12
请输入两个字符串：Ronald Reagan[Enter]
Reagan Ronald

## 在函数模板中使用运算符

本节前面展示的 square 函数模板对其参数应用 * 运算符。只要传递给它的参数类型支持 * 运算符，square 模板就能正确工作。例如，它适用于 int、long 和 double 等数值类型，因为所有这些类型都有乘法运算符 *。此外，square 模板还适用于任何重载 * 运算符的用户定义类类型。如果 square 用于不支持 * 运算符的类型，将会出现错误。

请始终记住，模板仅适用于支持模板所使用操作的类型。例如，只有当类重载了这些运算符时，才能将其与对其类型参数应用 <、<= 和 != 等关系运算符的模板一起使用。

例如，由于 string 类重载了所有关系运算符，因此它可以与计算项目数组最小值的模板函数一起使用。程序 16-8 说明了这一点。

```
// This program illustrates the use of function templates.
#include <string>
#include <iostream>
using namespace std;

// Template for minimum of an array
template <class T>
T minimum(T arr[], int size)
{
   T smallest = arr[0];
   for (int k = 1; k < size; k++)
   {
      if (arr[k] < smallest)
         smallest = arr[k];
   }
   return smallest;
}

int main()
{
   // The compiler creates int minimum(int [], int)
   // when you pass an array of int
   int arr1[] = {40, 20, 35};
   cout << "The minimum number is " << minimum(arr1, 3)
        << endl;

   // The compiler creates string minimum(string [], int)
   // when you pass an array of string
   string arr2[] = {"Zoe", "Snoopy", "Bob", "Waldorf"};
   cout << "The minimum string is " << minimum(arr2, 4)
        << endl;

   return 0;
}
```

### 程序 16-8（续）

### 程序输出

最小数字是 20
最小字符串是 Bob

## 具有多种类型的函数模板

函数模板中可以使用多个泛型类型。程序 16-9 是一个示例函数，它接受三个任意可打印类型的值作为参数，按顺序打印列表，然后按逆序打印列表。模板函数的类型参数使用标识符 T1、T2 和 T3 表示。

## 程序 16-9

```
// This program illustrates the use of function templates
// with multiple types.

#include <iostream>
#include <string>
using namespace std;

// Template function
template <class T1, class T2, class T3>
void echoAndReverse(T1 a1, T2 a2, T3 a3)
{
   cout << "Original order is: "
        << a1 << " " << a2 << " " << a3 << endl;
   cout << "Reversed order is: "
        << a3 << " " << a2 << " " << a1 << endl;
}

int main()
{
   echoAndReverse("Computer", 'A', 18);
   echoAndReverse("One", 4, "A11");
   return 0;
}
```

### 程序输出

原始顺序是：Computer A 18
逆序是：18 A Computer
原始顺序是：One 4 A11
逆序是：A11 4 One

> **注意：** 模板前缀中声明的每个类型参数必须在模板定义的某处使用。

## 使用函数模板进行重载

函数模板可以重载。与常规函数一样，函数模板通过具有不同的参数列表来重载。例如，有两个重载的

