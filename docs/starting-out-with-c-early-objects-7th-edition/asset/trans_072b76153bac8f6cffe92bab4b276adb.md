
double、long、string 或任何其他您可以定义的类型。规则是，您通过将尖括号（<>）括起来的类型列表追加到类模板名称来形成此类实际类的名称。

- SimpleVectorDouble<>：是存储 double 数组的类的名称。
- SimpleVectorChar<>：是存储 string 数组的类的名称。
- SimpleVectorChar<>：是存储 char 数组的类的名称。

让我们看看定义对象的一些示例：

```
SimpleVectorDouble dblVect;
SimpleVectorChar<char> charVect;
SimpleVectorDouble dblVect2(10);
```

前两条语句分别使用默认构造函数为 dblVect 和 charVect 创建数组，即大小为 0 的 double 和 char 数组。最后一条语句使用默认构造函数创建一个包含 10 个 double 类型元素的数组。

在类内部定义模板类的成员函数很简单：SimpleVector 类中默认构造函数的定义就是一个示例。要在类外部定义成员函数，必须在成员函数定义前加上指定模板参数的模板头。除了定义之外，每当需要类名时，都要使用类模板名称后跟尖括号括起来的类型参数列表。

让我们使用 operator [] 函数来说明在类外部定义成员函数。

```
template <class T>
T SimpleVector<T>::operator[](int sub)
{
    if (sub < 0 || sub >= maxsize)
        error("subscript out of range");
    return aptr[sub];
}
```

在此定义中，类名需要在作用域解析运算符之前，因此该处使用 `SimpleVector<T>`。另一个示例是复制构造函数的定义：

```
template <class T>
SimpleVector<T>::SimpleVector(const SimpleVector& rhs)
{
    assert(rhs >= 0);
    counter = rhs.counter;
    ptr = new T[counter];
    for (int i = 0; i < counter; i++)
        ptr[i] = rhs.ptr[i];
}
```

在此，我们需要在作用域解析运算符之前使用 `SimpleVector<T>`，但之后只使用不带 `<T>` 的 `SimpleVector`。这是因为名称 `T` 指的是复制构造函数，它不是类名，而是成员函数名。因此，此复制构造函数不是模板函数。

将类型参数列表附加到模板类名称的规则有一个例外。当类名用作模板类的作用域时，可以省略该列表及其括起来的尖括号。因此，当类名用作在类外部定义的成员函数的局部作用域内的成员函数的作用域时，可以省略该列表。例如，复制构造函数：

```
template <class T>
SimpleVector<T>::SimpleVector(const SimpleVector& rhs)
{
    assert(rhs >= 0);
    counter = rhs.counter;
    ptr = new T[counter];
    for (int i = 0; i < counter; i++)
        ptr[i] = rhs.ptr[i];
}
```

不需要将 `<T>` 附加到表示其参数类型的 `SimpleVector`。

`SimpleVector` 的转换构造函数假设类型参数 `T` 具有默认构造函数 `T()`，当 `T` 是内置类型时，`T()` 表示 `T = 0`；当 `T` 是原始类型时，`C++` 编译器将使用默认值 `0` 代替 `T()`。例如，如果 `T` 是 `int`，则该赋值等效于 `*ptr(count) = list()`；并且值 0 将存储在 aptr[count] 中。

SimpleVector 模板的代码列在 SimpleVector.h 文件中。

## SimpleVector.h 的内容

```
#ifndef SIMPLEVECTOR_H
#define SIMPLEVECTOR_H

#include <iostream>
using namespace std;

template <class T>
class SimpleVector
{
private:
    T *aptr;      // To point to the array
    int arraySize; // Number of elements in the array
    void memError(); // Handles memory allocation errors
    void subError(); // Handles subscripts out of range
public:
    SimpleVector(int); // Constructor
    SimpleVector(const SimpleVector &); // Copy constructor
    ~SimpleVector(); // Destructor
    int size() const { return arraySize; }
    T &operator[](int); // Overloaded [] operator
    void print() const; // Prints the array elements
};

//////////////////////////////////////////////////////////////
// Constructor for SimpleVector class. Sets the size of the   *
// array and allocates memory for it.                      *
//////////////////////////////////////////////////////////////
template <class T>
SimpleVector<T>::SimpleVector(int s)
{
    arraySize = s;
    aptr = new T[s];
    for (int count = 0; count < arraySize; count++)
        aptr[count] = 0;
}

// Copy Constructor for SimpleVector class.
template <class T>
SimpleVector<T>::SimpleVector(const SimpleVector &obj)
{
    arraySize = obj.arraySize;
    aptr = new T [arraySize];
    for (int count = 0; count < arraySize; count++)
        aptr[count] = obj.aptr[count];
}

// Destructor for SimpleVector class.
template <class T>
SimpleVector<T>::~SimpleVector()
{
    if (arraySize > 0)
        delete [] aptr;
}

// memError function. Displays an error message and *
// terminates the program when a subscript is out of *
// range.

template <class T>
void SimpleVector<T>::subError()
{
    cout << "ERROR: Subscript out of range.\n";
    exit(EXIT_FAILURE);
}

// Overloaded [] operator. The argument is a subscript. *
// This function returns a reference to the element *
// in the array indexed by the subscript.
template <class T>
T &SimpleVector<T>::operator[](int sub)
{
    if (sub < 0 || sub >= arraySize)
    {
        subError();
    }
    return aptr[sub];
}

// Prints all the entries in the array.
template <class T>
void SimpleVector<T>::print()
{
    for (int k = 0; k < arraySize; k++)
        cout << aptr[k] << " ";
    cout << endl;
}
```

int main()
{
    SimpleVector<int> intVector(10);
    for (int k = 0; k < 10; k++)
        intVector[k] = k * 2;
    intVector.print();
    return 0;
}

程序 16-11 演示了 SimpleVector 模板。

程序 16-11

```
1 // This program demonstrates the SimpleVector template.
2
3 #include <iostream>
4 #include "SimpleVector.h"
5 using namespace std;
6
7 int main()
8 {
9 const int SIZE = 10;
10
11 SimpleVector<int> intTable(SIZE);
12 SimpleVector<double> doubleTable(SIZE);
13
14 // Store values in the arrays.
15 for (int x = 0; x < SIZE; x++)
16 {
17 intTable[x] = (x * 2);
18 doubleTable[x] = (x * 2.14);
19 }
20
21 // Display the values in the arrays.
22 cout << "These values are in intTable:\n";
23 intTable.print();
24 cout << "These values are in doubleTable:\n";
25 doubleTable.print();
26
27 // Use the subscript operator on array elements.
28 for (int x = 0; x < SIZE; x++)
29 {
30 intTable[x] = intTable[x] * 5;
31
32
33 doubleTable[x] = doubleTable[x] * 1.5;
34 }
35
36 // Display the values in the array.
37 cout << "These values are in the intTable:\n";
38 intTable.print();
39 cout << "\nThese values are in the doubleTable:\n";
40 doubleTable.print();
41
42 // Use the += operator on array elements.
43 for (int x = 0; x < SIZE; x++)
44 {
45 doubleTable[x] +=
46 doubleTable[x] + 1;
47 }
48
49 // Display the values in the array.
50 cout << "These values are in the intTable:\n";
51 intTable.print();
52 cout << "\nThese values are in the doubleTable:\n";
53 doubleTable.print();
54 cout << endl;
55 return 0;
56 }
```

程序输出

These values are in intTable:
0 2 4 6 8 10 12 14 16 18
These values are in doubleTable:
0 2.2 4.4 6.6 8.8 11 13.2 14.98 17.12 19.26
These values are in intTable:
5 7 9 11 13 15 17 19 21 23
These values are in doubleTable:
1.3 3.64 5.78 7.92 10.06 12.2 14.34 16.48 18.62 20.76
These values are in intTable:
2 4 6 8 10 12 14 16 18 20 22 24
These values are in doubleTable:
2.5 4.64 6.78 8.92 11.06 13.2 15.34 17.48 19.62 21.76

> 注意 包含模板代码的文件已被包含在包含驱动程序代码的文件中，以避免单独编译使用模板的文件时链接的复杂性。

## 16.4 类模板和继承

继承可以应用于类模板。例如，在以下模板中。
