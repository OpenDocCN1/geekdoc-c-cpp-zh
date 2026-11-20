
- 24. 考虑以下类定义：

```cpp
class first
{
public:
    void setX();
    void print() const;
protected:
    int y;
private:
    void setY(int a);
    int x;
};
```

假设类 second 使用以下语句从类 first 派生：

```cpp
class second: private first
```

确定类 first 的哪些成员在类 second 中是私有、保护和公有。 (8)

- 25. 假设练习 24 的声明。假设类 third 使用以下语句从类 first 派生：

```cpp
class third: protected first
```

确定类 first 的哪些成员在类 third 中是私有、保护和公有。 (8)

- 26. 假设练习 24 的声明。假设类 fourth 使用以下语句从类 first 派生：

```cpp
class fourth: public first
```

确定类 first 的哪些成员在类 fourth 中是私有、保护和公有。 (8)

- 27. 假设练习 24 的声明。假设类 fifth 使用以下语句从类 first 派生：

```cpp
class fifth: first
```

确定类 first 的哪些成员在类 fifth 中是私有、保护和公有。 (8)

- 28. 以下代码有什么问题？ (8)

```cpp
class classA
{
protected:
    void setX(int a);        //Line 1
    //PostCondition: x = a;  //Line 2
private:
    int x;                   //Line 4
};
```

```cpp
int main()
{
    classA aObject;       //Line 5
    aObject.setX(4);      //Line 6
    return 0;             //Line 7
}
```

- 29. 考虑以下代码：(3, 8)

```cpp
class one
{
public:
    void print() const;
    //Output the values of x and y
protected:
    void setData(int u, int v);
    //Postcondition: x = u; y = v;
private:
    int x;
    int y;
};
```

```cpp
class two: public one
{
public:
    void setData(int a, int b, int c);
    //Postcondition: x = a; y = b; z = c;
    void print() const;
    //Output the values of x, y, and z
private:
    int z;
};
```

  - a. 编写类 two 的函数 setData 的定义。
  - b. 编写类 two 的函数 print 的定义。

- 30. 以下 C++ 程序的输出是什么？ (1, 2, 3, 4, 8)

```cpp
#include <iostream>
#include <string>
using namespace std;
class baseClass
{
public:
    void print() const;
    baseClass(string s = "", int a = 0);
    //Postcondition: str = s; x = a;

protected:
    int x;

private:
    string str;
};
```

```cpp
class derivedClass: public baseClass
{
public:
    void print() const;

    derivedClass(string s = "", int a = 0, int b = 0);
    //Postcondition: str = s; x = a; y = b;

private:
    int y;
};
```

```cpp
int main()
{
    baseClass baseObject("This is the base class", 2);
    derivedClass derivedObject("DDDDDDD", 3, 7);

    baseObject.print();
    derivedObject.print();

    return 0;
}
```

```cpp
void baseClass::print() const
{
    cout << x << " " << str << endl;
}
```

```cpp
baseClass::baseClass(string s, int a)
{
    str = s;
    x = a;
}
```

```cpp
void derivedClass::print() const
{
    cout << "Derived class: " << y << endl;
    baseClass::print();
}
```

```cpp
derivedClass::derivedClass(string s, int a, int b)
: baseClass("Hello Base", a + b)
{
    y = b;
}
```

## 编程练习

- 1. 在第 10 章中，`class clockType` 旨在在程序中实现一天中的时间。某些应用程序，除了小时、分钟和秒之外，可能要求你存储时区。通过添加一个成员变量来存储时区，从 `class clockType` 派生 `class extClockType`。添加必要的成员函数和构造函数以使类功能完善。此外，编写成员函数和构造函数的定义。最后，编写一个测试程序来测试你的类。

- 2. 在本章中，`class dateType` 旨在在程序中实现日期，但成员函数 `setDate` 和构造函数在将日期存储到成员变量之前不检查日期是否有效。重写函数 `setDate` 和构造函数的定义，以便在将日期存储到成员变量之前检查月、日和年的值。添加一个成员函数 `isLeapYear` 来检查年份是否为闰年。此外，编写一个测试程序来测试你的类。

- 3. 第 10 章定义了 `class circleType` 以实现圆的基本属性。（向此类添加函数 `print` 以输出圆的半径、面积和周长。）现在每个类都有一个底和高，其中底是一个圆。设计一个 `class cylinderType`，它可以捕获圆柱体的属性并对圆柱体执行常规操作。从第 10 章设计的 `class circleType` 派生此类。可以对圆柱体执行的一些操作如下：计算并打印体积，计算并打印表面积，设置高度，设置底面半径，设置底面圆心。此外，编写一个程序来测试圆柱体的各种操作。

- 4. Amanda 和 Tyler 开了一家专门运输液体（如牛奶、果汁和水）的业务，使用圆柱形容器。运费取决于容器中液体的量。（为简单起见，你可以假设容器装满。）他们还提供以合理价格涂刷容器外部的选项。编写一个程序，执行以下操作：

  - a. 提示用户输入容器的尺寸（英尺）（底面半径和高度）。

  - b. 提示用户输入每升的运费。

  - c. 提示用户输入每平方英尺的油漆费。（假设包括顶部和底部在内的整个容器都需要涂漆。）

  - d. 分别输出运费和涂漆费。

  你的程序必须使用 `class cylinderType`（在编程练习 3 中设计）来存储容器的底面半径和高度。（注意 1 立方英尺 = 28.32 升，或 1 升 = 0.353146667 立方英尺。）

- 5. 使用类，设计一个在线地址簿，以跟踪家庭成员、密友和某些业务伙伴的姓名、地址、电话号码和出生日期。你的程序应能处理最多 500 个条目。

  - a. 定义一个类 addressType，它可以存储街道地址、城市、州和邮政编码。使用适当的函数来打印和存储地址。此外，使用构造函数自动初始化成员变量。

  - b. 定义一个类 extPersonType，使用类 personType（如第 10 章示例 10-10 中定义）、类 dateType（如本章编程练习 2 中设计）和类 addressType。向此类添加一个成员变量，以将人员分类为家庭成员、朋友或业务伙伴。此外，添加一个成员变量来存储电话号码。添加（或覆盖）函数以打印和存储适当的信息。使用构造函数自动初始化成员变量。

  - c. 定义类 addressBookType，使用先前定义的类。addressBookType 类型的对象应能处理最多 500 个条目。程序应执行以下操作：

    - i. 从磁盘将数据加载到地址簿中。
    - ii. 按姓氏对地址簿进行排序。
    - iii. 按姓氏搜索人员。
    - iv. 打印给定人员的地址、电话号码和出生日期（如果存在）。
    - v. 打印生日在给定月份的人员姓名。
    - vi. 打印两个姓氏之间的所有人员姓名。
    - vii. 根据用户请求，打印所有家庭成员、朋友或业务伙伴的姓名。

- 6. 在编程练习 2 中，类 dateType 已设计和实现以跟踪日期，但其操作非常有限。重新定义类 dateType，以便它可以对日期执行以下操作，除已定义的操作之外：

  - a. 设置月份。
  - b. 设置日期。
  - c. 设置年份。
  - d. 返回月份。
  - e. 返回日期。
  - f. 返回年份。
