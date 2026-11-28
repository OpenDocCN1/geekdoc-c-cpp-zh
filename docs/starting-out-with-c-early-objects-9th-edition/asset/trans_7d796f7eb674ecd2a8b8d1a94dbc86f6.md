

### Length2.cpp 的内容

```cpp
#include "Length2.h"
//***************************************************************
// Operator double converts Length to a double *
//***************************************************************
Length::operator double() const
{
   return len_inches / 12 + (len_inches % 12) / 12.0;
}
//***************************************************************
// Overloaded stream insertion operator << *
//***************************************************************
ostream &operator<<(ostream& out, Length a)
{
   out << a.getFeet() << " feet, " << a.getInches() << " inches";
   return out;
}
```

### 程序 11-19

```cpp
// This program demonstrates the type conversion operators for
// the Length class.
#include "Length2.h"
#include <iostream>
#include <string>
using namespace std;

int main()
{
   Length distance(0);
   double feet;
   int inches;
   distance.setLength(4, 6);
   cout << "The Length object is " << distance << "." << endl;
   // Convert and print
   feet = distance;
   inches = distance;
   cout << "The Length object measures " << feet << " feet." << endl;
   cout << "The Length object measures " << inches << " inches."
   << endl;
   return 0;
}
```

### 程序输出

The Length object is 4 feet, 6 inches.
The Length object measures 4.5 feet.
The Length object measures 54 inches.

## 11.10 转换构造函数

**概念：** 除了提供创建对象的手段之外，转换构造函数还为编译器提供了一种方法，用于将给定类型的值转换为类的对象。

接受一个非其类类型的单个参数的构造函数可以被视为将其参数转换为其类的对象。这样的构造函数称为转换构造函数。

除了创建其类对象的功能之外，转换构造函数还为编译器提供了一种执行隐式类型转换的方法。每当在期望类类型的值的地方提供了构造函数参数类型的值时，编译器都会执行此类类型转换。

作为一个简单的示例，请考虑以下类

```cpp
class IntClass
{
private:
   int value;
public:
   // Convert constructor from int
   IntClass(int intValue)
   {
      value = intValue;
   }
   int getValue() const { return value; }
};
```

由于构造函数 IntClass(int) 接受一个非 IntClass 类型的单个参数，因此它是一个转换构造函数。

当上下文要求类对象但提供了构造函数参数类型的值时，编译器会自动调用转换构造函数。这种情况发生在四种不同的上下文中：

- 1. 用转换构造函数的参数类型的值初始化类的对象：例如
  - IntClass intObject = 23;
- 2. 将转换构造函数的参数类型的值赋给类的对象：例如
  - intObject = 24;
- 3. 期望类类型值参数的函数，实际传递的是构造函数参数类型的值。例如，我们可以定义一个函数
  - void printValue(IntClass x)
  - {
  -     cout << x.getValue();
  - }

然后在调用时传递一个 int：

```cpp
printValue(25);
```

编译器将使用转换构造函数将整数 25 转换为 IntClass 类的对象，然后将该对象传递给函数。如果形参是指向 IntClass 对象的指针或引用，编译器不会调用转换构造函数：_仅当形参按值传递时，才会调用转换构造函数。_

- 4. 声明返回类类型值的函数，实际返回的是转换构造函数参数类型的值。例如，编译器将接受以下函数：

```cpp
IntClass f(int intValue)
{
   return intValue;
}
```

请注意，该函数返回整数类型的值，尽管 IntClass 被声明为其返回类型。同样，编译器会隐式调用转换构造函数，将整数 intValue 转换为 IntClass 对象。正是这个对象从函数中返回。

以下程序说明了转换构造函数的操作。

### Convert.h 的内容

```cpp
1 #include <iostream>
2 using namespace std;
3
4 class IntClass
5 {
6    private:
7       int value;
8    public:
9       // Convert constructor from int
10      IntClass(int intValue)
11      {
12         value = intValue;
13      }
14      int getValue() const { return value; }
15 };
```

### Convert.cpp 的内容

```cpp
1 #include "Convert.h"
2 //********************************************************************************
3 // This function returns an int even though *
4 // an IntClass object is declared as the *
5 // return type. *
6 //********************************************************************************
7 IntClass f(int intValue)
8 {
9    return intValue;
10 }
11
//***************************************************************
// Prints the int value inside an IntClass *
// object. *
//***************************************************************
void printValue(IntClass x)
{
   cout << x.getValue();
}
```

### 程序 11-20

```cpp
// This program demonstrates the action of
// convert constructors.

#include "Convert.h"

// Function prototypes.
void printValue(IntClass);
IntClass f(int);

int main()
{
   // Initialize with an int
   IntClass intObject = 23;
   cout << "The value is " << intObject.getValue() << endl;

   // Assign an int
   intObject = 24;
   cout << "The value is " << intObject.getValue() << endl;

   // Pass an int to a function expecting IntClass
   cout << "The value is ";
   printValue(25);
   cout << endl;

   // Demonstrate conversion on a return
   intObject = f(26);
   cout << "The value is ";
   printValue(intObject);

   return 0;
}
```

### 程序输出

The value is 23
The value is 24
The value is 25
The value is 26

当有必要从某种类型向类类型进行自动转换时，您应该考虑使用转换构造函数。转换构造函数的一个实际示例可以在 C++ string 类中找到。该类提供了从 C 字符串的转换构造函数：

```cpp
class string
{
    // Only the convert constructor is shown
    public:
    string(char *);
};
```

存在此转换构造函数允许程序员将 C 字符串传递给期望 string 对象参数的函数，将 C 字符串赋给 string 对象，并将 C 字符串用作 string 对象的初始值：

```cpp
string str = "Hello";
str = "Hello There!";
```

从某种意义上说，转换构造函数的工作方式与前一节介绍的类型转换运算符相反：类型转换运算符将对象转换为另一种类型的值，而转换构造函数将给定类型的值转换为类的对象。

### 检查点

- 11.37 执行对象转换的运算符函数有什么好处？
- 11.38 为什么执行数据类型转换的运算符函数不需要指定返回类型？
- 11.39 假设有一个名为 BlackBox 的类。编写一个将 BlackBox 转换为 int 的成员函数原型。
- 11.40 假设有两个类，Big 和 Small。编写一个将 Small 类型的对象转换为 Big 类型的对象的转换构造函数原型。

## 聚合与组合

**概念：** 当一个类的对象拥有另一个类的对象时，就会发生类聚合。类组合是一种聚合形式，其中拥有者类控制被拥有类对象的生命周期。

在第 7 章中，您了解到一个类可以包含本身就是其他类对象的成员。当类 C 包含一个是类 D 对象的成员时，C 的每个对象内部都会有一个类 D 的对象。这在 C 和 D 之间创建了一种 has-a 关系。在这种关系中，C 的每个实例都拥有或拥有一个类 D 的实例。在 C++ 中，这种所有权通常是因为 C 有一个类型为 D 的成员，但也可能是因为 C 有一个指向 D 对象的指针。术语聚合通常被广泛用于描述一个类的对象拥有另一个类的对象的情况。

### 成员初始化列表

请考虑以下 Person 和 Date 类。

