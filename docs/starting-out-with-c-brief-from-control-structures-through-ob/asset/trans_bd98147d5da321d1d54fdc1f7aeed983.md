

然后用于为数组动态分配足够的内存。构造函数的最后一步是在数组的所有元素中存储零：

```cpp
for (int count = 0; count < arraySize; count++)
    *(aptr + count) = 0;
```

该类在第24行至第30行还有一个拷贝构造函数，当用另一个对象的数据初始化类对象时使用它：

```cpp
IntArray::IntArray(const IntArray &obj)
{
    arraySize = obj.arraySize;
    aptr = new int [arraySize];
    for(int count = 0; count < arraySize; count++)
        *(aptr + count) = *(obj.aptr + count);
}
```

初始化对象的引用被传递给参数obj。一旦为数组成功分配内存，构造函数就会将obj数组中的所有值复制到调用对象的数组中。

析构函数（在第36行至第40行）只是释放类构造函数分配的内存。不过，首先它会检查arraySize的值，以确保数组至少有一个元素：

```cpp
IntArray::~IntArray()
{
    if (arraySize > 0)
        delete [] aptr;
}
```

[]运算符的重载方式与其他运算符类似。operator[]函数的定义出现在第59行至第64行：

```cpp
int &IntArray::operator[](const int &sub)
{
    if (sub < 0 || sub >= arraySize)
        subscriptError();
    return aptr[sub];
}
```

operator[]函数只能有一个参数。所示的函数使用整数的常量引用。该参数保存表达式中方括号内的值。例如，如果table是一个IntArray对象，则在以下语句中，数字12将被传递给sub参数：

```cpp
cout << table[12];
```

在函数内部，sub参数中的值由以下if语句进行测试：

```cpp
if (sub < 0 || sub >= arraySize)
    subscriptError();
```

该语句判断sub是否在数组的下标范围内。如果sub小于0或大于等于arraySize，则它不是有效下标，因此会调用subscriptError函数。如果sub在范围内，函数将其用作数组的偏移量，并返回存储在该位置的值的引用。

上述函数一个至关重要的方面是其返回类型。至关重要的是，函数应返回一个整数的引用，而不仅仅是一个整数。这样做的原因是，必须能够使用如下表达式：

```
table[5] = 27;
```

请记住，内置的=运算符要求其左侧的对象是一个左值。左值必须表示可修改的内存位置，例如变量。函数的整数返回值不是左值。如果operator[]函数仅返回一个整数，则它不能用于创建放置在赋值运算符左侧的表达式。

然而，整数的引用是一个左值。如果operator[]函数返回一个引用，则它可以用于创建如下表达式：

```
table[7] = 52;
```

在此语句中，operator[]函数被调用，7作为其参数传递。假设7在范围内，函数返回存储在(aptr + 7)处的整数的引用。本质上，上述语句等效于：

```
*(aptr + 7) = 52;
```

因为operator[]函数返回数组中存储的实际整数，所以不需要重载数学或关系运算符。即使是流运算符<<和>>，也会与IntArray类一起照常工作。

程序14-12演示了该类的工作方式。

### 程序 14-12

```cpp
// This program demonstrates an overloaded [] operator.
#include <iostream>
#include "IntArray.h"
using namespace std;

int main()
{
   const int SIZE = 10; // Array size

   // Define an IntArray with 10 elements.
   IntArray table(SIZE);

   // Store values in the array.
   for (int x = 0; x < SIZE; x++)
      table[x] = x * 2;

   // Display the values in the array.
   for (int x = 0; x < SIZE; x++)
      cout << table[x] << " ";
   cout << endl;

   // Use the standard + operator on array elements.
   for (int x = 0; x < SIZE; x++)
      table[x] = table[x] + 5;
}

// Display the values in the array.
for (int x = 0; x < SIZE; x++)
    cout << table[x] << " ";
cout << endl;
// Use the standard ++ operator on array elements.
for (int x = 0; x < SIZE; x++)
    table[x]++;
// Display the values in the array.
for (int x = 0; x < SIZE; x++)
    cout << table[x] << " ";
cout << endl;
return 0;
}
```

### 程序输出

0 2 4 6 8 10 12 14 16 18
5 7 9 11 13 15 17 19 21 23
6 8 10 12 14 16 18 20 22 24

程序14-13演示了IntArray类的边界检查功能。

### 程序 14-13

```cpp
// This program demonstrates the IntArray class's bounds-checking ability.
#include <iostream>
#include "IntArray.h"
using namespace std;

int main()
{
   const int SIZE = 10; // Array size

   // Define an IntArray with 10 elements.
   IntArray table(SIZE);

   // Store values in the array.
   for (int x = 0; x < SIZE; x++)
      table[x] = x;

   // Display the values in the array.
   for (int x = 0; x < SIZE; x++)
      cout << table[x] << " ";
   cout << endl;

   // Attempt to use an invalid subscript.
   cout << "Now attempting to use an invalid subscript.\n";
   table[SIZE + 1] = 0;
   return 0;
}
```

### 程序 14-13（续）

```
Program Output
0 1 2 3 4 5 6 7 8 9
Now attempting to use an invalid subscript.
ERROR: Subscript out of range.
```

### 检查点

- 14.21 描述重载关系运算符的函数应返回的值。
- 14.22 重载<<和>>运算符有什么优势？
- 14.23 重载的<<运算符函数应返回什么类型的对象？
- 14.24 重载的>>运算符函数应返回什么类型的对象？
- 14.25 如果重载的<<或>>运算符访问类的私有成员，则在该类的声明中必须做什么？
- 14.26 假设类NumList已重载[]运算符。在以下表达式中，list1是NumList类的一个实例：
  list1[25]
  将上述表达式重写为显式调用重载[]运算符的函数。

## 14.6 对象转换

> 概念：可以编写特殊的运算符函数，将类对象转换为任何其他类型。

如您已经看到，运算符函数使类能够更像内置数据类型一样工作。运算符函数可以赋予类的另一种功能是自动类型转换。

使用内置数据类型时，数据类型转换会在“幕后”发生。例如，假设程序使用以下变量：

```cpp
int i;
double d;
```

以下语句会自动将i中的值转换为浮点数并将其存储在d中：

```cpp
d = i;
```

同样，以下语句将d中的值转换为整数（截断小数部分）并将其存储在i中：

```cpp
i = d;
```

同样的功能也可以赋予类对象。例如，假设distance是一个FeetInches对象，d是一个double，如果FeetInches编写正确，则以下语句将方便地将distance的值转换为浮点数并将其存储在d中：

```cpp
d = distance;
```

要能够使用这样的语句，必须编写一个运算符函数来执行转换。第14章\\FeetInches 版本5的学生源代码文件夹中包含带有此类运算符函数的FeetInches类的一个版本。以下是将FeetInches对象转换为double的运算符函数的代码：

```cpp
FeetInches::operator double()
{
    double temp = feet;

    temp += (inches / 12.0);
    return temp;
}
```

该函数包含一个算法，用于计算英尺和英寸测量值的十进制等效值。例如，值4英尺6英寸将被转换为4.5。该值存储在局部变量temp中。然后返回temp变量。

> 注意：函数头中未指定返回类型。因为该函数是FeetInches到double的转换函数，它将始终返回double。另外，因为该函数不接受参数，所以没有参数。

修订后的FeetInches类还有一个运算符函数，用于将FeetInches对象转换为int。此处所示的函数只是返回feet成员，从而截断英寸值：

```cpp
FeetInches::operator int()
{
    return feet;
}
```

程序14-14演示了这两个转换函数。（此文件也存储在第14章\\FeetInches 版本5的学生源代码文件夹中。）

### 程序 14-14

```cpp
// This program demonstrates the FeetInches class's
// conversion functions.
// #include <iostream>
#include "FeetInches.h"
using namespace std;

int main()
{
    double d; // To hold double input
    int i; // To hold int input
```

