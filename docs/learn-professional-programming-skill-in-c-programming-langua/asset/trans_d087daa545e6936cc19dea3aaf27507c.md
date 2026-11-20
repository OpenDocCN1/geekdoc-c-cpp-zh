
与程序的其余部分隔离，我们不能在不使用该类的对象的情况下访问类的任何成员。

## 对象的声明

当我们声明一个类时，它就成为一种用户定义的数据类型，并允许我们声明对象。可以通过使用类名后跟对象名或用逗号分隔的对象列表，从类中声明一个对象。以下是从类中声明对象的一般声明：

```
Class_Name <Object-1, Object-2, Object-3 ......... , Object-n;>
```

Class_Name 表示我们要从中声明对象的类的名称，Object-1 到 Object-n 的列表表示我们要从类中声明的对象数量。当我们从类中声明一个对象时，我们会为该对象赋予一个用户定义的名称。对象的用户定义名称必须是一个有效的标识符，且必须遵循 C++ 编程语言变量命名规范。当我们想要同时从类中声明多个对象时，我们会将所有对象名称写在列表中，并在它们之间加上逗号。当我们从类中声明一个对象时，计算机内存中会为该对象创建一个内存位置。对象的内存位置表示类的完整结构，类的每个成员数据在该对象的内存位置中都有自己的内存位置。因此，我们可以说，当为对象创建一个内存位置时，该对象的内存位置会根据我们声明该对象的类的成员数据进一步划分为较小的内存位置。

## 使用对象访问类成员

对象是从类中声明的变量，用于访问我们声明该对象的类的成员。一个类通常有三种类型的成员，例如 private、protected 和 public。类的 public 成员可以在程序的任何位置访问，而类的 private 和 protected 成员不能像 public 成员那样在程序的任何位置访问。类的 private 成员只能在声明它的类内部访问，类的 protected 成员只能在声明它的类内部以及从该类派生的所有派生类内部访问，但 protected 成员不能在声明该 protected 成员的类外部以及其所有派生类外部访问。我们可以在整个程序的任何位置直接使用该类的对象访问类的 public 成员，而 protected 和 private 成员不能直接使用类的对象在其作用域外访问。以下是使用该类的对象访问类成员的一般声明：

```
Object_Name . Member_Data
Object_Name . Member_Function
```

要访问类成员，点运算符 (.) 用于对象名和我们要访问的类成员之间。在上述声明中，Object_Name 表示我们要使用的对象名称以访问类成员，Member_Data 表示我们要访问的类的成员数据，Member_Function 表示我们要访问的类的成员函数名称。

## 程序 # 1

| Content |
| :--- |
| 编写一个程序，演示使用类的对象访问类的 private、protected 和 public 成员。 |
| #include <conio.h> |
| #include <iostream> |
| using namespace std; |
| |
| class myclass |
| { |
| private: |
| int x;    //Declare an integer variable x as a private |
| protected: |
| int y;             //Declare an integer variable y as a protected |
| public: |
| double z;          //Declare a double variable z as a public |
| public: |
| void myfunc(void)  //Declare a member function as a public |
| { |
| cout<<"Welcome to Object Oriented Programming in C++"; |
| } |
| }; |
| |
| int main() |
| { |
| myclass Obj1;      //Declare an object Obj1 from the class |
|                   //myclass |
| Obj1.x = 2;        //Access the private member data x |
| Obj1.y = 3;        //Access the protected member data y |
| Obj1.z = 5;        //Access the public member data z |
| Obj1.myfunc();     //Access the public member function |
|                   //myfunc() |
| getch(); |
| return 0; |
| } |

在上述程序中，我们声明了一个类 myclass。myclass 是我们声明的类的用户定义名称。类 myclass 包含四个成员，其中三个成员是成员数据，一个成员是成员函数。上述类的成员数据是三个普通变量，例如变量 x、y 和 z。变量 x 和 y 是整型变量，变量 z 是双精度型变量。变量 x 的访问级别是 private，变量 y 的访问级别是 protected，变量 z 的访问级别是 public。成员函数 myfunc() 的访问级别也是 public。在上述程序的 main 函数中，我们声明了一个对象 Obj1，并使用对象 Obj1 访问了类的所有四个成员。当我们运行上述程序时，它会生成错误，因为在上述程序中，我们在程序的 main 函数内部访问了类的 private 和 protected 成员。类的 private 成员始终局限于类，我们不能在声明该 private 成员的类体外部访问类的 private 成员；类的 protected 成员只能在派生类内部访问，但我们不能在声明该 protected 成员的类外部以及在程序中的任何其他函数或 main 函数内部访问类的 protected 成员。基类和派生类的概念称为继承。继承将在本章后面详细介绍。

## 程序 # 2

| Content |
| --- |
| 编写一个程序，演示使用默认构造函数和带参数构造函数。 |
| #include <iostream> |
| #include <conio.h> |
| using namespace std; |
| class myclass |
| { |
| public: |
| myclass() |
| { |
| cout<<"Welcome to Object Oriented Programming in C++"<<"\n"; |
| } |
| myclass(int x) |
| { |
| cout<<"The value of x = "<<x; |
| } |
| }; |
| int main() |
| { |
| myclass Obj1; //Declare an object Obj1 from class myclass |
| myclass Obj2(3); //Declare an object Obj2 with one argument |
| getch(); |
| return 0; |
| } |

在上述程序中，我们声明了一个类 myclass。myclass 是我们声明的类的用户定义名称。在上述类中，我们声明了两个构造函数，第一个构造函数是默认或无参数构造函数，第二个构造函数是带参数的构造函数，它接受一个作为整型变量的参数。在上述程序的 main 函数中，我们声明了两个对象 Obj1 和 Obj2。对象 Obj1 是一个无参数对象，不接受任何参数或形参，第二个对象 Obj2 接受一个参数。当我们运行上述程序时，第一个对象 Obj1 调用或调用默认或无参数构造函数并在屏幕上显示一条文本消息，而第二个对象 Obj2 调用带参数的构造函数并显示变量 x 的值，即我们作为参数传递给对象 Obj2 的 3。

## 程序 # 3

| Content |
| :--- |
| 编写一个程序，从键盘读取两个整数值，并使用构造函数在屏幕上显示它们。 |
| #include <conio.h> |
| #include <iostream> |
| using namespace std; |
| class A |
| { |
| private: |
| int x, y; |
| public: |
| A() //Declare a default constructor |
| { |
| cout<<"Enter two integer values"<<"\n"; |
| cin>>x>>y; |
| cout<<"The value of x = "<<x<<"\n"; |
| cout<<"The value of y = "<<y; |
| } |
| }; |
| |
| int main() |
| { |
| A Obj1; //Declare an object Obj1 that invokes a constructor A |
| getch(); |
| return 0; |
| } |

在上述程序中，我们声明了两个私有整型变量 x 和 y 以及一个构造函数 A()，并在程序的 main 函数中声明了类 A 的一个对象 Obj1。当我们运行上述程序时，对象 Obj1 会自动调用构造函数 A()，该构造函数从键盘读取两个整数值并将它们存储在变量 x 和 y 中，然后在屏幕上显示它们。

## 程序 # 4

```
Write a program that reads two integer values from the keyboard
using a member function of the class and displays these values
on the screen using another member function of the class.
#include <conio.h>
#include <iostream>
using namespace std;
class A
{
private:
int x, y;
public:
void input()
{
cout<<"Enter two integer values"<<"\n";
cin>>x>>y;
}
```
