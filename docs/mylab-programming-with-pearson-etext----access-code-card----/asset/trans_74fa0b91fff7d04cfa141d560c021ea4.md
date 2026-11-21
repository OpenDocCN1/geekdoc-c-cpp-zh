
多重继承的一个常见问题是，每个基类可能包含同名的数据成员或成员函数。当你尝试编译时，这可能导致歧义问题。请参考多重继承示例（图 23.7–23.11）。类 Base1（图 23.7）包含一个受保护的 int 数据成员——value（第 20 行），一个构造函数（第 10–13 行）用于设置 value，以及一个公共成员函数 getData（第 15–18 行）用于返回 value。

```
Fig. 23.7: Base1.h
Definition of class Base1
#ifndef BASE1_H
#define BASE1_H

class Base1 definition
class Base1
{
public:
   Base1( int parameterValue )
      : value( parameterValue )
   { } // end Base1 constructor

   int getData() const
   {
      return value;
   } // end function getData

protected:
   int value; // inherited by derived class
}; // end class Base1

#endif // BASE1_H
```

图 23.7 | 演示多重继承—Base1.h。

类 Base2（图 23.8）与类 Base1 类似，只是其受保护数据是一个名为 letter 的 char（第 20 行）。与类 Base1 类似，Base2 有一个公共成员函数 getData，但该函数返回 char 数据成员 letter 的值。

```
Fig. 23.8: Base2.h
Definition of class Base2
#ifndef BASE2_H
#define BASE2_H

class Base2 definition
class Base2
{
public:
   Base2( char characterData )
      : letter( characterData )
   { } // end Base2 constructor

   char getData() const
   {
      return letter;
   } // end function getData
protected: // accessible to derived classes
   char letter; // inherited by derived class
}; // end class Base2

#endif // BASE2_H
```

图 23.8 | 演示多重继承—Base2.h。

类 Derived（图 23.9–23.10）通过多重继承同时从类 Base1 和类 Base2 继承。类 Derived 继承一个名为 real 的私有 double 类型数据成员（图 23.9，第 20 行），一个用于初始化类 Derived 所有数据的构造函数，以及一个公共成员函数 getReal，用于返回 double 变量 real 的值。

```
Fig. 23.9: Derived.h
Definition of class Derived which inherits
multiple base classes (Base1 and Base2).
#ifndef DERIVED_H
#define DERIVED_H

#include <iostream>
#include "Base1.h"
#include "Base2.h"
using namespace std;

// class Derived definition
class Derived : public Base1, public Base2
{
friend ostream &operator<<( ostream &, const Derived & );
public:
   Derived( int, char, double );
   double getReal() const;
private:
   double real; // derived class's private data
}; // end class Derived

#endif // DERIVED_H
```

图 23.9 | 演示多重继承—Derived.h。

```
Fig. 23.10: Derived.cpp
Member-function definitions for class Derived
#include "Derived.h"

// constructor for Derived calls constructors for
// class Base1 and class Base2.

// use member initializers to call base-class constructors
Derived::Derived( int integer, char character, double double1 )
   : Base1( integer ), Base2( character ), real( double1 ) {}

// return real
double Derived::getReal() const
{
   return real;
} // end function getReal

// display all data members of Derived
ostream &operator<<( ostream &output, const Derived &derived )
{
   output << " Integer: " << derived.value << "\n Character: "
      << derived.letter << "\nReal number: " << derived.real;
   return output; // enables cascaded calls
} // end operator<<
```

图 23.10 | 演示多重继承—Derived.cpp。

要指示多重继承（如图 23.9 所示），我们在类 Derived 后面的冒号 (:) 之后跟一个由逗号分隔的基类列表（第 13 行）。在图 23.10 中，请注意，构造函数 Derived 使用成员初始化器语法（第 9 行）显式调用其每个基类（Base1 和 Base2）的基类构造函数。基类构造函数的调用顺序是指定继承的顺序，而不是提及其构造函数的顺序。另外，如果基类构造函数未在成员初始化器列表中显式调用，则其默认构造函数将被隐式调用。

重载的流插入运算符（图 23.10，第 18–23 行）使用其第二个参数——对 Derived 对象的引用——来显示 Derived 对象的数据。该运算符函数是 Derived 的友元，因此 operator<< 可以直接访问类 Derived 的所有受保护和私有成员，包括受保护数据成员 value（从类 Base1 继承）、受保护数据成员 letter（从类 Base2 继承）和私有数据成员 real（在类 Derived 中声明）。

现在让我们来检查测试图 23.7–23.10 中类的 main 函数（图 23.11）。第 11 行创建 Base1 对象 base1 并将其初始化为 int 值 10。第 12 行创建 Base2 对象 base2 并将其初始化为 char 值 'Z'。第 13 行创建 Derived 对象 derived 并将其初始化为包含 int 值 7、char 值 'A' 和 double 值 3.5。

```
Fig. 23.11: fig23_11.cpp
Driver for multiple-inheritance example.
#include <iostream>
#include "Base1.h"
#include "Base2.h"
#include "Derived.h"
using namespace std;

int main()
{
   Base1 base1( 10 ); // create Base1 object
   Base2 base2( 'Z' ); // create Base2 object
   Derived derived( 7, 'A', 3.5 ); // create Derived object

   // print data members of base-class objects
   cout << "Object base1 contains integer " << base1.getData()
      << "\nObject base2 contains character " << base2.getData()
      << "\n\nObject derived contains:\n" << derived << "\n\n";

   // print data members of derived-class object
   // scope resolution operator resolves getData ambiguity
   cout << "Data members of Derived can be accessed individually:"
      << "\n\n Integer: " << derived.Base1::getData()
      << "\n Character: " << derived.Base2::getData()
      << "\n Real number: " << derived.getReal() << "\n\n";
   cout << "Derived can be treated as an object of either base class:\n";

   // treat Derived as a Base1 object
   Base1 *base1Ptr = &derived;
   cout << "base1Ptr->getData() yields " << base1Ptr->getData() << "\n";

   // treat Derived as a Base2 object
   Base2 *base2Ptr = &derived;
   cout << "base2Ptr->getData() yields " << base2Ptr->getData() << endl;
} // end main
```

图 23.11 | 演示多重继承。

对象 base1 包含整数 10
对象 base2 包含字符 Z
对象 derived 包含：
整数：7
字符：A
实数：3.5

Derived 的数据成员可以单独访问：
整数：7
字符：A
实数：3.5

Derived 可以被视为任一基类的对象：
base1Ptr->getData() 产生 7
base2Ptr->getData() 产生 A

第 16–18 行显示每个对象的数据值。对于对象 base1 和 base2，我们调用每个对象的 getData 成员函数。尽管本示例中有两个 getData 函数，但这些调用并不歧义。在第 16 行，编译器知道 base1 是类 Base1 的对象，因此调用类 Base1 的 getData。在第 17 行，编译器知道 base2 是类 Base2 的对象，因此调用类 Base2 的 getData。第 18 行使用重载的流插入运算符显示对象 derived 的内容。

## 解决派生类从多个基类继承同名成员函数时产生的歧义问题

第 22–25 行再次使用类 Derived 的 getData 成员函数输出对象 derived 的内容。然而，存在一个歧义问题，因为该对象包含两个 getData 函数，一个从类 Base1 继承，另一个从类 Base2 继承。通过使用作用域解析运算符，可以轻松解决此问题。表达式 derived.Base1::getData() 获取从类 Base1 继承的变量的值（即名为 value 的 int 变量），而 derived.Base2::getData() 获取从类 Base2 继承的变量的值（即名为 letter 的 char 变量）。real 中的 double 值通过调用 derived.getReal() 无歧义地打印——层次结构中没有其他同名成员函数。

## 演示多重继承中的 Is-A 关系

单继承的 is-a 关系也适用于多重继承关系。为演示这一点，第 29 行将对象 derived 的地址赋给 Base1 指针 base1Ptr。这是允许的，因为类 Derived 的对象是类 Base1 的对象。第 30 行通过 base1Ptr 调用 Base1 成员函数 getData，以获取对象 derived 中仅 Base1 部分的值。第 33 行将对象 derived 的地址赋给 Base2 指针 base2Ptr。这是允许的，因为类 Derived 的对象是类 Base2 的对象。第 34 行通过 base2Ptr 调用 Base2 成员函数 getData，以获取对象 derived 中仅 Base2 部分的值。

## 23.8 多重继承和虚基类

在第 23.7 节中，我们讨论了多重继承，即一个类从两个或多个类继承的过程。例如，C++ 标准库使用多重继承来形成类 basic_iostream（图 23.12）。

![](img/0310f3cd20c160f0738f75124d000f05_990_0.png)

图 23.12 | 使用多重继承形成类 basic_iostream。

类 basic_ios 是 basic_istream 和 basic_ostream 的基类，它们各自通过单继承形成。类 basic_iostream 从 basic_istream 和 basic_ostream 继承。这使得类 basic_iostream 的对象能够提供 basic_istream 和 basic_ostream 的功能。在多重继承层次结构中，图 23.12 所述的继承被称为菱形继承。因为类 basic_istream 和 basic_ostream 各自从 basic_ios 继承，所以 basic_iostream 存在潜在问题。类 basic_istream 可能包含类 basic_ios 成员的两个副本——一个通过类 basic_istream 继承，另一个
