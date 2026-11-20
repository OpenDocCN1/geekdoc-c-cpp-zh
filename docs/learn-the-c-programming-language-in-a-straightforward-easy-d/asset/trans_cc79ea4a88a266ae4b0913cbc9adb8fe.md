

编写一个程序，定义一个名为 MyClass 的类，其中包含一个名为 printmessage() 的成员函数。在类内部定义 printmessage() 成员函数，并使其输出 "Hello World" 字符串。创建该类的一个实例，并使用该对象调用类成员函数。

```cpp
#include <iostream>
class MyClass
{
public:
    void printmessage()
    {
        std::cout << "Hello World.";
    }
};
int main()
{
    MyClass o;
    o.printmessage();
}
```

### 24.4 带数据和函数成员的类

编写一个程序，定义一个名为 MyClass 的类，其中包含一个名为 printmessage() 的成员函数。在类外部定义 printmessage() 成员函数，并使其输出 "Hello World." 字符串。创建该类的一个实例，并使用该对象调用成员函数。

```cpp
#include <iostream>
class MyClass
{
public:
    void printmessage();
};
void MyClass::printmessage()
{
    std::cout << "Hello World.";
}

int main()
{
    MyClass o;
    o.printmessage();
}
```

### 24.5 类访问说明符

编写一个程序，定义一个名为 MyClass 的类，包含一个类型为 int 的名为 x 的私有数据成员和两个成员函数。第一个成员函数名为 setx(int myvalue)，将把 x 的值设置为其参数 myvalue。第二个成员函数名为 getx()，类型为 int 并返回 x 的值。创建该类的一个实例，并使用该对象访问这两个成员函数。

```cpp
#include <iostream>

class MyClass
{
private:
    int x;

public:
    void setx(int myvalue)
    {
        x = myvalue;
    }
```

## 第 24 章 练习

```cpp
int getx()
{
    return x;
}
};
int main()
{
    MyClass o;
    o.setx(123);
    std::cout << " The value of x is: " << o.getx();
}
```

### 24.6 用户定义的默认构造函数和析构函数

编写一个程序，定义一个名为 MyClass 的类，包含用户定义的默认构造函数和用户定义的析构函数。在类外部定义构造函数和析构函数。这两个成员函数将在标准输出上输出可自由选择的文本。在 main 函数中创建一个类的对象。

```cpp
#include <iostream>

class MyClass
{
public:
    MyClass();
    ~MyClass();
};

MyClass::MyClass()
{
    std::cout << "Constructor invoked." << '\n';
}

MyClass::~MyClass()
{
    std::cout << "Destructor invoked." << '\n';
}

int main()
{
    MyClass o;
}
```

### 24.7 构造函数初始化列表

编写一个程序，定义一个名为 MyClass 的类，该类有两个类型为 int 和 double 的私有数据成员。在类外部，定义一个接受两个参数的用户提供的构造函数。构造函数使用初始化列表用参数初始化两个数据成员。在类外部，定义一个名为 printdata() 的函数，用于打印两个数据成员的值。

```cpp
#include <iostream>
class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd);
    void printdata();
};

MyClass::MyClass(int xx, double dd)
    : x{ xx }, d{ dd }
{
}

void MyClass::printdata()
{
    std::cout << " The value of x: " << x << ", the value of d: "
        << d << '\n';
}

int main()
{
    MyClass o{ 123, 456.789 };
    o.printdata();
}
```

### 24.8 用户定义的拷贝构造函数

编写一个程序，定义一个名为 MyClass 的类，包含任意数据字段。编写一个带参数的用户定义构造函数来初始化数据成员。编写一个用户定义的拷贝构造函数来复制所有成员。创建一个名为 o1 的类对象并用值初始化它。创建另一个名为 o2 的类对象并用对象 o1 初始化它。打印两个对象的数据。

```cpp
#include <iostream>

class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd); // user-provided constructor
    MyClass(const MyClass& rhs); // user-defined copy constructor
    void printdata();
};

MyClass::MyClass(int xx, double dd)
: x{ xx }, d{ dd }
{
}

MyClass::MyClass(const MyClass& rhs)
: x{ rhs.x }, d{ rhs.d }
{
}

void MyClass::printdata()
{
    std::cout << "X is: " << x << ", d is: " << d << '\n';
}

int main()
{
    MyClass o1{ 123, 456.789 }; // invokes a user-provided constructor
    MyClass o2 = o1; // invokes a user-defined copy constructor
    o1.printdata();
    o2.printdata();
}
```

### 24.9 用户定义的移动构造函数

编写一个程序，定义一个包含两个数据成员的类，一个用户提供的构造函数，一个用户提供的移动构造函数，以及一个打印数据的成员函数。在主程序中调用移动构造函数。打印移动目标对象的数据字段。

```cpp
#include <iostream>
#include <string>

class MyClass
{
private:
    double d;
    std::string s;

public:
    MyClass(double dd, std::string ss) // user-provided constructor
        : d{ dd }, s{ ss }
    {
    }
```

## 第 24 章 练习

```cpp
MyClass(MyClass&& otherobject) // user-defined move constructor
    :
        d{ std::move(otherobject.d) }, s{ std::move(otherobject.s) }
    {
        std::cout << "Move constructor invoked." << '\n';
    }

    void printdata()
    {
        std::cout << "The value of double is: " << d << ", the value of string is: " << s << '\n';
    }
};

int main()
{
    MyClass o1{ 3.14, "This was in object 1" };
    MyClass o2 = std::move(o1); // invokes the move constructor
    o2.printdata();
}
```

### 24.10 重载算术运算符

编写一个程序，通过复合算术运算符 -= 重载算术运算符 -。打印结果对象成员字段的值。

```cpp
#include <iostream>
class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd)
        : x{ xx }, d{ dd }
    {
    }

    void printvalues()
    {
        std::cout << "The values of x is: " << x << ", the value of d is: "
            << d << '\n';
    }

    MyClass& operator-=(const MyClass& rhs)
    {
        this->x -= rhs.x;
        this->d -= rhs.d;
        return *this;
    }

    friend MyClass operator-(MyClass lhs, const MyClass& rhs)
    {
        lhs -= rhs;
        return lhs;
    }
};

int main()
{
    MyClass myobject{ 3, 3.0 };
    MyClass mysecondobject{ 1, 1.0 };
    MyClass myresult = myobject - mysecondobject;
    myresult.printvalues();
}
```

## 第 25 章

### 类 – 继承和多态

在本章中，我们将讨论面向对象编程的一些基本构建块，例如继承和多态。

### 25.1 继承

我们可以从现有类构建一个类。据说一个类可以从现有类派生。这被称为继承，是面向对象编程（OOP）的支柱之一。要从现有类派生一个类，我们编写：

```cpp
class MyDerivedClass : public MyBaseClass {};
```

一个简单的示例是：

```cpp
class MyBaseClass
{
};
class MyDerivedClass : public MyBaseClass
{
};
int main()
{
}
```

在此示例中，MyDerivedClass 继承 MyBaseClass。

让我们先理清术语。据说 MyDerivedClass 从 MyBaseClass 派生，或者 MyBaseClass 是 MyDerivedClass 的基类。还据说 MyDerivedClass 是 MyBaseClass。它们都意味着同一件事。

现在两个类之间存在某种关系。这种关系可以通过不同的命名约定来表达，但最重要的是继承。

继承。派生类和派生类的对象可以访问基类的公共成员：

```cpp
class MyBaseClass
{
public:
    char c;
    int x;
};
class MyDerivedClass : public MyBaseClass
{
// c and x also accessible here
};
int main()
{
    MyDerivedClass o;
    o.c = 'a';
    o.x = 123;
}
```

以下示例引入了名为 protected: 的新访问说明符。派生类本身可以访问基类的受保护成员。protected 访问说明符允许访问基类和派生类，但不允许访问对象：

```cpp
class MyBaseClass
{
protected:
    char c;
    int x;
};
```

```cpp
class MyDerivedClass : public MyBaseClass
{
// c and x also accessible here
};
int main()

