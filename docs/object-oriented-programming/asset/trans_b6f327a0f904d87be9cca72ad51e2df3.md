

在清单70中，College、External 和 Correspondence 类继承自 DelhiUniversity 类，MorningCollege 和 EveningCollege 类继承自 College 类。请注意，MumbaiUniversity 类不是这些类中任何一个类的基类或派生类，而是一个独立的类。Student 类派生自 MumbaiUniversity、MorningCollege、EveningCollege、External 和 Correspondence 类（顺序相同）。每个类都有自己的构造函数和析构函数一对。派生类 Student 有两个成员函数，acceptData() 和 displayData()。此外，在 main() 函数中，Student 类的 s 对象按照这些类的继承顺序调用所有类的构造函数、析构函数和函数。让我们在下一小节中学习如何创建和使用指向对象的指针。

## 2.9 创建和使用指向对象的指针

在 C++ 中，可以通过函数重载、运算符重载以及使用虚函数的动态绑定来实现多态性。动态绑定是动态多态性概念的实际实现。在解释动态绑定之前，让我们先解释多态性和动态多态性。某事物以多种形式出现的现象称为多态性。多态性可以细分为两种形式：静态多态性和动态多态性。本节重点介绍动态多态性，它在 C++ 中应用于派生类重写基类中声明的函数时。

动态多态性是指实体根据其将被使用的角色或上下文而改变其形式。这个概念可以类比为变色龙在不同情况下改变其颜色。当一个函数在运行时存在多种形式时，据说它表现出动态多态性。C++ 编译器在运行时将函数调用与正确的函数定义匹配的过程称为动态绑定。然而，要实现动态绑定，虚函数的概念很重要。您将在本章的下一节中了解虚函数。

在 C++ 编程中，您还可以创建类的指针类型对象。指针是存储另一个变量内存地址的变量。您还可以获取指针所引用的值。获取指针所引用的值的过程称为解引用指针。您可以以创建结构变量的同样方式创建指向类对象的指针。创建类的指针对象的语法如下：

```
class Employee
{
public:
int x;
void employeeDetails()
{
...
}
};
void main()
{
Employee emp;					/*Creating a class object*/
Employee *ptremp;				/*Creating a pointer object of a class
type*/
ptremp=&emp;				/*Initializing pointer object with the
normal object of the class*/
(*ptremp).x; /*Accessing the data member of the class*/
(*ptremp).employeeDetails(); /*Invoking the member function of the class*/
}
```

在前面的代码片段中，ptremp 被声明为 Employee 类的指针对象。ptremp 对象使用 Employee 类的 emp 对象的引用进行初始化。Employee 类有两个公共类成员，即 x 变量和 employeeDetails() 函数。这些类成员通过使用 ptremp 指针对象来访问。* 符号用于获取 ptremp 指针对象所指向位置的实际数据，. 运算符用于访问 Employee 类的成员。请注意，在此上下文中，* 符号称为解引用运算符。解引用运算符用于检索指针所指向的对象。

初始化类类型指针对象的另一种方法是使用 new 运算符，如下面的代码片段所示：

```
class Employee
{
public:
int x;
void employeeDetails()
{
...
};
void main()
{
Employee *ptremp; /*Creating a pointer object of a class type*/
ptremp = new (Employee); /*Initializing pointer object with the new operator*/
ptremp->x; /*Accessing the data member of the class*/
ptremp->employeeDetails(); /*Invoking the data member function of the class*/
delete ptremp; /*releasing memory using the delete operator*/
}
```

在前面的代码片段中，ptremp 被声明为 Employee 类的指针对象。ptremp 指针对象在 new 运算符的帮助下进行初始化，并使用 delete 运算符进行销毁。对于指针，类成员是通过使用 -> 运算符而不是 . 运算符来访问的。然而，两个运算符执行相同的任务，仅在语法上有所不同。

清单 71 显示了在 PointerObject1.cpp 文件中创建类的指针对象的示例（您可以在 CD 的 code/chapter 2 文件夹中找到 PointerObject1.cpp 文件）：

### 清单 71：创建指针对象

```
#include<iostream.h>
class ABC
{
int num1;
//private data member
public:
int num2;
//public data member
void setvalue(int);
void displayvalue();
};
void ABC::setvalue(int p)
{
num1=p;
}
void ABC::displayvalue()
{
cout<<"num1 = "<<num1<<endl;
cout<<"num2 = "<<num2<<endl;
}
void main()
{
ABC obj, *ptr;
// Creating a pointer as well as a normal object
ptr=&obj;
//pointer object is assigned
ptr->setvalue(44);
num2=76;
ptr->displayvalue();
}
```

输出：
num1 = 44
num2 = 76

在清单 71 中，创建了 ABC 类，它具有一个私有成员 num1 和三个公共成员 num2、setValue() 和 displayValue()。setValue() 和 displayValue() 函数在 ABC 类之外使用 :: 运算符定义。在 main() 函数中，obj 和 ptr 分别是 ABC 类的普通对象和指针对象。obj 对象的引用被赋给 ptr 对象。-> 运算符用于访问成员 setValue() 和 num2，ABC 类的 displayValue() 函数通过使用 . 运算符来访问。

清单 72 显示了如何在 PointerObject2.cpp 文件中使用 new 和 delete 运算符初始化和销毁类的指针对象（您可以在 CD 的 code/chapter 2 文件夹中找到 PointerObject2.cpp 文件）：

### 清单 72：将 new 和 delete 运算符与指针对象一起使用

```
#include <iostream.h>
class ABC
{
int num1;
//private data member
public:
int num2;
//public data member
void setvalue(int);
void displayvalue();
};
void ABC::setvalue(int p)
{
num1=p;
}
void ABC::displayValue()
{
cout<<"\nnum1 = "<<num1<<endl;
cout<<"\nnum2 = "<<num2<<endl;
}
void main()
{
ABC *ptr;
// Creating a pointer object
ptr= new ABC();
//pointer object is assigned
ptr->setValue(44);
ptr->num2=76;
ptr->displayValue();
delete ptr;
}
```

输出：
num1 = 44
num2 = 76

在清单 72 中，创建了 ABC 类，它具有一个私有成员 num1 和三个公共成员 num2、setValue() 和 displayValue()。setValue() 和 displayValue() 函数在 ABC 类之外使用 :: 运算符定义。在 main() 函数中，ptr 被声明为 ABC 类的指针对象。ptr 对象使用 new 运算符通过类引用进行初始化。-> 运算符用于访问 ABC 类的 num2、setValue() 和 displayValue() 成员。最后，delete 运算符销毁 ptr 对象。让我们在下一节中学习如何使用虚函数实现动态多态性。

## 2.10 使用虚函数实现动态或晚期绑定

在某些情况下，当您在 C++ 中编写程序时，对象或指针的类型在编译时可能未知。例如，可能存在需要创建员工列表的要求。根据部门的请求和所需的员工类型，需要计算员工的净薪水。在这种情况下，员工数量及其部门不是固定的，这些值在执行时提供。这意味着，在这种情况下，函数与类的绑定是在运行时完成的，此过程称为动态绑定或晚期绑定。

您知道，在 C++ 中，指向基类的指针可以指向任何派生类的对象。例如，假设存在类 A 的一个指针对象。现在，此指针对象可以指向其子类 B 和 C 的对象，如下面的代码片段所示：

```
A *ptrobj;
ptrobj = new B;
ptrobj = new C;
```

