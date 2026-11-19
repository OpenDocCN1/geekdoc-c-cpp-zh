
动态内存分配是一个强大的功能，但你必须小心使用它以避免内存泄漏和其他错误。作为良好的编程实践，每次对 `new` 的调用都应该由对 `delete` 的调用匹配。

- 11.20 如何删除 `double` 值的内存空间？如何访问这个 `double` 值？如何释放这块内存？

- 11.21 程序退出时动态内存会被销毁吗？

- 11.22 解释内存泄漏。

- 11.23 假设你创建了一个动态数组，后来需要释放它。找出以下代码中的两个错误：

```
double x[] = new double[30];
...
delete x;
```

- 11.24 以下代码有什么问题：

```
double d = 5.4;
double* p1 = d;
```

- 11.25 以下代码有什么问题：

```
double d = 5.4;
double* p1 = &d;
delete p1;
```

- 11.26 以下代码有什么问题：

```
double* p1;
p1* = 5.4;
```

- 11.27 以下代码有什么问题：

```
double* p1 = new double;
double* p2 = p1;
*p2 = 5.4;
delete p1;
cout << *p2 << endl;
```

## 11.10 创建和访问动态对象

要动态创建对象，请使用语法 `new ClassName(arguments)` 调用对象的构造函数。

你也可以使用下面所示的语法在堆上动态创建对象。

```
ClassName* pObject = new ClassName(); or
ClassName* pObject = new ClassName;
```

使用无参构造函数创建一个对象，并将对象地址赋给指针。

```
ClassName* pObject = new ClassName(arguments);
```

使用带参数的构造函数创建一个对象，并将对象地址赋给指针。

例如，

```cpp
// Create an object using the no-arg constructor
string* p = new string(); // or string* p = new string;
// Create an object using the constructor with arguments
string* p = new string("abcdefg");
```

要通过指针访问对象成员，必须解引用指针并使用点（.）运算符访问其成员。例如，

```cpp
string* p = new string("abcdefg");
cout << "The first three characters in the string are "
     << (*p).substr(0, 3) << endl;
cout << "The length of the string is " << (*p).length() << endl;
```

C++ 还提供了一种用于从指针访问对象成员的简写成员选择运算符：箭头运算符（->），即紧跟在短横线（-）之后的大于号（>）符号。例如，

```cpp
cout << "The first three characters in the string are "
     << p->substr(0, 3) << endl;
cout << "The length of the string is " << p->length() << endl;
```

程序终止时对象会被销毁。要显式销毁对象，请调用 `delete p`；

### 11.28 以下程序是否正确？如果不正确，请更正它们。

```cpp
int main()
{
   string s1;
   string* p = s1;
   return 0;
}
```

```cpp
int main()
{
   string* p = new string;
   string* p1 = new string();
   return 0;
}
```

```cpp
int main()
{
   string* p = new string("ab");
   return 0;
}
```

### 11.29 如何动态创建对象？如何删除对象？为什么 (a) 中的代码是错误的，而 (b) 中的代码是正确的？

```cpp
int main()
{
   string s1;
   string* p = &s1;
   delete p;
   return 0;
}
```

```cpp
int main()
{
   string* p = new string();
   delete p;
   return 0;
}
```

### 11.30 在以下代码中，第 7 行和第 8 行都创建了一个匿名对象并打印圆的面积。为什么第 8 行不好？

```
1 #include <iostream>
2 #include "Circle.h"
3 using namespace std;
4
5 int main()
6 {
7    cout << Circle(5).getArea() << endl;
8    cout << (new Circle(5))->getArea() << endl;
9
10   return 0;
11 }
```

## 11.11 this 指针

*this 指针指向调用对象本身。*

有时你需要在函数中引用类的隐藏数据字段。例如，数据字段名通常用作该数据字段 set 函数中的参数名。在这种情况下，你需要在函数中引用隐藏的数据字段名，以便为其设置新值。可以通过使用 **this** 关键字来访问隐藏的数据字段，它是一个特殊的内置指针，用于引用调用对象。你可以使用 `this` 指针重写 Listing 9.9 中 CircleWithPrivateDataFields.h 定义的 `Circle` 类，如 Listing 11.10 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_459_0.png)

### Listing 11.10 CircleWithThisPointer.cpp

```
1 #include "CircleWithPrivateDataFields.h" // Defined in Listing 9.9
2 // Construct a default circle object
3 Circle::Circle()
4 {
5    radius = 1;
6 }
7
8 // Construct a circle object
9 Circle::Circle(double radius)
10 {
11    this->radius = radius; // or (*this).radius = radius;
12 }
13
14 // Return the area of this circle
15 double Circle::getArea()
16 {
17    return radius * radius * 3.14159;
18 }
19
20 // Return the radius of this circle
21 double Circle::getRadius()
22 {
23    return radius;
24 }
25
26 // Set a new radius
27 void Circle::setRadius(double radius)
28 {
29    this->radius = (radius >= 0) ? radius : 0;
30 }
31 }
```

构造函数（第 10 行）中的参数名 `radius` 是一个局部变量。要引用对象中的数据字段 `radius`，必须使用 `this->radius`（第 12 行）。`setRadius` 函数（第 28 行）中的参数名 `radius` 是一个局部变量。要引用对象中的数据字段 `radius`，必须使用 `this->radius`（第 30 行）。

### 11.31 以下代码有什么问题？如何修复？

```
// Construct a circle object
Circle::Circle(double radius)
{
radius = radius;
}
```

## 11.12 析构函数

每个类都有一个析构函数，在删除对象时会自动调用它。

析构函数与构造函数相反。创建对象时会调用构造函数，销毁对象时会自动调用析构函数。如果未显式定义析构函数，每个类都有一个默认析构函数。有时，实现析构函数以执行自定义操作是可取的。析构函数与构造函数同名，但必须在前面加上波浪号字符（~）。Listing 11.11 显示了一个定义了析构函数的 `Circle` 类。

### LISTING 11.11 CircleWithDestructor.h

```
#ifndef CIRCLE_H
#define CIRCLE_H
class Circle
{
public:
Circle();
Circle(double);
~Circle(); // Destructor
double getArea() const;
double getRadius() const;
void setRadius(double);
static int getNumberOfObjects();
private:
double radius;
static int numberOfObjects;
};
#endif
```

第 9 行定义了 `Circle` 类的析构函数。析构函数没有返回类型和参数。Listing 11.12 给出了 CircleWithDestructor.h 中定义的 `Circle` 类的实现。

### LISTING 11.12 CircleWithDestructor.cpp

```
#include "CircleWithDestructor.h"
int Circle::numberOfObjects = 0;
// Construct a default circle object
Circle::Circle()
{
radius = 1;
numberOfObjects++;
}

// Construct a circle object
Circle::Circle(double radius)
{
this->radius = radius;
numberOfObjects++;
}

// Return the area of this circle
double Circle::getArea() const
{
return radius * radius * 3.14159;
}

// Return the radius of this circle
double Circle::getRadius() const
{
return radius;
}

// Set a new radius
void Circle::setRadius(double radius)
{
this->radius = (radius >= 0) ? radius : 0;
}

// Return the number of circle objects
int Circle::getNumberOfObjects()
{
return numberOfObjects;
}

// Destruct a circle object
Circle::~Circle()
{
numberOfObjects--;
}
```

该实现与 Listing 10.7 中的 CircleWithStaticDataFields.cpp 相同，只是析构函数在第 44–47 行中实现了递减 numberOfObjects。

Listing 11.13 中的程序演示了析构函数的效果。

### LISTING 11.13 TestCircleWithDestructor.cpp

```
1 #include <iostream>
2 #include "CircleWithDestructor.h"
3 using namespace std;
4
5 int main()
6 {
7 Circle *pCircle1 = new Circle();
8 Circle *pCircle2 = new Circle();
9 Circle *pCircle3 = new Circle();
10
11 cout << "Number of circle objects created: "
```
