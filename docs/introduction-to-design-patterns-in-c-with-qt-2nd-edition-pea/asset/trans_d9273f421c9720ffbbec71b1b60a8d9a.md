

## 图 22.4 Person–Student–Teacher

在此，类 GradTeachingFellow 派生自两个类：Student 和 Teacher。

```cpp
class GradTeachingFellow : public Student,
                               public Teacher {
// class member functions and data members
};
```

多重继承使用不当可能导致名称冲突和设计问题。在此示例中，getDepartment() 函数同时存在于 Student 和 Teacher 中。例如，学生可能在一个系学习，在另一个系任教。

## 问题

当你在 GraduateTeachingFellow 上调用 getDepartment() 时会发生什么？

```cpp
GraduateTeachingFellow gtf;
Person* pptr = gtf;
Student* sptr = &gtf;
Teacher* tptr = &gtf;
gtf.Teacher::getDepartment();
gtf.Student::getDepartment();
sptr->getDepartment();
tptr->getDepartment();
pptr->getDepartment(); // Ambiguous: runtime error if virtual
gtf.getDepartment(); // Compiler error: ambiguous function call
```

问题当然在于，我们在 GraduateTeachingFellow 类中未提供 getDepartment() 函数。当编译器查找 getDepartment() 函数时，Student 和 Teacher 具有同等优先级。

应避免此类继承冲突，因为它们会导致后来的设计混乱。不过，在此情况下，也可以借助作用域解析来解决。

## 22.3.3.1 virtual 继承

在图 22.4 中，GraduateTeachingFellow 从同一基类继承了多次。该模型还有另一个问题：冗余。此多重继承类的实例可能如图 22.5 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_677_0.png)

## 图 22.5 GradTeachingFellow—非虚拟

Person 具有应仅继承一次的属性。GradTeachingFellow 拥有两个出生日期和两个名字是没有意义的。**虚拟继承**消除了冗余。

当多重继承以有争议的方式使用时，尤其是在虚拟与非虚拟继承/函数的额外复杂性下，可能产生的奇怪问题，似乎促使 Java 语言的设计者将多重继承从其语言中排除。相反，Java 允许程序员定义接口，该接口仅包含抽象（纯虚拟）函数。然后，Java 类可以使用 `implements` 子句来实现其所需的任意数量的接口。

## 22.3.3.2 虚拟基类

基类可以声明为虚拟。虚拟基类与所有具有相同虚拟基类的其他类共享其表示。

在 `Student` 和 `Teacher` 的 `class heads` 中添加关键字 `virtual`，并保持类定义的所有其他细节相同，即可生成示例 22.9。

## 示例 22.9 src/multinheritance/people.h

```cpp
#include "qdatetime.h"

class Person {
public:
    Person(QString name, QDate birthdate)
        : QObject(name.ascii()),
        m_Birthdate(birthdate) {}

    Person(const Person& p) : QObject(p),
        m_Birthdate(p.m_Birthdate) {}

private:
    QDate m_Birthdate;
};

class Student : virtual public Person {
}; // other class members

class Teacher : virtual public Person {
}; // other class members
```

```cpp
class GraduateTeachingFellow : public Student, public Teacher
{
public:
    GraduateTeachingFellow(const Person& p,
                           const Student& s, const Teacher& t) :
        Person(p), Student(s), Teacher(t) {}
};
```

- 1 此处请注意关键字 virtual。
- 2 虚拟继承。
- 3 此处不需要 virtual。
- 4 在多重派生类中，有必要显式初始化所有虚拟基类，以消除关于如何初始化它们的歧义。

使用虚拟继承后，GradTeachingFellow 的实例可能如图 22.6 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_679_0.png)

## 图 22.6 GradTeachingFellow--虚拟

每个虚拟继承自另一个类的类的实例都有一个指向其虚拟基类子对象的指针（或可变偏移量）。虚拟基类指针对程序员不可见，并且通常不需要更改。

在多重继承中，每个虚拟基类指针都指向同一个对象，从而有效地使基类对象在所有派生类“部分”之间共享。

对于任何在其基类中包含虚拟基类的类，该虚拟基类的成员初始化条目必须出现在该类的成员初始化中。否则，虚拟基类将获得默认初始化。

## 22.4 public、protected 和 private 派生

大多数情况下，你可能会看到使用 public 派生的类；例如

```cpp
class Square : public Shape {
// ... };
```

public 派生描述了两个类之间的接口关系。这意味着基类的接口（public 部分）与派生类的接口合并。当可以说派生对象是基类对象时，public 派生是合适的。例如，正方形是一个形状（带有某些附加属性）。

较少见的是，你可能会看到 protected 或 private 派生。这被视为实现关系，而不是 is-a 关系。基类接口（public 部分）与派生类的实现（private 或 protected，取决于派生类型）合并。

实际上，private 派生就像将额外对象作为 private 数据成员添加到派生类中。

同样，protected 派生就像将对象作为 protected 数据成员添加到派生类中，但它共享 this 指针。

示例 22.10 是 private 派生可能合适的情况的一个具体示例。模板类 Stack 从 QList 私有派生。这样做的理由是，栈按定义是一种限制对顶部项目访问的数据结构。类 qStack 从 QVector 公有派生，具有栈预期的 public 接口，但它也允许客户端代码无限制访问栈中的项目，因为它包含 QVector 的整个 public 接口。我们的 Stack 类从 QList 私有派生，因此其 public 接口将客户端代码访问限制为与该数据结构定义一致的少数几个栈操作。

## 示例 22.10 src/privatederiv/stack.h

```cpp
#ifndef _STACK_H_
#define _STACK_H_

#include <QList>

template<class T>
class Stack : private QList<T> {
public:
    bool isEmpty() const {
        return QList<T>::isEmpty();
    }
    T pop() {
        return takeFirst();
    }
    void push(const T& value) {
        prepend(value);
    }
    const T& top() const {
        return first();
    }
    int size() const {
        return QList<T>::size();
    }
    void clear() {
        QList<T>::clear();
    }
};
#endif
```

示例 22.11 显示，客户端代码尝试使用 Stack 的基类（QList）接口是不允许的。

## 示例 22.11 src/protected/deriv/test-cpp

```cpp
#include "stack.h"
#include <QString>
#include <iostream>
using namespace std;

int main() {
    Stack<QString> strs;
    strs.push("nic");
    strs.push("hae");
    strs.push("hoc");
    // strs.removeAt(2);

    int n = strs.size();
    cout << n << " items in stack" << endl;
    for (int i = 0; i < n; ++i)
        cout << strs.pop() << endl;
}
```

- 1 错误：继承的 QList 方法是 private 的。

因此，`private` 派生提供了一种方法来隐藏基类的 `public` 接口，当基类仅用于实现目的时需要这样做。那么 `protected` 派生呢？

假设你想要从此 `Stack` 类派生 `XStack`，一种特定类型的栈。当 `Stack` 从 `QList` 私有派生时，你将无法在 `XStack` 的实现中使用任何 `QList` 成员函数。如果你在实现 `XStack` 时需要使用一些 `QList` 函数，那么在从 `QList` 派生 `Stack` 时，必须使用 protected 派生。`protected` 派生使 `QList` 的 `public` 接口在 `Stack` 中变为 `protected`。在内部，这使派生自 `Stack` 的类能够使用继承的 `QList` `protected` 接口。

## 22.5 复习问题

- 1. 什么是 vtable？
- 2. 什么是多态类型？
- 3. 哪些类型的成员函数不被继承？为什么？
- 4. 在什么情况下应该有 `virtual` 析构函数？
- 5. 当从基类构造函数中调用 `virtual` 函数时会发生什么？
- 6. 什么是 `virtual` 继承？它可以用来解决什么问题？
- 7. 为什么要使用非 public 派生？

