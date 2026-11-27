

## 向基类构造函数传递参数

如前所述，编译器会在执行派生类构造函数之前自动调用基类构造函数。编译器的默认行为是调用不带参数的基类构造函数。然而，有些类可能没有默认构造函数。此外，程序员可能希望在创建派生类对象时指定调用哪个基类构造函数（在多个基类构造函数中）。

在这些情况下，程序员必须显式指定编译器应调用哪个基类构造函数。这可以通过在派生类构造函数的定义中为所选基类构造函数指定参数来完成。

向基类构造函数传递参数的语法很简单：派生类构造函数的头部后跟一个冒号、指示要调用的基类构造函数，以及要传递的参数。为了说明，我们将修改 Faculty 类的构造函数，使其调用基类中的一个构造函数。

之前形式的构造函数如下

```cpp
Employee(string name, int id)
{
    Name = name;
    department = id;
}
```

现在变为

```cpp
Employee(string name, int id) : Person(name)
{
    department = id;
}
```

请注意，传递给派生类构造函数的参数之一被传递给了基类构造函数。一般来说，传递给基类构造函数的参数可以是任何表达式，并可以涉及在调用派生类构造函数处作用域内的任何变量。例如，字符串字面量，甚至全局字符串变量，都可以作为 Person 构造函数的参数。例如，如果希望教职员工的构造函数默认为无处不在的“Dr. Staff”，那么以下构造函数正是我们想要的：

```cpp
Faculty::Faculty ( const Person& staff )
: department ( 0 )
{ }
```

一般来说，基类构造函数可以接受任意数量的参数。

## inheritance2.h 的内容

```cpp
#include <iostream>
using namespace std;
enum Discipline { ARCHEOLOGY, BIOLOGY, COMPUTER_SCIENCE };
enum Classification { FRESHMAN, SOPHOMORE, JUNIOR, SENIOR };
class Person
{
protected:
string name;
public:
Person() { name = ""; }
Person( string newName ) { name = newName; }
void setName( string newName ) { name = newName; }
string getName() { return name; }
};
class Student : public Person
{
private:
Discipline major;
string advisor;
public:
// Constructor.
25 Student(string name, Discipline d, Person *adv)
26 {
27     void setMajor(Discipline d) { major = d; }
28     Discipline getMajor() { return major; }
29     void setAdvisor(Person *p) { advisor = p; }
30     Person *getAdvisor() { return advisor; }
31 }
32
33 class Faculty: public Person
34 {
35 private:
36     Discipline department;
37 public:
38     // Constructors.
39     Faculty(string name, Discipline d) : Person(name)
40     {
41         department = d;
42     }
43     void setDepartment(Discipline d) { department = d; }
44     Discipline getDepartment() { return department; }
45 }
```

## inheritance2.cpp 的内容

```cpp
1 // Include "inheritance2.h"
2 //************************************************
3 // For use by the Student class.
4 //************************************************
5 //************************************************
6 Student::Student(string name, Discipline d, Person *adv)
7     : Person(name) // Base constructor initialization
8 {
9     major = d;
10     advisor = adv;
11 }
```

新构造函数在学生光盘的 Program 11-21 App 中演示，它几乎与 Program 11-19 相同。唯一的区别是 Program 11-21 App 包含 inheritance2.h 而不是 inheritance1.h，并且可以与 inheritance2.cpp 一起编译和链接。它可以在学生光盘的 PRT-11-21App.cpp 中找到。

重要的是要记住，基类构造函数的参数必须在派生类构造函数的定义中指定，而不是在其声明中。对于 Student 类，构造函数的声明发生在 inheritance.h 文件的第 25 行。相应的定义从 inheritance.cpp 文件的第 5 行开始，并在第 6 行指定要传递给 Person 父类的参数。

## 检查点

- 11.42 基类构造函数在派生类构造函数之前被调用的原因是什么？
- 11.43 你认为为什么基类构造函数的参数在派生类构造函数的定义中指定，而不是在其声明中指定？
- 11.44 向基类构造函数传递参数解决了继承中选择基类构造函数的问题。同样的问题会出现在组合中吗？也就是说，是否存在这样的情况：一个类的构造函数可能需要将参数传递给组合类的构造函数？如果是，将使用什么 C++ 语法来传递参数，并构建一个简单示例来验证你的猜测。
- 11.45 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;
class Base
{
public:
    Base() { cout << "Entering the base.\n"; }
    ~Base() { cout << "Leaving the base.\n"; }
};
class Derived : public Base
{
public:
    Derived() { cout << "Entering the class Derived.\n"; }
    ~Derived() { cout << "Leaving the class Derived.\n"; }
};

// ...
int main()
{
    Derived output;
    return 0;
}
```

- 11.46 以下程序将显示什么？

```cpp
#include <iostream>
using namespace std;

class Base
{
public:
    Base() { cout << "Instantiating the base class\n"; }
    ~Base() { cout << "Destroying the base class\n"; }
};

class Derived : public Base
{
public:
    Derived() { cout << "Instantiating the derived class\n"; }
    ~Derived() { cout << "Destroying the derived class\n"; }
};

int main()
{
    Derived program;
    return 0;
}
```

## 11.13 重写基类函数

CONCEPT：派生类可以通过定义具有相同名称和参数列表的派生类成员函数来重写其基类的成员函数。

![](img/c9f24889fd2f47832bbfd58a740f2229_1202_0.png)

## 重写基类函数

派生类定义其从基类继承的成员函数的自己的版本通常很有用。这可以将成员函数特殊化以满足派生类的需求。当这种情况发生时，基类成员函数被认为被派生类重写或重新定义。

作为一个简单的例子，假设我们想要一个 Faculty 类，它允许我们为每个教职员工关联一个头衔，例如“Dr.”、“Professor”或“Dean”。为了实现这一点，我们从 Faculty 类派生出新类。我们必须编写一个新构造函数来设置头衔，然后重写继承的 getName() 成员函数以返回带有头衔的名称。

```cpp
class Faculty: public Faculty
{
private:
    string title;
public:
    // Default constructor
    Faculty()
    { setTitle(""); }

    // This constructor allows the specification of a
    // Faculty's name, discipline, and string title
    Faculty(string d, string t)
    : Faculty(name, d)
    { setTitle(t); }

    void setTitle(string t) { title = t; }

    // Override the getName function.
    string getName() { return name + " " + title; }
};
```

程序 11-21 说明了使用此类及其重写的成员函数。它使用文件 inheritance3.h 和 inheritance3.cpp。类声明与 inheritance2.cpp 中所示的类声明类似，只是添加了 getName() 函数。inheritance3.cpp 与 inheritance2.cpp 相同。inheritance2.h 和 inheritance2.cpp 的代码清单可以在第 11.12 节末尾找到。所有这些文件的副本都包含在学生光盘中。

## 程序 11-21

```cpp
// This program illustrates member function overriding.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// These classes of ships are used to define
// types of enumerated types.
enum shipType {SHUTTLE};

struct ship {
    string name;
    shipType type;
};

int main()
{
    ship myShip;
    myShip.name = "Galileo";
    myShip.type = SHUTTLE;

    cout << "Ship name: " << myShip.name << endl;
    cout << "Ship type: ";
    switch (myShip.type)
    {
        case SHUTTLE: cout << "Shuttle"; break;
    }
    cout << endl;

    return 0;
}
```

程序输出
琼斯博士教授考古学。
福斯特博士是 Theresa Jones 的导师。

## 在重写函数的基类和派生类版本之间进行选择

派生类对象如果重写了基类成员函数，则包含该函数的一个版本。该版本将通过使用成员函数调用表达式中的类型信息来确定调用哪个函数。例如，在程序 11-21 中，有

