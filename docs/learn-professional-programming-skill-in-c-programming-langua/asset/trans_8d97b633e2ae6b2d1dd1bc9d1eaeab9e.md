

## Program # 11

```cpp
#include <conio.h>
#include <iostream>
using namespace std;

class BaseClass
{
public:
void Func1()
{
cout<<"The Function Func1() of the Base Class\n";
}
};

class ChildClass : public BaseClass
{
public:
void Func1()
{
cout<<"The Function Func1() of the Child Class\n";
}
};

int main()
{
BaseClass *ptr; //Declare a pointer variable from BaseClass
ChildClass ObjChild; //Declare an Object of the ChildClass

//Assign address of the child class object to the pointer of the
//BaseClass
ptr = &ObjChild;
ptr->Func1(); //Call the member function Func1()
getch();
return 0;
}
```

在上述程序中，我们有两个类，即 BaseClass 和 ChildClass。BaseClass 是基类或父类，ChildClass 是 BaseClass 的派生类或子类。在两个类中，我们都声明了同名函数 Func1()。在程序的 main 函数中，我们从基类声明了一个指针 *ptr，从派生类或子类声明了一个对象 ObjChild，然后将子类对象 ObjChild 的内存地址赋给指针变量 *ptr。当我们运行上述程序时，它会调用基类的成员函数 Func1() 并显示基类成员函数 Func1() 的内容。如果我们想使用基类访问子类的成员函数 Func1()，则必须使用 virtual 关键字将基类的成员函数 Func1() 声明为虚函数。以下是虚函数的编程示例：

## Program # 12

```cpp
#include <conio.h>
#include <iostream>
using namespace std;

class BaseClass
{
public:
void virtual Func1()
{
cout<<"The Function Func1() of the Base Class\n";
}
};

class ChildClass : public BaseClass
{
public:
void Func1()
{
cout<<"The Function Func1() of the Child Class\n";
}
};

int main()
{
    //Declare a pointer variable from the BaseClass
    BaseClass *ptr;
    ChildClass ObjChild; //Declare an Object of the ChildClass

    //Assign address of the child class object to the pointer of the
    //Base Class
    ptr = &ObjChild;
    ptr->Func1(); //Call the member function Func1()
    getch();
    return 0;
}
```

当我们运行上述程序时，它会调用子类的成员函数 Func1()，因为我们使用 virtual 关键字将基类的成员函数 Func1() 声明为虚函数，并将子类对象的内存地址赋给了基类的指针变量。

## 友元函数

友元函数是声明在类成员列表中的函数，但从技术上讲，它不是类的成员函数。它使用 friend 关键字在类内部声明。friend 是一个内置关键字，用于在类内部声明友元函数。当我们想要访问类外部中声明的私有和受保护成员时，会使用友元函数。类的私有成员通常仅限于声明它们的类内部，且不可在类体外部访问；类的受保护成员仅限于声明它们的类内部以及所有派生类或子类内部，但友元函数拥有特殊的访问权限，可以访问类外部中声明的私有和受保护成员。友元函数可以在类体的任何位置声明，不受访问修饰符的影响，但在类的末尾声明友元函数是一种良好的编程实践。友元函数的原型通常在类体内声明，而友元函数的定义在类体外声明。以下是在类内部声明友元函数的一般形式：

friend 返回类型 函数名 (参数列表)

在上述声明中，friend 是一个内置关键字，用于声明友元函数；返回类型 表示友元函数的返回类型；函数名 表示友元函数的名称；参数列表 表示我们要传递给友元函数的参数或实参列表。以下是友元函数的编程示例：

## Program # 13

```cpp
#include <conio.h>
#include <iostream>
using namespace std;

class A
{
private:
int x;

public:
A(int x1)
{
x = x1;
}

//Declare a function prototype of the friend function inside in
//the Class
friend void Func1(A Obj);
};

//Define the friend function body of class A
void Func1(A Obj)
{
cout<<Obj.x;   //Access the private member of a Class
}

int main()
{
A Obj1(5);   //Declare an object with one parameter from Class A
//Call friend function Func1() to display the value of x
Func1(Obj1);
//Press any key to exit program
getch();
return 0;
}
```

在上述程序中，我们有一个类 A。在该类中，我们声明了一个带参数的构造函数，即 A(int x1)，用于初始化类的私有成员数据 x，并且还在类内部声明了友元函数 Func1() 的原型，该函数用于访问类 A 的私有成员数据 x。在程序的 main 函数中，我们声明了一个带有一个参数的对象 Obj1，用向构造函数 A(int x1) 传递值或数据并初始化类的私有成员数据 x，然后调用类 A 的友元函数 Func1() 来显示私有成员数据或变量 x 的值。

## 运算符重载

运算符重载是一种用于更改运算符自然功能，并将运算符用于其他用户定义目的或任务的机制。存在多种运算符，例如 (+, -, =, *, /, %, &, ~, >, <, >=, <=, ++, --, +=, /=, ||, &&, 0, [], %=, *=, >>, <<=, =, ==) 等。每个运算符都有其自身的功能，每个运算符都用于特定的目的或任务。例如，加法运算符 + 用于相加两个数值，减法运算符 – 用于相减两个数值，等号运算符 = 用于判断两个值是否相等，运算符 ++ 和 -- 分别用于将数值变量递增和递减 1，等等。这些是运算符的自然功能或任务。当我们更改运算符的自然功能，并将运算符用于其他目的时，此过程称为运算符重载。

C++ 编程语言提供了一个内置关键字 operator，用于重载运算符。operator 关键字在类内部用作成员函数。因此，operator 关键字被称为运算符函数。运算符函数是类的成员函数，与其他成员函数一样，它具有返回类型并接受参数或实参。

运算符函数用于重载一元运算符和二元运算符两种类型。我们要重载的运算符位于 operator 关键字与运算符函数的参数或实参列表之间。以下是运算符函数的一般声明：

```
Return_type operator Operator_Symbol (Parameters_list)
```

在上述声明中，Return_type 是运算符函数的返回类型；operator 是一个关键字，用作类的成员函数以重载运算符；Operator_Symbol 是我们要重载的运算符的符号，例如 +、-、*、+=、=、++、--、>、<、>=、<= 等；Parameters_list 是我们要传递给运算符函数的参数或实参列表。可以使用类的对象和我们要重载的运算符符号来调用或触发运算符函数。运算符重载有以下两种类型：

- 一元运算符重载
- 二元运算符重载

## 一元运算符重载

当运算符与单个操作数一起使用时，该运算符称为一元运算符。一元运算符与单个操作数一起使用，可以位于操作数的左侧或右侧。当一元运算符位于操作数的左侧时，该一元运算符称为前置一元运算符；当一元运算符位于操作数的右侧时，该一元运算符称为后置一元运算符。以下是一元运算符的示例：

