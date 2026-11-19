

![](img/12fdd2321a174fc4308428425c32fe0d_200_0.png)

## 图 6.1 继承的 UML 图

示例 6.1 显示了三个类的定义。

## 示例 6.1 src/derivation/qmono/student.h

```
#ifndef STUDENT_H
#define STUDENT_H

#include <QString>

class Student {
public:
    Student(QString nn, long id, QString major, int year = 1);
    ~Student() {}
    QString getClassName() const;
    QString toString() const;

private:
    QString m_Name;
    QString m_Major;
    long m_StudentId;

protected:
    int m_Year;
    QString yearStr() const;
};

class Undergrad: public Student {
public:
    Undergrad(QString name, long id, QString major, int year, int sat);
    QString getClassName() const;
    QString toString() const;

private:
    int m_SAT; // Scholastic Aptitude Test score total.
};

class GradStudent : public Student {
public:
    enum Support { ta, ra, fellowship, other };
    GradStudent(QString mm, long id, QString major,
                int yr, Support support);

    QString getClassName() const;
    QString toString() const;

protected:
    static QString supportStr(Support sup);

private:
    Support m_Support;
};

#endif // #ifndef STUDENT_H
```

每个派生类的**类头**指定其派生的基类以及所使用的派生种类。在此我们使用 `public` 派生。1 这三个类都有一个名为 `getClassName()` 的函数和一个名为 `toString()` 的函数。派生类中这两个函数的版本**重写**了相应的基类函数。每个这样的派生类函数必须具有与其重写的基类函数相同的签名和返回类型。示例 6.2 定义了 `Student` 的成员函数。

1 第 22.4 节讨论了三种派生：public、protected 和 private。

## 示例 6.2 src/derivation/qmono/student.cpp

```
[ . . . ]
#include <QTextStream>
#include "student.h"
Student::Student(QString nn, long id, QString major, int year)
  : m_Name(nn), m_Major(major), m_StudentId(id), m_Year(year) {}
QString Student::getClassName() const {
  return "Student";
}
QString Student::toString() const {
  QString retval;
  QTextStream os(&retval);
  os << "[" << getClassName() << "]"
     << " name: " << m_Name
     << " id: " << m_StudentId
     << " year: " << yearStr()
     << " Major: " << m_Major;
  return retval;
}
```

1 将内容写入流并返回其字符串。

Undergrad 的成员函数在示例 6.3 中定义。很明显，Undergrad::toString() 必须生成一个字符串，该字符串除了包含其自身数据 m_SAT（综合学术能力测试分数）外，还包含 Student 数据。2 牢记 Student 的数据成员是私有的，解决此问题的方法是让 Undergrad::toString() 调用公共函数 Student::toString()。因此，封装得以保留，职责得到合理分配：Student 负责 Student 数据，Undergrad 负责 Undergrad 数据。

## 示例 6.3 src/derivation/qmono/student.cpp

```
[ . . . ]
Undergrad::Undergrad(QString name, long id, QString major,
                     int year, int sat)
  : Student(name, id, major, year), m_SAT(sat)
{
}

QString Undergrad::getClassName() const {
  return "Undergrad";
}

QString Undergrad::toString() const {
  QString result;
  QTextStream os(&result);
  os << Student::toString()
     << " \n[SAT: "
     << m_SAT
     << " ]\n";
  return result;
}
```

- 1 基类对象被视为派生对象的子对象。类成员和基类都必须按照它们在类定义中出现的顺序进行初始化。
- 2 调用基类版本。
- 3 然后添加特定于 Undergrad 的项目。

## 基类的成员初始化

因为每个 `Undergrad` 都是一个 `Student`，每当你创建一个 `Undergrad` 对象时，你也必须创建并初始化一个 `Student`。此外，你必须调用 `Student` 构造函数来初始化任何派生对象的 `Student` 部分。

在构造函数的成员初始化器中，你可以将基类名称视为派生类的隐式成员。

- * 它首先被初始化，*在*派生类成员初始化之前。
- * 如果你不指定如何初始化基类，则调用其默认构造函数。
- * 如果没有基类默认构造函数，编译器将报告错误。

查看 Undergrad 构造函数的签名。参数列表包含 Student 私有数据成员的值，因此 Undergrad 成员函数不可能为这些值赋值。进行这些赋值的唯一方法是将这些值传递给 Student 构造函数，该构造函数不是私有的。

GradStudent 有一些你需要正确处理的附加功能，如示例 6.4 所示。

## 示例 6.4 src/derivation/qmono/student.cpp

```
[ . . . ]
GradStudent::GradStudent(QString nn, long id, QString major, int yr,
                         Support support) : Student(nn, id, major, yr),
                         m_Support(support) { }
QString GradStudent::toString() const {
    return QString("*%1%2%3 |%4*")
        .arg(Student::toString())
        .arg("\n [Support: ")
        .arg(supportStr(m_Support));
}
```

- 1 另一种 QString 风格。
- 2 调用基类版本。
- 3 然后添加特定于 GradStudent 的项目。

## 扩展

在两个派生类版本的 toString() 中，在处理派生类属性之前，我们显式调用 Student::toString()，它提供了（私有）基类属性。每个派生类版本的 toString() 都扩展了 Student::toString() 的功能。

值得重复的是，由于 Student 的大多数数据成员都是私有的，你需要一个非私有的基类函数（例如 toString()）来让派生类访问私有基类数据成员。派生类对象不能直接访问 Student 的私有成员，即使它包含这些成员。这种安排肯定需要一些时间来适应！

## 6.1.1 继承客户端代码示例

GradStudent 是一个 Student，其含义是 GradStudent 对象可以在任何可以使用 Student 对象的地方使用。示例 6.5 所示的客户端代码创建了一些实例，并直接以及通过指针间接地对 GradStudent 和 Undergrad 实例执行操作。

## 示例 6.5 src/derivation/qmono/student-test.cpp

```
#include <QTextStream>
#include "student.h"

static QTextStream cout(stdout);

void finish(Student* student) {
    cout << "\nThe following "
         << student->getClassName()
         << " has applied for graduation.\n "
         << student->toString() << "\n";
}

int main() {
    Undergrad us("Frodo Baggins", 5562, "Ring Theory", 4, 1220);
    GradStudent gs("Bilbo Baggins", 3029, "History", 6, GradStudent::fellowship);
    cout << "Here is the data for the two students:\n";
    cout << gs.toString() << endl;
    cout << us.toString() << endl;
    cout << "\nHere is what happens when they finish their studies:\n";
    finish(us);
    finish(gs);
    return 0;
}
```

要构建此应用程序，请按如下方式使用 qmake 和 make：

```
src/derivation/qmono> qmake -project
src/derivation/qmono> qmake
src/derivation/qmono> make
```

## 然后按如下方式运行：

```
src/derivation/qmono> ./qmono
Here is the data for the two students:
[Student] name: Bilbo Baggins; Id: 3029; Year: graduate student; Major: History
[Support: fellowship]

[Student] name: Frodo Baggins; Id: 5562; Year: senior; Major: Ring Theory
[SAT: 1220]
```

当他们完成学业时会发生以下情况：

以下 Student 已申请毕业。

```
[Student] name: Frodo Baggins; Id: 5562; Year: senior; Major: Ring Theory
```

以下 Student 已申请毕业。

```
[Student] name: Bilbo Baggins; Id: 3029; Year: graduate student; Major: History
src/derivation/qmono>
```

在 finish() 函数中，参数 student 是一个基类指针。无论 student 指向什么类型的对象，调用 student->toString() 都会调用 Student::toString()。但是，例如，如果 student 指向一个 GradStudent，输出消息中应该提到 fellowship。此外，你应该在 toString() 消息中看到 [GradStudent]，但你没有。

对间接函数调用使用运行时绑定将更合适，以确定每个对象适合哪个 toString()。

由于其 C 语言根源，C++ 有一个编译器，它试图出于性能原因在编译时绑定函数调用。使用继承和基类指针时，编译器无法知道它正在操作什么类型的对象。在没有运行时检查的情况下，可能会调用不合适的函数。C++ 要求使用特殊关键字来启用通过指针和引用的函数调用的运行时绑定。该关键字是 **虚**，它启用了 **多态**，将在下一节中解释。

1 如果输出在这里显示 [GradStudent] 就好了。

