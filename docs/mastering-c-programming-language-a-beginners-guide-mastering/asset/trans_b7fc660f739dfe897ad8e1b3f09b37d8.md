
拷贝构造函数是一种构造函数，它利用同一类的另一个对象来初始化一个类的对象。

我们使用 const 关键字是因为需要使值保持稳定，并确保它在代码中不会被修改。与默认构造函数一样，编译器也会提供默认拷贝构造函数。这被称为默认拷贝构造函数。拷贝构造函数可以设为私有。当我们将拷贝构造函数设为私有时，就无法复制该类的对象了。

### Source Code:

```cpp
#include<iostream>
using namespace std;
class test
{
private:
int a;
public:
test(int a1)
{
a = a1;
}
test(const test &c2)
{
a = c2.a;
}
int getB()
{
return a;
}
};

int main()
{
    test c1(6); // Normal constructor is called here
    test c2 = c1; // Copy constructor is called here
    cout << "c1.a = " << c1.getB();
    cout << "\nc2.a = " << c2.getB();
    return 0;
}
```

### Output:

c1.a = 6
c2.a = 6

## 数据隐藏

数据隐藏是面向对象编程中开发的一种用于隐藏对象内部信息（例如数据成员）的机制。数据隐藏确保对类成员的受限访问，并维护对象的完整性。在本文中，我们将了解信息隐藏在 C++ 中的工作原理。

- 封装
- 抽象
- 数据隐藏

封装、抽象和数据隐藏彼此密切相关。当我们讨论任何 C++ 程序时，它由两个主要组件组成：

- 程序说明
- 程序信息

### 封装

封装将数据和功能绑定在一起，使两者免受外部干扰。信息封装导致了信息隐藏。

### Source Code:

```cpp
#include<iostream>
using namespace std;
class Encap
{
private:
// data hidden from outside world
int number;
public:
// function to set value of
// variable a
void set(int x)
{
number = x;
}
// function to return value of
// variable a
int get()
{
return number;
}
};
// main function

int main()
{
    Encap object;
    object.set(3);
    cout<<object.get();
    return 0;
}
```

### Output:

3

### 抽象

数据抽象是一种向客户端隐藏实现并暴露接口的机制。

### Source Code:

```cpp
#include <iostream>
using namespace std;
class Abstraction
{
    private:
    int number1, number2;
    public:
    void set(int x, int y)
    {
        number1 = x;
        number2 = y;
    }
    void display()
    {
        cout<<"number1 = "<<number1 << endl;
        cout<<"number2 = " << number2 << endl;
    }
};

int main()
{
    Abstraction obj;
    obj.set(20, 50);
    obj.display();
    return 0;
}
```

Output:
number1 = 20
number2 = 50

### 数据隐藏

数据隐藏是将信息和功能合并为一个单元的过程。信息隐藏背后的理念是将信息封装在类内部，防止从类外部直接访问。它帮助软件工程师创建具有独特数据索引和功能的类，避免其他程序类的额外渗透。

说到数据隐藏和信息封装，信息隐藏隐藏类数据成员，而信息封装隐藏类数据成员和私有方法。

目前，你还需要知道访问说明符来理解信息隐藏。private、public 和 protected 是类中可用的三种安全/访问说明符。通常，类内部的信息是私有的，而功能是公有的。信息被隐藏，以便防止意外控制。

私有成员/方法只能由定义为类组成部分的方法访问。信息通常被定义为私有，以防止来自不同类的直接外部访问。私有成员可以由类的成员访问。

公有成员/方法可以从程序中的任何位置访问。类方法通常是公开的，用于控制类中存在的信息。一般来说，信息不应公开声明。公有成员可以由类的成员和对象访问。

保护成员在类内部是私有的，并在派生类中可用于私有访问。

### Source Code:

```cpp
#include<iostream>
using namespace std;
class Base{
int number; //by default private
public:
void read();
void print();
};
void Base :: read(){
cout<<"Enter value"<<endl;
cin>>number;
}
void Base :: print() {
    cout<<"Value is "<<number<<endl;
}
int main() {
    Base object;
    object.read();
    object.print();
    return 0;
}
```

### Output:

Enter value 5
Value is 5

## 在 C++ 中，如何实现构造函数和析构函数？

如果你询问当前编程世界，C++ 毫无疑问可以是主要编程语言之一。其众多原因之一是它提供的特性。本文将讨论其中一种元素，即 C++ 中的构造函数和析构函数。

- 构造函数
- 默认构造函数
- 参数化构造函数
- 拷贝构造函数
- 析构函数
- 虚析构函数

### C++ 中的构造函数和析构函数

### 构造函数

构造函数是类的一种成员函数。它主要用于初始化类的对象。它与类名相同。当创建对象时，会自动调用该函数。它是类的一种特殊成员函数。

构造函数与其他成员函数的区别：

- 构造函数与类名相同。
- 创建类对象时会调用构造函数。
- 构造函数没有返回类型。
- 当未指定构造函数时，编译器会生成一个不执行任何操作的默认构造函数。
- 有三种构造函数：
  - 默认构造函数
  - 参数化构造函数
  - 拷贝构造函数

构造函数也可以定义在类的私有部分中。

### 默认构造函数

默认构造函数是一种不接受任何参数且没有参数的构造函数。

### Source Code:

```cpp
#include <iostream>
using namespace std;
class test {
public:
int y, z;
test()
{
y = 8;
z = 11;
}
};
int main()
{
test a;
cout <<"the sum is: "<< a.y+a.z;
return 1;
}
```

### Output:

19

### 参数化构造函数

可以将参数传递给构造函数。这样做是为了使用这些传递的参数来初始化值。这种构造函数称为参数化构造函数。

构造函数定义如下：

```
test(int x2)
{
x = x2;
}
```

构造函数会接收一个参数。当在主函数中创建对象时，如下所示传递值。

```
test c(20);
```

在主函数中，我们创建 test 类的一个对象并传递变量的值。

### Source Code:

```cpp
#include <iostream>
using namespace std;
class test {
public:
int a;
test(int a1)
{
a = a1;
}
int getB()
{
return a;
}
};
int main()
{
test c(20);
cout << "b.a = " << c.getB();
return 0;
}
```

### Output:

b.a = 20

### 拷贝构造函数

拷贝构造函数是一种构造函数，它利用同一类的另一个对象来初始化一个类的对象。

### Source Code:

```cpp
#include<iostream>
using namespace std;
class test
{
private:
int a;
public:
test(int a1)
{
a = a1;
}
test(const test &c2)
{
a = c2.a;
}
int getB()
{
return a;
}
};
int main()
{
test c1(5); // Normal constructor is called here
test c2 = c1; // Copy constructor is called here
cout << "c1.a = " << c1.getB();
cout << "\nc2.a = " << c2.getB();
```
