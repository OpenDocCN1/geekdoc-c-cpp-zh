

## 11.4 成员逐个赋值

概念：= 运算符可用于将一个对象赋值给另一个对象，或使用另一个对象的数据初始化一个对象。默认情况下，一个对象的每个成员都会被复制到另一个对象的对应成员中。

像其他变量（数组除外）一样，对象可以使用 = 运算符相互赋值。例如，请参考程序 11-5，它使用一个与第 7 章中讨论的类似的 Rectangle 类：

### 程序 11-5

```
// This program demonstrates object assignment.
#include <iostream>
using namespace std;

class Rectangle
{
   private:
      double width, length;

   public:
      Rectangle(double width, double length)
      {
         this->width = width;
         this->length = length;
      }

      double getWidth() const { return width; }
      double getLength() const { return length; }
      void output() const
      {
         cout << "Width is " << width << ", "
              << "Length is " << length << endl;
      }
   };

int main()
{
   // Set up two rectangle objects
   Rectangle box1(10, 20), box2(5, 10);

   // Display the rectangle objects
   cout << "Before the assignment:\n";
   cout << "Box 1 data:\t"; box1.output();
   cout << "Box 2 data:\t"; box2.output();

   // Assignment
   box2 = box1;

   // Display the rectangle objects
   cout << "\nAfter the assignment:\n";
   cout << "Box 1 data:\t"; box1.output();
   cout << "Box 2 data:\t"; box2.output();
   return 0;
}
```

### 程序输出

```
Before the assignment:
Box 1 data: Width is 10, Length is 20
Box 2 data: Width is 5, Length is 10

After the assignment:
Box 1 data: Width is 10, Length is 20
Box 2 data: Width is 10, Length is 20
```

如您所见，语句

box2 = box1

将 box1 的 width 和 length 变量直接复制到了 box2 的 width 和 length 变量中。

当使用另一个对象的值初始化一个对象时，也会发生成员逐个赋值。请记住赋值与初始化的区别：赋值发生在两个已存在的对象之间，而初始化发生在正在创建的对象上。请考虑以下程序片段：

```
Rectangle box1(10, 50);
Rectangle box2 = box1;
```

第二条语句定义了一个 Rectangle 对象 box2，并将其初始化为 box1 中存储的值。由于发生了成员逐个赋值，box2 对象将包含与 box1 对象相同的值。

## 11.5 拷贝构造函数

> 概念：拷贝构造函数是一种特殊的构造函数，每当使用同一类中另一个对象的数据创建并初始化新对象时，都会调用它。

很多时候，创建一个对象并让其数据与另一个已创建对象的数据相同是有意义的。例如，如果 Mary 和 Joan 住在同一栋房子里，并且 Mary 的地址对象已经创建，那么将 Joan 的地址对象初始化为 Mary 的副本是有意义的。特别是，假设我们有以下用于表示地址的类：

```
class Address
{
private:
string street;
public:
Address() { street = ""; }
Address(string st) { setStreet(st); }
void setStreet(string st) { street = st; }
string getStreet() const { return street; }
};
```

然后我们可以使用以下代码创建 Mary 的地址，并将 Joan 的地址初始化为 Mary 的副本：

```
Address mary("123 Main St");
Address joan = mary;
```

请记住，每当创建对象时，构造函数都必须执行。当使用同一类中的另一个对象创建并初始化对象时，编译器会自动调用一种特殊的构造函数（称为拷贝构造函数），以使用现有对象的数据执行初始化。程序员可以指定此拷贝构造函数，我们将很快展示。

### 默认拷贝构造函数

如果程序员未为类指定拷贝构造函数，则编译器会自动调用默认拷贝构造函数。此默认拷贝构造函数仅使用成员逐个赋值将现有对象的数据复制到新对象中。

大多数时候，默认拷贝构造函数提供了我们想要的行为。例如，在用 Mary 的地址初始化 Joan 的地址后，如果 Joan 后来搬出去有了自己的住处，我们可以更改 Joan 的地址而不影响 Mary 的地址。程序 11-6 说明了这一点。

### 程序 11-6

```
// This program demonstrates the operation of the
// default copy constructor.
#include <iostream>
#include <string>
using namespace std;

class Address
{
private:
   string street;
public:
   Address() { street = ""; }
   Address(string st) { setStreet(st); }
   void setStreet(string st) { street = st; }
   string getStreet() const { return street; }
};

int main()
{
   // Mary and Joan live at same address
   Address mary("123 Main St");
   Address joan = mary;
   cout << "Mary lives at " << mary.getStreet() << endl;
   cout << "Joan lives at " << joan.getStreet() << endl;
   // Now Joan moves out
   joan.setStreet("1600 Pennsylvania Ave");
   cout << "Now Mary lives at " << mary.getStreet() << endl;
   cout << "Now Joan lives at " << joan.getStreet() << endl;
   return 0;
}
```

### 程序输出

```
Mary lives at 123 Main St
Joan lives at 123 Main St
Now Mary lives at 123 Main St
Now Joan lives at 1600 Pennsylvania Ave
```

### 默认拷贝构造函数的缺陷

但是，有时默认拷贝构造函数的行为并不符合我们的预期。请考虑一个类

```
class NumberArray
{
private:
    double *aPtr;
    int arraySize;
public:
    NumberArray(int size, double value);
    // ~NumberArray(){ if (arraySize > 0) delete [] aPtr;}
    void print() const;
    void setValue(double value);
};
```

该类封装了一个 double 类型的数字数组（实际上，类中可能还有其他成员）。为了允许不同大小数组的灵活性，该类包含指向数组的指针，而不是直接包含数组本身。下面显示的类构造函数分配指定大小的数组，然后将数组的所有条目设置为给定值。该类具有打印数组和将数组条目设置为给定（可能不同）值的成员函数。该类的析构函数使用 delete [] 语句释放数组（参见第 10 章），但目前已被注释掉，以避免默认拷贝构造函数引起的问题。我们将很快指出这些问题的具体性质。

程序 11-7 创建该类的一个对象，使用第一个对象的数据创建并初始化第二个对象，然后更改第二个对象中的数组。如程序输出所示，更改第二个对象的数据会更改第一个对象的数据。在许多情况下，这是不希望的，并会导致错误。

### 程序 11-7

```
Contents of NumberArray.h
1 #include <iostream>
2 using namespace std;
3
4 class NumberArray
5 {
6 private:
7 double *aPtr;
8 int arraySize;
9 public:
10 NumberArray(int size, double value);
11 // NumberArray() { if (arraySize > 0) delete [] aPtr;}
12 // Commented out to avoid problems with the
13 // default copy constructor
14 void print() const;
15 void setValue(double value);
16 };
```

```
Contents of NumberArray.cpp
1 #include <iostream>
2 #include "NumberArray.h"
3 using namespace std;
4
5 //***************************************************************
6 // Constructor allocates an array of the *
7 // given size and sets all its entries to the *
8 // given value. *
9 //***************************************************************
10 NumberArray::NumberArray(int size, double value)
11 {
12 arraySize = size;
13 aPtr = new double[arraySize];
14 setValue(value);
15 }
16
17 //***************************************************************
18 // Sets all the entries of the array to the same value. *
19 //***************************************************************
20 void NumberArray::setValue(double value)
21 {
22 for(int index = 0; index < arraySize; index++)
23 aPtr[index] = value;
24 }
25
26 //***************************************************************
27 // Prints all the entries of the array. *
28 //***************************************************************
29 void NumberArray::print()
30 {
31 for(int index = 0; index < arraySize; index++)
32 cout << aPtr[index] << " ";
33 }
```

