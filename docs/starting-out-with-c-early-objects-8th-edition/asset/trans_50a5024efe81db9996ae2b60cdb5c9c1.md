

然后在调用它时传入一个 int：

```
printValue(25);
```

编译器将使用转换构造函数将整数 25 转换为 IntClass 类的对象，然后将该对象传递给函数。如果形参是指向 IntClass 对象的指针或引用，编译器不会调用转换构造函数：转换构造函数仅在形参按值传递时才会被调用。

- 4. 声明返回类类型的函数实际上返回的是转换构造函数参数类型的值。例如，编译器将接受以下函数：

```
IntClass f(int intValue)
{
    return intValue;
}
```

请注意，该函数返回的是整数类型的值，尽管 IntClass 被声明为其返回类型。同样，编译器会隐式调用转换构造函数将整数 intValue 转换为 IntClass 对象。正是这个对象从函数中返回。

以下程序说明了转换构造函数的作用。

```
Contents of Convert.h
1 #include <iostream>
2 using namespace std;
3
4 class IntClass
5 {
6 private:
7   int value;
8 public:
9   // Convert constructor from int
10  IntClass(int intValue)
11  {
12    value = intValue;
13  }
14  int getValue() const { return value; }
15 };
```

```
Contents of Convert.cpp
1 #include "Convert.h"
2 //********************************************************************
3 // This function returns an int even though *
4 // an IntClass object is declared as the  *
5 // return type.                           *
6 //********************************************************************
7 IntClass f(int intValue)
8 {
9   return intValue;
10 }
```

```
//****************************************************************
// Prints the int value inside an IntClass *
// object. *
//****************************************************************/
void printValue(IntClass x)
{
   cout << x.getValue();
}
```

## 程序 11-16

```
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

## 程序输出

```
The value is 23
The value is 24
The value is 25
The value is 26
```

当某些类型向类类型的自动转换有意义时，你应该考虑使用转换构造函数。转换构造函数的一个实际示例可以在 C++ string 类中找到。该类提供了一个从 C 字符串的转换构造函数：

```
class string
{
    // Only the convert constructor is shown
    public:
    string(char *);
};
```

有了这个转换构造函数，程序员就可以将 C 字符串传递给期望 string 对象参数的函数，将 C 字符串赋值给 string 对象，并将 C 字符串用作 string 对象的初始值：

```
string str = "Hello";
str = "Hello There!";
```

在某种意义上，转换构造函数的工作方式与前一节介绍的类型转换运算符相反：类型转换运算符将对象转换为另一种类型的值，而转换构造函数将给定类型的值转换为类的对象。

## 检查点

- 11.31 执行对象转换的运算符函数有什么好处？
- 11.32 为什么执行数据类型转换的运算符函数不需要指定返回类型？
- 11.33 假设有一个名为 BlackBox 的类。编写一个将 BlackBox 转换为 int 的成员函数原型。
- 11.34 假设有两个类，Big 和 Small。编写一个将 Small 类型的对象转换为 Big 类型的对象的转换构造函数原型。

## 11.9 聚合与组合

概念：当一个类的对象拥有另一个类的对象时，就会发生类聚合。类组合是聚合的一种形式，其中拥有者类控制被拥有类对象的生命周期。

在第 7 章中，你学到一个类可以包含本身就是其他类对象的成员。当类 C 包含一个是类 D 对象的成员时，C 的每个对象内部都会有一个类 D 的对象。这在 C 和 D 之间创建了一种 has-a（拥有一个）关系。在这种关系中，C 的每个实例都拥有（或拥有）类 D 的一个实例。在 C++ 中，这种所有权通常是因为 C 有一个类型为 D 的成员而产生的，但也可能是因为 C 有一个指向 D 对象的指针而产生的。聚合一词通常被广泛用于描述一个类的对象拥有另一个类的对象的情况。

### 成员初始化列表

考虑以下 Person 和 Date 类。

```
class Date
{
    string month;
    int day, year;
public:
    Date(string m, int d, int y)
    {
        month = m;
        day = d;
        year = y;
    }
};
```

```
class Person
{
    string name;
    Date dateOfBirth;
public:
    Person(string name, string month, int day, int year)
    {
        // Pass month, day and year to the
        // dateOfBirth constructor
        this->name = name;
    }
};
```

Person 构造函数接收 month、day 和 year 参数，它需要将这些参数传递给其 dateOfBirth 成员的 Date 构造函数。C++ 提供了一种特殊的记法，称为成员初始化列表，它允许类的构造函数将参数传递给成员对象的构造函数。成员初始化列表是由逗号分隔的成员对象构造函数调用列表。它以冒号为前缀，并放置在包含类的构造函数头部之后、函数体之前：

```
class Person
{
    string name;
    Date dateOfBirth;
public:
    Person(string name, string month, int day, int year):
    dateOfBirth(month, day, year) // Member initialization list
    {
        this->name = name;
    }
};
```

请注意构造函数头部末尾的冒号，并注意在调用包含的 Date 对象的构造函数时，使用的是对象的名称（dateOfBirth）而不是对象的类（Date）。这允许在同一初始化列表中调用同一类中不同对象的构造函数。

虽然成员初始化列表通常用于调用成员对象的构造函数，但它也可以用于初始化任何类型的成员变量。因此，Person 和 Date 类可以写成如下形式：

```
class Date
{
    string month;
    int day, year;
public:
    Date(string m, int d, int y):
    month(m), day(d), year(y) // Member Initialization list
    {
    }
};
```

```
class Person
{
    string name;
    Date dateOfBirth;
public:
    Person(string name, string month, int day, int year):
    name(name),
    dateOfBirth(month, day, year)
    {
    }
};
```

请注意，`Date` 和 `Person` 构造函数的函数体现在是空的。这是因为通常在那里执行的向成员变量赋值的操作现在由初始化列表完成。许多程序员更喜欢使用成员初始化列表而不是在构造函数体内进行赋值，因为这在某些情况下允许编译器生成更高效的代码。使用成员初始化列表时，良好的编程实践是将初始化列表中的成员按它们在类中声明的相同顺序列出。

最后，请注意 `Person` 构造函数初始化列表中出现的 `name(name)`。编译器能够确定第一个 `name` 指的是成员变量，而第二个 `name` 指的是参数。

### 通过指针的聚合

现在假设，除了出生日期之外，每个人还有一个居住国家。一个国家有一个名称，以及可能的许多其他属性：

```
class Country
{
    string name;
    // Additional fields
};
```

因为许多人会“拥有”同一个国家，所以 `Person` 和 `Country` 之间的 has-a 关系不应该通过将 `Country` 类的实例嵌入到每个 `Person` 对象中来实现。因为许多人共享同一个居住国家，通过包含来实现 has-a 关系会导致不必要的数据重复和内存浪费。此外，每当国家的任何数据发生变化时，都需要更新许多 `Person` 对象。使用指针来实现 has-a 关系可以避免这些问题。以下是修改后的 `Person` 类版本，其中包含一个指向居住国家的指针：

```
class Person
{
    string name;
    Date dateOfBirth;
    Country *pCountry; // Pointer to country of residence
```

