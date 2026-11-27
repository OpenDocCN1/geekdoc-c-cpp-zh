

保存学生所修读的数学、计算机科学和通识教育学时数。提供修改函数以将值存储在这些变量中。此外，该类重写了 CsStudent.cpp 文件中的纯虚函数 getRemainingHours。

## CsStudent.cpp 的内容

```cpp
#include <iostream>
#include "CsStudent.h"
using namespace std;

//***************************************************************
// The CsStudent::getRemainingHours function returns *
// the number of hours remaining to be taken. *
//***************************************************************

int CsStudent::getRemainingHours() const
{
   int reqHours,    // Total required hours
       remainingHours; // Remaining hours

   // Calculate the required hours.
   reqHours = MATH_HOURS + CS_HOURS + GEN_ED_HOURS;

   // Calculate the remaining hours.
   remainingHours = reqHours - (mathHours + csHours +
                                genEdHours);

   // Return the remaining hours.
   return remainingHours;
}
```

程序 15-16 对该类进行了简单的演示。

## 程序 15-16

```cpp
// This program demonstrates the CsStudent class, which is
// derived from the abstract base class, Student.

#include <iostream>
#include "CsStudent.h"
using namespace std;

int main()
{
   // Create a CsStudent object for a student.
   CsStudent student("Jennifer Haynes", "167W98337", 2010);

   // Store values for Math, Computer Science, and General
   // Ed hours.
   student.setMathHours(12); // Student has taken 12 Math hours
   student.setCsHours(20);   // Student has taken 20 CS hours
   student.setGenEdHours(40); // Student has taken 40 Gen Ed hours

   // Display the number of remaining hours.
   cout << "The student " << student.getName()
        << " needs to take " << student.getRemainingHours()
        << " more hours to graduate.\n";

   return 0;
}
```

## 程序输出

学生 Jennifer Haynes 还需要修读 48 个学时才能毕业。

请记住关于抽象基类和纯虚函数的以下要点：

- 当一个类包含纯虚函数时，它是一个抽象基类。
- 纯虚函数使用 = 0 符号声明。
- 抽象基类不能被实例化。
- 纯虚函数在基类中没有函数体或定义。
- 纯虚函数 *必须* 在某个派生类中被重写，才能使其不再是抽象的。

## 检查点

- 15.9 解释函数重载与函数重定义的区别。
- 15.10 解释静态绑定与动态绑定的区别。
- 15.11 虚函数是静态绑定还是动态绑定？
- 15.12 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;

class First
{
protected:
   int a;
public:
   First(int x = 1)
      { a = x; }

   int getVal()
      { return a; }
};

class Second : public First
{
private:
   int b;
public:
   Second(int y = 5)
      { b = y; }

   int getVal()
      { return b; }
};

int main()
{
    First object1;
    Second object2;

    cout << object1.getVal() << endl;
    cout << object2.getVal() << endl;
    return 0;
}
```

### 15.13 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;
class First
{
    protected:
    int a;
    public:
    First(int x = 1)
    { a = x; }
    void twist()
    { a *= 2; }
    int getVal() { return a; }
};
class Second : public First
{
    private:
    int b;
    public:
    Second(int y = 5)
    { b = y; }
    void twist()
    { b *= 10; }
};
int main()
{
    First object1;
    Second object2;
    cout << object1.getVal() << endl;
    cout << object2.getVal() << endl;
    return 0;
}
```

### 15.14 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;
class First
{
    protected:
    int a;
public:
    First(int x = 1)
        { a = x; }
    virtual void twist()
        { a *= 2; }
    int getVal()
        { twist(); return a; }
};

class Second : public First
{
    private:
        int b;
    public:
        Second(int y = 5)
            { b = y; }
        virtual void twist()
            { b *= 10; }
};

int main()
{
    First object1;
    Second object2;

    cout << object1.getVal() << endl;
    cout << object2.getVal() << endl;
    return 0;
}
```

### 15.15 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;

class Base
{
protected:
    int baseVar;
public:
    Base(int val = 2)
        { baseVar = val; }
    int getBaseVar()
        { return baseVar; }
};

class Derived : public Base
{
    private:
        int derivedVar;
    public:
        Derived(int val = 100)
            { derivedVar = val; }
        int getDerivedVar()
            { return derivedVar; }
};

int main()
{
    Base *optr;
    Derived object;

    optr = &object;
    cout << optr->getVar() << endl;
    return 0;
}
```

## 15.8 多重继承

**概念：** 当派生类有两个或多个基类时，就是多重继承。

此前我们讨论过，一个类可以从第二个类派生，而第二个类本身又从第三个类派生。这一系列类构成了继承链。在这种情况下，你可能会倾向于认为链中最底层的类有多个基类。然而，基类应被视为另一个类直接派生自的那个类。即使链中可能有多个类，每个类（最顶层类除外）也只有一个基类。

组合类的另一种方式是通过多重继承。*多重继承*是指一个类有两个或多个基类。图 15-6 对此进行了说明。

## 图 15-6

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_950_0.png)

在图 15-6 中，类 C 直接从类 A 和类 B 派生，并继承两者的成员。然而，类 A 和类 B 都不从对方继承成员。它们的成员仅传递给类 C。让我们来看一个多重继承的示例。请考虑此处声明的两个类：

## Date.h 的内容

```cpp
// Specification file for the Date class
#ifndef DATE_H
#define DATE_H

class Date
{

protected:
   int day;
   int month;
   int year;
public:
   // Default constructor
   Date(int d, int m, int y)
   { day = 1; month = 1; year = 1900; }
   // Constructor
   Date(int d, int m, int y)
   { day = d; month = m; year = y; }
   // Accessors
   int getDay() const
   { return day; }
   int getMonth() const
   { return month; }
   int getYear() const
   { return year; }
};
#endif
```

## Time.h 的内容

```cpp
// Specification file for the Time class
#ifndef TIME_H
#define TIME_H

class Time
{
   protected:
      int hour;
      int min;
      int sec;
   public:
      // Default constructor
      Time()
      { hour = 0; min = 0; sec = 0; }
      // Constructor
      Time(int h, int m, int s)
      { hour = h; min = m; sec = s; }
      // Accessor functions
      int getHour() const
      { return hour; }
      int getMin() const
      {
          return min;
      }
      int getSec() const
      {
          return sec;
      };
#endif
```

这些类旨在存储表示日期和时间的整数。它们都可以作为第三个类（我们将其称为 DateTime）的基类：

## DateTime.h 的内容

```cpp
// Specification file for the DateTime class
#ifndef DATETIME_H
#define DATETIME_H
#include "Date.h"
#include "Time.h"

// Constant for size
const int DT_SIZE = 20;

class DateTime : public Date, public Time
{
   protected:
      char dateTimeString[DT_SIZE];
   public:
      // Default constructor
      DateTime();

      // Constructor
      DateTime(int, int, int, int, int);

      // Accessor function
      const char *getDateTime() const
      { return dateTimeString; }
};
#endif
```

在第 10 行，DateTime 声明的第一行如下

```cpp
class DateTime : public Date, public Time
```

请注意，此处列出了两个基类，用逗号分隔。每个基类都有自己的访问说明。带有多个基类的类声明第一行的一般格式是

```cpp
class DerivedClassName : AccessSpecification BaseClassName,
   AccessSpecification BaseClassName [, ...]
```

方括号中的符号表示，带有访问说明的基类列表可以重复。（可以有多个基类。）

