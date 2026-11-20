
笔误，但实际上，它是一个重载函数调用运算符 () 的函数。请注意，您将 operator() 函数声明为 const，因为它不修改类的数据成员。

使用 operator() 运算符函数后，运算符的右操作数将由函数参数定义。左操作数将由指针 this 隐式定义。因此，如果您有以下 if 语句：

```
if (box1 > box2)
    cout << endl << "box1 is greater than box2";
```

那么 if 中括号内的表达式将调用我们的运算符函数，并等效于以下函数调用：

```
box1.operator>(box2);
```

表达式中的 CBox 对象与运算符函数参数之间的对应关系如图 8-3 所示。

![](img/285328c3dc38864544b261ce1963585c_489_0.png)

### 图 8-3

让我们来看看 operator>() 函数的代码是如何工作的：

```
// Operator function for 'greater than' which
// compares volumes of CBox objects.
bool CBox::operator>(const CBox& aBox) const
{
    return this->Volume() > aBox.Volume();
}
```

您使用函数的引用参数是为了避免在调用函数时进行不必要的复制。由于该函数不会更改其调用对象，您可以将其声明为 const。如果不这样做，您将根本无法使用运算符来比较 CBox 类型的 const 对象。

返回表达式使用成员函数 Volume() 计算 this 指针指向的 CBox 对象的体积，并使用基本运算符 > 将结果与对象 aBox 的体积进行比较。基本运算符返回 int 类型（而非 bool 类型）的值，因此，如果 this 指针指向的 CBox 对象的体积大于作为引用参数传递的对象 aBox 的体积，则返回 1，否则返回 0。比较结果将自动转换为运算符函数的返回类型，即类型 bool。

## 尝试一下：运算符重载

您可以通过示例来练习 operator>() 函数：

![](img/285328c3dc38864544b261ce1963585c_490_0.png)

```
// Ex8_03.cpp
// Exercising the overloaded 'greater than' operator
#include <iostream> // For stream I/O
using std::cout;
using std::endl;

class CBox
// Class definition at global scope
{
public:
    // Constructor definition
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
        m_Length(lv), m_Width(wv), m_Height(hv)
    {
        cout << endl << "Constructor called.";
    }

    // Function to calculate the volume of a box
    double Volume() const
    {
        return m_Length*m_Width*m_Height;
    }

    bool operator>(const CBox& aBox) const; // Overloaded 'greater than'

    // Destructor definition
    ~CBox()
    {
        cout << "Destructor called." << endl;
    }

private:
    double m_Length; // Length of a box in inches
    double m_Width; // Width of a box in inches
    double m_Height; // Height of a box in inches
};

// Operator function for 'greater than' that
// compares volumes of CBox objects.
bool CBox::operator>(const CBox& aBox) const
{
    return this->Volume() > aBox.Volume();
}

int main()
{
    CBox smallBox(4.0, 2.0, 1.0);
    CBox mediumBox(10.0, 4.0, 2.0);
    CBox bigBox(30.0, 20.0, 40.0);

    if(mediumBox > smallBox)
        cout << endl << "mediumBox is bigger than smallBox";

    if(mediumBox > bigBox)
        cout << endl << "mediumBox is bigger than bigBox";
    else cout << endl << "mediumBox is not bigger than bigBox";
    cout << endl;
    return 0;
}
```

## 工作原理

`operator>()` 运算符函数的原型出现在类的 public 部分中。由于函数定义在类定义之外，它不会默认内联。这相当随意。您也完全可以将定义放在类定义中原型的位置。在这种情况下，您不需要在函数名前加上 `CBox::` 限定符。如您所记得，在类定义之外定义成员函数时需要这样做，因为这会告诉编译器该函数是 `CBox` 类的成员。

函数 `main()` 中有两个使用运算符 `>` 与类成员一起使用的 `if` 语句。这些语句会自动调用重载的运算符函数。如果您想对此得到确认，可以向运算符函数中添加一个输出语句。本示例的输出如下：

```
Constructor called.
Constructor called.
Constructor called.
mediumBox is bigger than smallBox
mediumBox is not bigger than bigBox
Destructor called.
Destructor called.
Destructor called.
```

输出表明 `if` 语句与我们的运算符函数配合良好，因此能够直接使用 `CBox` 对象来表达 `CBox` 问题的解决方案，开始成为一个现实的选择。

## 为比较运算符实现完整支持

使用当前版本的运算符函数 `operator>()`，仍有许多事情无法完成。使用 `CBox` 对象来指定问题解决方案可能会涉及以下类似语句：

```
if(aBox > 20.0)
// Do something...
```

我们的函数无法处理这种情况。如果您尝试使用比较 CBox 对象与数值的表达式，将收到错误消息。要支持此功能，您需要编写 operator>() 函数的另一个版本作为重载函数。

您可以非常轻松地支持您刚才看到的那种表达式。类中成员函数的声明如下：

```
// Compare a CBox object with a constant
bool operator>(const double& value) const;
```

这将出现在类定义中，而 > 运算符的右操作数在此对应于函数参数。作为左操作数的 CBox 对象将作为隐式指针 this 传递。

此重载运算符的实现也很简单。函数体中只有一条语句：

```
// Function to compare a CBox object with a constant
bool CBox::operator>(const double& value) const
{
    return this->Volume() > value;
}
```

这难道还不够简单吗？但是，您在将 > 运算符与 CBox 对象一起使用时仍然存在一个问题。您可能确实希望编写如下语句：

```
if(20.0 > aBox)
    // do something...
```

您可能认为，可以通过实现接受 double 类型右参数的 operator<() 运算符函数，并重写上述语句以使用它来完成，这确实是正确的。事实上，实现 < 运算符很可能是比较 CBox 对象的要求，但对对象类型的支持实施不应人为限制在表达式中使用对象的方式。对象的使用应尽可能自然。问题是如何实现。

成员运算符函数始终将左参数作为指针 this 提供。在此情况下，左参数的类型为 double，因此您无法将其实现为成员函数。这就只剩下两种选择：普通函数或友元函数。由于您不需要访问类的私有成员，因此不需要将其设为友元函数，所以您可以将左操作数为 double 类型的重载 > 运算符实现为普通函数。原型应如下：

```
bool operator>(const double& value, const CBox& aBox);
```

当然，这放在类定义之外，因为该函数不是 CBox 类的成员。实现如下：

```
// Function comparing a constant with a CBox object
bool operator>(const double& value, const CBox& aBox)
{
    return value > aBox.Volume();
}
```

如您已经看到，普通函数（友元函数也是如此）通过直接成员选择运算符和对象名称来访问对象的成员。当然，普通函数只能访问公有成员。成员函数 Volume() 是公有的，因此在此使用它没有问题。

如果类没有公有函数 Volume()，您可以将运算符函数声明为能够直接访问私有数据成员的友元函数，或者提供一组成员函数来返回私有数据成员的值，并在普通函数中使用这些函数来实现比较。

## 尝试一下：> 运算符的完整重载

我们可以将所有这些整合到一个示例中，以展示其工作原理：

```
// Ex8_04.cpp
// Implementing a complete overloaded 'greater than' operator
#include <iostream> // For stream I/O
using std::cout;
using std::endl;

class CBox // Class definition at global scope
{
public:
    // Constructor definition
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
        m_Length(lv), m_Width(wv), m_Height(hv)
    {
        cout << endl << "Constructor called.";
    }

    // Function to calculate the volume of a box
    double Volume() const
    {
        return m_Length*m_Width*m_Height;
    }

    // Operator function for 'greater than' that
    // compares volumes of CBox objects.
    bool operator>(const CBox& aBox) const
    {
        return this->Volume() > aBox.Volume();
    }

    // Function to compare a CBox object with a constant
    bool operator>(const double& value) const
    {
        return this->Volume() > value;
    }
