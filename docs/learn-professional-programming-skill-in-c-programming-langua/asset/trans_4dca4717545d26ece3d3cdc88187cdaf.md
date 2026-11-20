

基类中的虚函数。当父类和子类具有同名函数，且该函数在基类或父类中被声明为虚函数时，则使用指向基类的指针而非对象来访问子类的成员函数。当我们从基类声明一个指针时，会将子类对象的内存地址赋给基类的指针变量，然后通过该指针变量调用子类的成员。虚函数将在本章后面详细介绍。

## 按层次结构划分的继承类型

继承是从现有类派生新类的过程。新类称为派生类、子类，现有类称为基类、父类或超类。我们也可以从现有子类派生新类。当从现有子类派生新类时，新子类成为现有或旧子类的子类，而现有或旧子类成为派生或新子类的基类或父类。从现有子类派生新子类，且现有或旧子类成为派生或新子类基类或父类的过程称为类层次结构。类层次结构形成类似树的结构。继承过程根据类层次结构分为以下几种类型：

- 单继承
- 多重继承
- 层次继承
- 多级继承

## 单继承

当从单个现有类派生新类时，这种继承类型称为单继承。在单继承中，每个子类只有一个基类或父类。单继承的一般声明如下：

```
class Derived_Class : Access-Modifier Base_Class
```

## 多重继承

当从多个现有类派生新类时，这种继承类型称为多重继承。在多重继承中，每个子类有两个或多个基类或父类。多重继承的一般声明如下：

```
class Derived_Class : Access-Modifier Base_Class-1, Access-Modifier Base_Class-2,.........., Access-Modifier Base_Class-n
```

上述多重继承声明表明，我们可以从多个现有基类或父类声明一个新类。每个基类或父类都有自己的访问修饰符来控制其成员。多重继承的一般形式如下：

![](img/0e3637a7676877edf76226450b62eb23_356_0.png)

上述多重继承图包含三个类，A、B和类C。类A和类B都是父类，类C是子类。子类C从两个基类A和B派生，这显示了多重继承。多重继承的编程示例如下：

编写一个演示多重继承的程序。

```
#include <conio.h>
#include <iostream>
using namespace std;

class BaseClass1
{
public:
void Func1()
{
cout<<"Function of Base Class1\n";
}
};

class BaseClass2
{
public:
void Func2()
{
cout<<"Function of Base Class2\n";
}
};

class ChildClass : public BaseClass1, public BaseClass2
{
public:
void FuncChild()
{
cout<<"Function of Child Class\n";
}
};

int main()
{
ChildClass ObjChild; //Declare an object from child class
BaseClass1 ObjBase1; //Declare an object from BaseClass1
BaseClass2 ObjBase2; //Declare an object from BaseClass2
//The ChildClass object calls the function of BaseClass1
ObjChild.Func1();
//The ChildClass object calls the function of BaseClass2
ObjChild.Func2();
//The ChildClass object calls its own member function
ObjChild.FuncChild();
//The BaseClass1 object calls its own member function Func1()
ObjBase1.Func1();
//The BaseClass2 object calls its own member function Func2()
ObjBase2.Func2();
getch();
return 0;
}
```

上述程序有两个基类或父类和一个子类。类BaseClass1和BaseClass2是基类或父类，类ChildClass是子类。子类从两个基类BaseClass1和BaseClass2派生。两个基类的成员函数被继承到子类ChildClass中，子类可以访问和使用两个基类的成员函数，因为两个基类的成员函数都被声明为public。基类的对象只能访问其自身类的成员函数，不能直接访问子类ChildClass的成员函数。

## 层次继承

这是一种从单个基类或父类派生多个子类的继承类型。在层次继承中，单个基类或父类有多个子类。层次继承的一般形式如下：

![](img/0e3637a7676877edf76226450b62eb23_358_0.png)

上述层次继承图包含三个类，A、B和类C。类A是基类或父类，类B和类C是从单个基类或父类A派生的子类。基类或父类A同时拥有两个子类B和C，这显示了层次继承。

## 多级继承

这是一种子类进一步成为另一个子类的基类或父类的继承类型。在多级继承中，我们从现有子类派生新子类，并且每个子类进一步拥有新的子类。多级继承的一般形式如下：

![](img/0e3637a7676877edf76226450b62eb23_359_0.png)

上述多级继承图包含三个类，A、B和类C。类A是基类或父类，它有一个子类B。子类B进一步有一个子类C。

## 作用域解析运算符

作用域解析运算符由双冒号(::)表示。该运算符主要用于面向对象编程，用于在类外部访问类成员数据和类成员函数，或在类外部定义类成员。作用域解析运算符还用于访问在声明了同名局部变量的块中的全局变量。在程序中，如果两个变量具有完全相同的名称，但一个变量在整个程序中是全局的，而第二个变量是函数或块的局部变量。全局变量在程序中的任何位置都可访问，除了声明了同名局部变量的那个函数或块。在这种情况下，局部变量会覆盖全局变量。要访问在声明了同名局部变量的那个函数或块中的全局变量，则使用作用域解析运算符。作用域解析运算符用于变量名前面，并作为前缀附加到变量。以下作用域解析运算符的语法用于访问在声明了同名局部变量的块或函数中的全局变量：

```
::Variable_Name
```

以下是在类外部访问类成员的作用域解析运算符的一般语法：

```
Class_Name::Member_Function
Class_Name::Member_Data
```

在上述声明中，Class_Name指定我们要从其体外访问其成员的类的名称，双冒号::指定作用域解析运算符，Member_Function指定我们要在类外部访问的类的成员函数，Member_Data指定我们要在类外部访问的类的成员数据。以下是作用域解析运算符的编程示例：

## 程序 # 7

编写一个访问类体外部类成员的程序。
#include <conio.h>
#include <iostream>
using namespace std;

