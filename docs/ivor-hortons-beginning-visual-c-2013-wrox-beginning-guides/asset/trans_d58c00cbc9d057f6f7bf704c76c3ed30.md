

在定义派生类时，为基类指定访问说明——就好像派生类定义的第一行是这样的：

```
class CCandyBox : private CBox
```

为基类始终需要一个访问说明，它决定了继承成员在派生类中的状态。如果你省略了基类的访问说明，编译器会假定它是 private。如果你将 CandyBox.h 中 CCandyBox 类的定义更改为以下内容，

```
class CCandyBox : public CBox
{
public:
    char* m_Contents;

    explicit CCandyBox(const char* str = "Candy")    // Constructor
    {
        size_t length = strlen(str) + 1;
        m_Contents = new char[length];
        strcpy_s(m_Contents, length, str);
    }

    CCandyBox(const CCandyBox& box) = delete;
    CCandyBox& operator=(const CCandyBox& box) = delete;

    ~CCandyBox()    // Destructor
    { delete[] m_Contents; }
};
```

m_Length 成员在派生类中作为 public 继承，并在 main() 函数中可访问。当基类的访问说明符为 public 时，基类中原本指定为 public 的所有继承成员在派生类中具有相同的访问级别。

## 继承下的访问控制

需要更仔细地审视派生类中对继承成员的访问。让我们考虑一下基类中私有成员在派生类中的状态。

在前面的示例中，选择带有公有数据成员的 CBox 类版本，而非带有私有数据成员的更安全版本，是有充分理由的。虽然基类的私有数据成员也是派生类的成员，但在派生类中它们仍属于基类私有，因此在派生类中定义的函数成员无法访问它们。它们只能通过基类中非私有的函数成员在派生类中访问。你可以非常轻松地通过将 CBox 类的所有数据成员改为私有，并在派生类 CCandyBox 中添加一个 volume() 函数来演示这一点：

```
// Version of the classes that will not compile
#include <cstring>    // For strlen() and strcpy_s()

class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
        m_Length {lv}, m_Width {wv}, m_Height {hv} {}

private:
    double m_Length;
    double m_Width;
    double m_Height;
};

class CCandyBox : public CBox
{
public:
    char* m_Contents;

    // Function to calculate the volume of a CCandyBox object
    double volume() const    // Error - members not accessible
    { return m_Length*m_Width*m_Height; }

    // Rest of the code as before...
};
```

使用这些类的程序无法编译。CCandyBox 中的 volume() 函数试图访问基类的私有成员，这不合法，因此编译器会对每个实例报出错误 C2248。

### 试一试 访问基类的私有成员

但是，调用基类中的公有函数是合法的。如果你将 volume() 的定义从 CCandyBox 移到基类 CBox 的公有部分，不仅程序可以编译，而且还可以调用该函数来获取 CCandyBox 对象的体积。创建一个新的 Win32 项目 Ex9_02，Box.h 的内容如下：

```
// Box.h in Ex9_02
#pragma once

class CBox
{
public:
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
        m_Length {lv}, m_Width {wv}, m_Height{hv} {}

    // Function to calculate the volume of a CBox object
    double volume() const
    { return m_Length*m_Width*m_Height; }

private:
    double m_Length;
    double m_Width;
    double m_Height;
};
```

项目中的 CandyBox.h 头文件包含：

```
// Header file CandyBox.h in project Ex9_02
#pragma once
#include "Box.h"

#include <cstring>
// For strlen() and strcpy_s()

class CCandyBox : public CBox
{
public:
    char* m_Contents;

    explicit CCandyBox(const char* str = "Candy")    // Constructor
    {
        size_t length = (strlen(str) + 1);
        m_Contents = new char[length];
        strcpy_s(m_Contents, length, str);
    }

    CCandyBox(const CCandyBox& box) = delete;
    CCandyBox& operator=(const CCandyBox& box) = delete;

    ~CCandyBox()                                        // Destructor
    { delete[] m_Contents; }
};
```

项目中的 Ex9_02.cpp 文件包含：

```
// Ex9_02.cpp
// Using a function inherited from a base class
#include <iostream>    // For stream I/O
#include "CandyBox.h"    // For CBox and CCandyBox

int main()
{
    CBox myBox {4.0, 3.0, 2.0};    // Create CBox object
    CCandyBox myCandyBox;    // Create CCandyBox object
    CCandyBox myMintBox {"Wafer Thin Mints"};    // Create CCandyBox object

    std::cout << "myBox occupies " << sizeof myBox    // Show how much memory
              << " bytes" << std::endl;    // the objects require
              << "myCandyBox occupies " << sizeof myCandyBox
              << " bytes" << std::endl
              << "myMintBox occupies " << sizeof myMintBox
              << " bytes" << std::endl;
    std::cout << "myBox volume is " << myBox.volume()    // Get volume of a
              << " myMintBox volume is " << myMintBox.volume()    // CCandyBox object
              << std::endl;
    return 0;
}
```

该示例产生以下输出：

```
myBox occupies 24 bytes
myCandyBox occupies 32 bytes
myMintBox occupies 32 bytes
myMintBox volume is 1
```

### 工作原理

最后一行是有趣的额外输出。它显示了 volume() 函数生成的值，该函数现在位于基类的公有部分。在派生类中，它作用于从基类继承的派生类成员。它是派生类的一个完整成员，因此可以与派生类对象一起自由使用。

派生类对象的体积为 1，因为在创建 CCandyBox 对象时，首先调用了 CBox() 默认构造函数来创建对象的基类部分，这将默认 CBox 尺寸设置为 1。

## 派生类中的构造函数操作

虽然我说过基类构造函数不会在派生类中被继承，但它们仍然存在于基类中，并用于创建派生对象的基类部分。这是因为创建派生类对象的基类部分实际上是基类构造函数的职责，而不是派生类构造函数的职责。毕竟，你已经看到，基类的私有成员在派生类对象中不可访问，尽管它们被继承了，因此对这些成员的责任必须由基类构造函数承担。

在上一个示例中，默认情况下调用了默认基类构造函数来创建派生类对象的基类部分，但情况不一定非得如此。你可以从派生类构造函数中调用特定的基类构造函数。这样，你就可以使用非默认构造函数来初始化基类数据成员，或者，确实可以根据传递给派生类构造函数的数据选择调用特定的基类构造函数。

### 试一试 调用构造函数

你可以通过前一个示例的修改版本看到这一点。为了使类可用，你确实需要为派生类提供一个构造函数，以便你可以指定对象的尺寸。你可以在派生类中添加一个额外的构造函数来实现这一点，并显式调用基类构造函数来设置从基类继承的数据成员的值。

在 Ex9_03 项目中，Box.h 包含：

```
// Box.h in Ex9_03
#pragma once
#include <iostream>
class CBox
{
public:
    // Base class constructor
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
        m_Length(lv), m_Width(wv), m_Height(hv)
    {
        std::cout << "CBox constructor called" << std::endl;
    }
    //Function to calculate the volume of a CBox object
    double volume() const
    {
        return m_Length*m_Width*m_Height;
    }
private:
```

