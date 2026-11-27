

void setMajor(Discipline d) { major = d; }
Discipline getMajor() { return major; }

// Accessors for the inherited members.
Person::getName() { return name; }
Person::getIdNum() { return idNum; }

} // End class FacultyPerson.

class FacultyPerson : public Person
{
private:
    Discipline department;
public:
    // Constructor.
    FacultyPerson(string n, Discipline d)
    {
        // Access the protected base class member.
        name = n;
        department = d;
    }

    // Other member functions.
    void setDepartment(Discipline d) { department = d; }
    Discipline getDepartment() { return department; }
};

## inheritance.cpp 的内容

```cpp
#include "inheritance.h"
//***********************************************************
// Definition of the Student class. *
//***********************************************************
Student::Student(string name, Discipline d, Person advisor) : Person(name, advisor)
{
    // Access the protected base class member.
    name = name;

    // Access the other members.
    major = d;
    advisor = adv;
}
```

程序 11-18 演示了这些类的用法。

程序 11-19

```cpp
// This program demonstrates the use of
// objects of derived classes.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// These arrays of string are used to print
// values of enumerated types.
const string ARCHEOLOGY[] = {"Archeology", "Computer Science"};
const string MAJOR[] = {"Archeology", "Computer Science"};
const string DEGREE[] = {"Bachelor's", "Master's", "Doctoral"};
int main()
{
    // Create Faculty and Student objects.
    Faculty prof("Indiana Jones", ARCHEOLOGY[0]);
    Student stu("Dean Holster", ARCHEOLOGY[0], sophomore);
    cout << prof.getName() << " teaches " << prof.getMajor() << endl;
    cout << stu.getName() << "'s advisor is " << stu.getAdvisor() << endl;
    return 0;
}
```

程序输出

Professor Indiana Jones teaches Archeology.
Dean Holster's advisor is Indiana Jones.

虽然我们的示例没有显示，但基类的成员函数也可以声明为 protected。受保护的成员函数可以由派生类的成员函数，以及友元函数和友元类调用。

## 基类访问说明

除了 public，C++ 还允许将 protected 和 private 用作基类访问说明，如以下（未完全指定）示例所示。

```cpp
class Cat : protected Feline
{
};

class tag : private classname
{
};
```

小心不要混淆基类访问说明与成员访问说明。成员访问说明确定类中定义的成员的访问类型，而基类访问说明确定从基类继承的成员的访问权限。表 11-2 和图 11-8 显示了基类中成员访问说明与确定继承成员访问权限的基类说明之间的关系。

### 表 11-2 基类访问说明

| 基类访问说明 | 基类成员在派生类中如何显示 |
| :--- | :--- |
| private | • 基类的私有成员对派生类不可访问。<br>• 基类的提升成员成为派生类的私有成员。<br>• 基类的公有成员成为派生类的私有成员。 |
| protected | • 基类的私有成员对派生类不可访问。<br>• 基类的提升成员成为派生类的受保护成员。<br>• 基类的公有成员成为派生类的受保护成员。 |
| public | • 基类的私有成员对派生类不可访问。<br>• 基类的提升成员成为派生类的受保护成员。<br>• 基类的公有成员成为派生类的公有成员。 |

图 11-8

![](img/c9f24889fd2f47832bbfd58a740f2229_1194_0.png)

## 检查点

- 11.35 继承实现了类之间什么类型的关系？
- 11.36 为什么将基类视为其派生类的超类是合理的？
- 11.37 什么是基类访问说明？
- 11.38 设想一个包含两个类的示例，其中一个类是另一个类的特例，并为这两个类编写声明，将特例编写为派生类。
- 11.39 私有成员和受保护成员有什么区别？
- 11.40 成员访问说明和基类访问说明有什么区别？
- 11.41 假设一个程序有以下类声明：

```cpp
class Checkpoint
{
private:
    int a;
protected:
    int b;
public:
    int c;
    void setX(int x) { a = x; }
    void setY(int y) { b = y; }
    void setZ(int z) { c = z; }
};
```

回答以下问题。

A) 假设另一个类 `quiz` 从 `Checkpoint` 类派生。以下是其声明的第一行：

```cpp
class quiz : private Checkpoint
```

指示 `Checkpoint` 类的每个成员是 `private`、`protected`、`public` 还是 `inaccessible`：

- a:
- b:
- c:
- setX():
- setY():
- setZ():

B) 假设从 `Checkpoint` 类派生的 `quiz` 类声明为

```cpp
class quiz : protected Checkpoint
```

指示 `Checkpoint` 类的每个成员是 `private`、`protected`、`public` 还是 `inaccessible`：

- a:
- b:
- c:
- setX():
- setY():
- setZ():

C) 假设从 `Checkpoint` 类派生的 `quiz` 类声明为

```cpp
class Quiz : public Checkpoint
```

指示 Checkpoint 类的每个成员是 private、protected、public 还是 inaccessible：

- a.
- b.
- c.
- d.
- e.
- f.

D) 假设从 `Checkpoint` 类派生的 `Quiz` 类声明为

```cpp
class Quiz : Checkpoint
```

Checkpoint 类是私有、公有还是受保护的基类？

## 11.12 构造函数、析构函数和继承

概念：在实例化派生类对象时，基类构造函数在派生类构造函数之前被调用。当对象被销毁时，派生类析构函数在基类析构函数之前被调用。

回顾，每当创建类的对象时，编译器都会自动调用构造函数。因为派生类的每个对象也是其内嵌的基类对象，所以创建派生类对象涉及创建内嵌的基类对象。编译器总是在调用派生类构造函数之前调用基类构造函数。当销毁派生类对象时，此顺序相反：派生类的析构函数在基类的析构函数之前被调用。这种顺序允许派生类构造函数和析构函数在执行工作时使用基类的数据或成员函数。

程序 11-20 在一个简单的程序中说明了这种行为。

### 程序 11-20

```cpp
// This program demonstrates the order in which base and
// derived class constructors and destructors are called.
#include <iostream>
using namespace std;

// Base class
class BaseDemo
{
   public:
      BaseDemo() // Constructor
      { cout << "This is the BaseDemo constructor.\n"; }
      ~BaseDemo() // Destructor
      { cout << "This is the BaseDemo destructor.\n"; }
};

// Derived class
class DerivDemo : public BaseDemo
{
   public:
      DerivDemo() // Constructor
      { cout << "This is the DerivDemo constructor.\n"; }
      ~DerivDemo() // Destructor
      { cout << "This is the DerivDemo destructor.\n"; }
};

int main()
{
   cout << "We will now create a DerivDemo object.\n";
   DerivDemo object;
   cout << "The program is now going to end.\n";
   return 0;
}
```

### 程序输出

我们现在将创建一个 DerivDemo 对象。
这是 BaseDemo 构造函数。
这是 DerivDemo 构造函数。
程序即将结束。
这是 DerivDemo 析构函数。
这是 BaseDemo 析构函数。

