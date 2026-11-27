

```
void swapping(int &a, int &b)
{
    int temp = a;
    a = b;
    b = temp;
}
```

这两个函数在编码上的唯一区别在于被交换变量的类型，因此这两个函数以及所有类似函数的逻辑都可以通过一个模板函数来捕获：

```
template <class T>
void swapping(T &a, T &b)
{
    T temp = a;
    a = b;
    b = temp;
}
```

此类模板函数可在标准 C++ 编译器随附的库中找到。该函数在库的头文件 <algorithm> 中声明，并演示了如何使用此库模板函数交换成对变量的内容。

程序 16-7

```
// This program demonstrates the use of the swap
// function template.
#include <iostream>
#include <string>
using namespace std;

// function prototype
template <class T>
void swap(T &, T &);

int main()
{
   // Get and swap two chars.
   char firstChar, secondChar;
   cout << "Enter two characters: ";
   cin >> firstChar >> secondChar;
   cout << firstChar << secondChar << endl;
   swap(firstChar, secondChar);
   cout << firstChar << secondChar << endl;

   // Get and swap two ints.
   int firstInt, secondInt;
   cout << "Enter two integers: ";
   cin >> firstInt >> secondInt;
   swap(firstInt, secondInt);
   cout << firstInt << ' ' << secondInt << endl;

   // Get and swap two strings.
   string firstString, secondString;
   cout << "Enter two strings: ";
   cin >> firstString >> secondString;
   swap(firstString, secondString);
   cout << firstString << ' ' << secondString << endl;
   return 0;
}
```

程序输出（示例输入以粗体显示）

```
Enter two characters: a [Enter]
A
Enter two integers: 12 45 [Enter]
45 12
Enter two strings: Ronald Reagan [Enter]
Reagan Ronald
```

### 在函数模板中使用运算符

本节前面展示的平方函数模板对其参数应用运算符 * 并返回结果。只要传递给它的参数类型支持 * 运算符，这就会正确工作。例如，它适用于 int 等数值类型。然而，对于没有乘法运算符 * 的类型，它不起作用。此外，平方模板可与任何重载了运算符 * 的用户定义类类型一起使用。如果将 square 与不支持运算符 * 的类型一起使用，将会出现错误。

请始终记住，模板仅适用于支持模板所使用操作的类型。例如，只有当类重载了这些运算符时，才能将其与对操作数应用关系运算符（如 <、<=、> 和 >=）的模板一起使用。

例如，由于 string 类重载了所有关系运算符，因此它可以与计算数组中项目最小值的模板函数一起使用。请进一步探究这一点。

程序 16-8

```
// This program illustrates the use of function templates.
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

// Template for minimum of an array.
template <class T>
T minimum(T arr[], int size)
{
    T smallest = arr[0]; // Initialize smallest

    for (int k = 1; k < size; k++)
        if (arr[k] < smallest)
            smallest = arr[k];

    return smallest;
}

int main()
{
    // The compiler creates int minimum(int [], int)
    int nums[] = {25, 35, 20, 10, 5};
    cout << "The minimum number is " << minimum(nums, 5) << endl;

    // The compiler creates string minimum(string [], int)
    string names[] = {"Bob", "Ann", "Joe", "Zelda", "Sam"};
    cout << "The minimum string is " << minimum(names, 5) << endl;

    return 0;
}
```

程序输出

```
The minimum number is 10
The minimum string is Bob
```

### 具有多种类型的函数模板

函数模板中可以使用多个泛型类型。下面是一个函数模板示例，它以一组值和一个整数值作为参数。该函数按顺序打印列表，然后按逆序打印列表。模板函数的类型参数使用标识符 T1、T2 和 T3 表示。

```
// This program illustrates the use of function templates
// with multiple types.
#include <iostream>
#include <iomanip>
using namespace std;

// template function
template <class T1, class T2, class T3>
void showReverse(T1 a1, T2 a2, T3 a3)
{
   cout << "Original order:\t" << a1 << " " << a2 << " " << a3 << endl;
   cout << "\t\t\t" << a3 << " " << a2 << " " << a1 << endl;
}

int main()
{
   showReverse('G', 'M', 'A');
   showReverse(100, "Done", 'A');
   return 0;
}
```

```
Program Output
Original order: G M A
Reversed order is: A M G
Original order is: 100 A Computer
Reversed order is: Computer A 100
Original order is: All 4 One
Reversed order is: One 4 All
```

注意：模板前缀中声明的每个类型参数必须在模板定义的某处使用。

### 使用函数模板进行重载

函数模板可以被重载。与常规函数一样，函数模板通过具有不同的参数列表来重载。例如，程序 16-10 中有两个版本的 showReverse。第一个版本接受两个参数，第二个版本接受三个参数。

```
// This program demonstrates an overloaded function template.
#include <iostream>
using namespace std;

template <class T>
T sumVal(T val1, T val2)
{
    return val1 + val2;
}

template <class T>
T sumVal(T val1, T val2, T val3)
{
    return val1 + val2 + val3;
}

int main()
{
    double num1, num2, num3;

    cout << "Enter two values: ";
    cin >> num1 >> num2;
    cout << "Their sum is " << sumVal(num1, num2) << endl;

    cout << "Enter three values: ";
    cin >> num1 >> num2 >> num3;
    cout << "Their sum is " << sumVal(num1, num2, num3) << endl;
    return 0;
}
```

程序输出（示例输入以粗体显示）

```
Enter two values: **12.5 6.9**[Enter]
Their sum is 19.4
Enter three values: **45.79 96.82 10.51**[Enter]
Their sum is 153.12
```

使用函数模板进行重载还有其他方式。例如，函数模板可以与该函数的非模板版本以及模板版本一起重载。只要它们各自具有不同的参数列表，就可以作为重载函数共存。

### 定义模板函数

在定义模板函数时，先编写函数的非模板版本，在测试通过后再将其转换为模板，这可能会有所帮助。转换的方法是在函数定义前加上适当的模板头，例如

```
template <class T>
```

然后系统地将相关类型替换为泛型类型 T。在定义 swap 函数的模板时，我们遵循了类似的过程。

### 检查点

- 16.4 编译器何时实际为函数模板生成代码？

- 16.7 函数

```
int maximum(int x, int y);
```

接收给定大小的整数数组并返回数组中最小元素的索引。定义一个像这样工作的模板，但允许使用小于运算符比较任何可比较类型的数组。

- 16.8 将类对象传递给使用运算符（如 * 或 >>）的函数模板时，必须确保什么？

- 16.9 编写函数模板的好方法是什么？

## 16.3 类模板

概念：模板也可用于创建泛型类和抽象数据类型。

每当需要多个具有相同算法的不同函数时，就会使用函数模板。同样，当需要多个使用相同算法的不同类时，就会使用类模板。每当需要多个使用相同算法但对某些数据成员的类型或其成员函数参数的类型进行不同操作的不同类时，都可以使用类模板。

声明类模板与声明函数模板类似，你使用 T、T1、T2 等标识符编写类，作为所选的模板类型参数。在使用适当编写的模板头声明类模板时。例如，假设我们想要定义一个名为 SimpleVector 的类模板，用于存储类型 T 的元素。在第 11 章中，我们表示一种泛型类型的数组，并添加了执行范围检查的重载运算符 []。通过对类模板 SimpleVector 添加适当的数据成员和构造函数，我们得到了以下模板：

```
template <class T>
class SimpleVector
{
private:
    T *aptr;            // To point to the array.
    int arraySize;      // Number of elements in the array.
    void subError();    // Handles subscripts out of range.

public:
    SimpleVector()      // Default Constructor
        {aptr = 0; arraySize = 0;}
    SimpleVector(int);  // Constructor
    SimpleVector(const SimpleVector &); // Copy constructor
    ~SimpleVector();    // Destructor
    int size()
        {return arraySize;}
    T &operator[](int); // Overloads [] operator
    void print();       // Outputs the array elements
};
```

此类模板将在动态生成的数组中存储类型 T 的元素。名为 aptr 的指针将指向该数组。该指针指向数组的基址，声明为类型 T*，即指向 T 的指针。同样，arraySize 成员变量将保存类型 int 的值。然而，请注意，表示数组中存储元素数量的 size 成员函数和成员变量 arraySize 均为 int 类型。这很合理，因为数组中的元素数量始终是整数，无论数组存储的元素类型是什么。

你可以将 SimpleVector 模板视为一种通用模式，可用于创建 SimpleVector 类来保存

