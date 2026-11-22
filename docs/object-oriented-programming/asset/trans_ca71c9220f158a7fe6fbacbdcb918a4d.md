

在前面的代码片段中，请注意，虽然指针对于晚期绑定是必要的，但它们不足以实现它。这是因为，虽然基类指针可以用基类的派生类引用进行初始化，但基类指针始终调用基类的成员。清单 73 显示了使用基类指针的示例，该指针用派生类引用在 LateBinding.cpp 文件中初始化（您可以在 CD 的 code\chapter 2 文件夹中找到 LateBinding.cpp 文件）。

### 清单 73：使用派生类初始化基类指针

```
#include <iostream.h>

class A
{
public:
 void display()
 {
 cout << "Class A" << endl;
 }
};

class B: public A
{
public:
 void display()
 {
 cout << "Class B" << endl;
 }
};

class C: public A
{
public:
 void display()
 {
 cout << "Class C" << endl;
 }
};

int main()
{
 A *ptrObj;
 ptrObj = new B;
 ptrObj->display();
 ptrObj = new C;
 ptrObj->display();
 return 0;
}
```

输出：

Class A
Class A

在清单 73 中，编译器始终调用类 A 的成员函数，尽管 ptrObj 指向类 B 的对象。这是因为，在 ptrObj 指针声明时其内容未知，因此绑定在编译时进行。因此，仅使用基类指针不足以实现晚期绑定。

通过实现虚函数概念来确保晚期绑定。虚函数是在基类中声明为 virtual 并由派生类重新定义的函数。虚函数的声明始终由 virtual 关键字前置。函数被声明为 virtual 是因为其执行取决于上下文（即用于调用它的基类指针的内容），而在编译时这是未知的。

清单 74 显示了通过在 LateBinding_VirtualFunc.cpp 文件中声明虚函数来在类中实现晚期绑定（您可以在 CD 的 code/chapter 2 文件夹中找到 LateBinding_VirtualFunc.cpp 文件）：

### 清单 74：使用 virtual 函数实现晚期绑定

```
#include <iostream.h>

class A
{
public:
    virtual void display()
    {
        cout << "Class A" << endl;
    }
};

class B: public A
{
public:
    void display()
    {
        cout << "Class B" << endl;
    }
};

class C: public A
{
public:
    void display()
    {
        cout << "Class C" << endl;
    }
};

int main()
{
    A *ptrObj;
    PtrObj = new B;
    PtrObj->display();
    PtrObj = new C;
    PtrObj->display();
    return 0;
}
```

输出：
Class B
Class A

在清单 74 中，类 A 的 display() 成员函数是一个虚函数。当虚函数被继承时，其虚函数特性也被继承。函数的虚函数特性意味着该函数仅在概念上存在，并没有真实的存在。因此，虚函数是基类的一个成员函数，可能在派生类中被重新定义。此外，基类中的虚函数确保编译器调用相应派生类的重新定义的虚函数，即使您使用基类的指针或引用调用了该函数，只要该函数是在派生类对象上调用的。声明或继承虚函数的类称为多态类。

虚函数不能是全局或静态的，因为根据定义，虚函数是基类的成员函数，并依赖于特定对象来确定调用函数的哪个实现。您可以将虚函数声明为另一个类的友元。

请注意，当函数在基类中声明为 virtual 时，您可以直接使用 :: 运算符访问该函数。这是因为，:: 运算符抑制对派生类函数实现的调用，并调用在基类中定义的函数实现。

此外，如果您在派生类中未重写虚成员函数，则对该函数的调用将使用基类中定义的函数实现。清单 75 显示了如何通过使用 :: 运算符在 CallVirtualFuncBySRO.cpp 文件中调用基类的虚函数（您可以在 CD 的 code chapter 2 文件夹中找到 CallVirtualFuncBySRO.cpp 文件）。

### 清单 75：使用 :: 运算符调用基类的虚函数

```
#include <iostream.h>

class A
{
public:
virtual void display1()
{
cout << "Class A: Function display 1" << endl;
}
virtual void display2()
{
cout << "Class A: Function display 2" << endl;
}
};

class B: public A
{
public:
void display1()
{
cout << "Class B: Function display 1" << endl;
}
};

class C: public A
{
public:
void display1()
{
cout << "Class C: Function display 1" << endl;
}
void display2()
{
cout << "Class C: Function display 2" << endl;
}
};

int main()
{
A *ptrObj;
PtrObj = new B;
ptrObj->display1();
PtrObj->display2();
PtrObj = new C;
PtrObj->display1();
PtrObj->display2();
return 0;
}
```

输出：

```
Class B: Function display 1
Class A: Function display 2
Class C: Function display 1
Class A: Function display 2
```

在清单 75 中，类 A 有两个虚函数，display1() 和 display2()。虚函数 display1() 被派生类 B 和 C 重写，因为这两个类都有自己的 display1() 函数。但是，display2() 虚函数仅被派生类 C 重写。

现在，在 main() 函数中，创建了类 A 的 PtrObj 对象，该对象指向 B 类。PtrObj 对象调用类 B 的 display1() 函数和类 A 的 display2() 函数。这是因为类 B 没有自己的 display2() 函数定义。接下来，PtrObj 对象指向 C 类，然后它调用 C 类的 display1() 函数和 A 类的 display2() 函数，尽管 C 类有自己的 display2() 函数。这是因为指针对象通过使用 :: 运算符显式调用类 A 的 display2() 函数。

## 2.11 I/O 标志和格式化操作

在程序中，数据输入和输出是两个重要过程，分别用于接受输入详细信息并在处理这些详细信息后显示信息。输入和输出函数，例如 getchar()、putchar()、gets()、puts()、printf() 和 scanf() 定义在 stdio.h 头文件中，用于执行 I/O 操作。C++ 使用流来处理 I/O 操作。流用于维护来自文件、内存数组、键盘、控制台等的数据流。C++ 支持基于控制台的流处理和基于文件的流处理。流对象，例如 cin 和 cout 定义在 iostream.h 头文件中，并与基于控制台的输入和输出操作相关联。让我们讨论 I/O 函数，以向您提供有关 C++ 中如何实现 I/O 的基本知识。

以下代码片段展示了如何使用 getchar() 函数从用户处获取一个字符，并使用 putchar() 函数显示它：

```
char ch=getchar();
putchar(ch);
```

scanf() 和 printf() 函数用于程序中的基于控制台的 I/O 操作。scanf() 函数从键盘读取字符，并根据指定格式将其存储在变量中，这些格式称为格式说明符。scanf() 函数的语法如下：

```
scanf("%c%d", &ch, &i);
```

在上述语法中，从键盘接收的字符存储在变量 (ch, i) 中，对应于使用 & 运算符获得的变量地址。这些字符分别作为字符和整数值，根据指定格式 (%c 和 %d) 存储在 ch 和 i 变量中。表 19 列出了一些常用的格式说明符：

| 格式说明符 | 类型 |
| :--- | :--- |
| %d | int |
| %d | int（十进制） |
| %c | char |
| %f | float |
| %lf | double |
| %s | 字符串 |

printf() 函数根据指定格式将字符串或变量中存储的值打印到控制台屏幕。例如，我们可以用两种方式使用 printf() 函数显示字符串数据。第一种方法是在 printf() 函数中传递字符串数据，第二种方法是打印存储在 str 变量中的字符串数据。以下示例展示了 printf() 函数的用法：

```
printf("Test string"); // Example 1
printf("%s", &str); // Example 2
```

gets() 函数从键盘读取一个字符串。该函数仅在您从键盘按下 ENTER 键时才停止读取字符串。而 puts() 函数将字符串或变量中存储的值打印到控制台屏幕的下一行。以下代码片段展示了 gets() 和 puts() 函数的用法：

