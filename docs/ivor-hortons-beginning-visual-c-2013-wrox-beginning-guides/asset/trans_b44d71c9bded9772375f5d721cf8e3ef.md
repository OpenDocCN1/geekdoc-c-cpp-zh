

CBox thatBox {4.0, 2.0, 10.0};
if(mediumBox < smallBox)
    cout << "mediumBox is smaller than smallBox" << endl;
if(mediumBox < bigBox)
    cout << "mediumBox is smaller than bigBox" << endl;
else
    cout << "mediumBox is not smaller than bigBox" << endl;
if(thatBox == mediumBox)
    cout << "thatBox is equal to mediumBox" << endl;
else
    cout << "thatBox is not equal to mediumBox" << endl;
return 0;
}

## 它是如何工作的

operator<() 函数的原型位于类的 public 部分。此处将定义放在类外部的唯一原因是为了演示这种可能性。你完全可以将定义放在类内部，就像 operator=() 函数一样。那样的话，你就不需要用 CBox 来限定函数名了。

main() 函数中有两个使用 < 运算符和 CBox 对象的 if 语句。这些语句会自动调用重载的运算符函数。如果你想确认这一点，可以在运算符函数中添加一个输出语句。还有一个使用 == 运算符的语句。本示例的输出如下：

```
Constructor called.
Constructor called.
Constructor called.
Constructor called.
mediumBox is smaller than bigBox
thatBox is equal to mediumBox
Destructor called.
Destructor called.
Destructor called.
Destructor called.
```

输出表明，if 语句与我们的运算符函数配合良好，运算符重载对 const 和非 const 对象均有效。能够直接用 CBox 对象来表达 CBox 问题的解决方案，开始变得切实可行。

## 实现对比较运算符的完整支持

使用当前版本的 operator<()，有很多事情你做不到。如果用 CBox 对象来指定问题的解决方案，可能会涉及这样的语句：

```
if(aBox < 20.0)
// Do something...
```

我们的类无法处理这种情况。如果你使用比较 CBox 对象与数值的表达式，它将无法编译。要支持这种功能，你需要编写另一个版本的 operator<() 函数。

你可以轻松支持刚才看到的那种表达式。类内成员函数的定义如下：

```
// Function to compare a CBox object with a constant
bool CBox::operator<(const double value) const
{
   return this->volume() < value;
}
```

< 运算符的右操作数对应于函数参数。作为左操作数的 CBox 对象将作为隐式指针 this 传递。这难道不很简单吗？但是，你使用 < 运算符和 CBox 对象时仍然有一个问题。你可能希望这样写：

```
if(20.0 < aBox)
   // do something...
```

你可能会争辩说，可以通过实现接受 double 类型右参数的 operator>() 运算符函数，并重写前面的语句来使用它，这是对的。确实，实现 > 运算符很可能是比较 CBox 对象的要求之一，但对某个类型的运算符实现不应人为限制你在表达式中使用它的方式。运算符的使用应尽可能自然。问题在于如何实现。

成员运算符函数始终将左参数作为指针 this 提供。在此例中，左参数是 double 类型，因此你无法将其实现为成员函数。这就只剩下两种选择：普通函数或友元函数。你不需要访问类的私有成员，因此不需要将其设为友元函数。你可以将左操作数为 double 类型的重载 < 运算符实现为普通函数，如下所示：

```
// Function comparing a constant with a CBox object
inline bool operator<(const double value, const CBox& aBox)
{
   return value < aBox.volume();
}
```

如你所见，普通函数（友元函数也是如此）通过直接成员选择运算符和对象名来访问对象的公共成员。volume() 成员是公共的，因此在此处使用它没有问题。

如果类没有公共的 volume() 函数，你可以将运算符函数声明为友元函数，以便直接访问私有数据成员；或者，你可以提供一组成员函数来返回私有数据成员的值，并使用这些函数来实现比较。

你还有很长的路要走。你仍然需要 >、>=、<= 和 != 运算符。你可以继续自己实现所有这些运算符。但是，标准库可以帮你省去这个麻烦。utility 头文件为运算符函数定义了一组模板，如下所示：

```
template<class T> bool operator==(const T& x, const T& y); // Requires ==
template<class T> bool operator!=(const T& x, const T& y); // Requires <
template<class T> bool operator<(const T& x, const T& y); // Requires <
template<class T> bool operator>(const T& x, const T& y); // Requires <
```

这些模板为任何类创建比较运算符函数。注释表明，你必须实现 operator<() 和 operator==()，这些模板才能与类一起使用。

这些模板定义在 `std::rel_ops` 命名空间中，因此你可以使用以下 using 指令，在源文件中无需限定即可使用模板函数名：

```
using namespace std::rel_ops;
```

这样一来，你就可以免费获得类中的四个额外运算符函数。让我们试一下。

## 试一试：比较运算符的完整重载

我们可以将所有这些整合到一个示例中，以展示其工作原理：

```
// Ex8_04.cpp
// Implementing the comparison operators
#include <iostream>     // For stream I/O
#include <utility>
using std::cout;
using std::endl;

using namespace std::rel_ops;   // For operator overload templates

class CBox                                      // Class definition at global scope
{
public:
    // Constructor definition
    explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
                                m_Length {lv}, m_Width {wv}, m_Height {hv}
    {
        cout << "Constructor called." << endl;
    }
    // Function to calculate the volume of a box
    double volume() const
    {
        return m_Length*m_Width*m_Height;
    }

    // Operator function for 'less than' that
    // compares volumes of CBox objects.
    bool operator<(const CBox& aBox) const
    {
        return this->volume() < aBox.volume();
    }
    // 'Less than' operator function to compare a CBox object volume with a constant
    bool operator<(const double value) const
    {
        return this->volume() < value;
    }
    // 'Greater than' function to compare a CBox object volume with a constant
    bool operator>(const double value) const
    {
        return this->volume() > value;
    }

    // Overloaded equality operator
    bool operator==(const CBox& aBox) const
    {
        return this->volume() == aBox.volume();
    }

    // Destructor definition
    ~CBox()
    {
      cout << "Destructor called." << endl;
    }

private:
  double m_Length;          // Length of a box in inches
  double m_Width;           // Width of a box in inches
  double m_Height;          // Height of a box in inches
};
```

```
// Function comparing a constant with a CBox object
inline bool operator<(const double value, const CBox& aBox)
{
  return value < aBox.volume();
}
```

```
int main()
{
  CBox smallBox (4.0, 2.0, 1.0);
  CBox mediumBox (10.0, 4.0, 2.0);
  CBox otherBox (2.0, 1.0, 4.0);

  if (mediumBox == smallBox)
  cout << "mediumBox is equal to smallBox" << endl;

  if (mediumBox > smallBox)
  cout << "mediumBox is bigger than smallBox" << endl;
  else
  cout << "mediumBox is not bigger than smallBox" << endl;

  if (otherBox > smallBox)
  cout << "otherBox is greater than or equal to smallBox" << endl;
  else
  cout << "otherBox is smaller than smallBox" << endl;

  if (otherBox >= mediumBox)
  cout << "otherBox is greater than or equal to mediumBox" << endl;
  else
  cout << "otherBox is smaller than mediumBox" << endl;

  if (mediumBox > 50.0)
  cout << "mediumBox capacity is more than 50" << endl;
  else
  cout << "mediumBox capacity is not more than 50" << endl;

  if (10.0 < smallBox)
  cout << "smallBox capacity is more than 10" << endl;
  else
  cout << "smallBox capacity is not more than 10" << endl;

  return 0;
}
```

## 它是如何工作的

请注意普通函数版本的 operator<() 定义的位置。它必须位于类定义之后，因为它引用了 CBox 对象。如果你将其放在类定义之前，示例将无法编译，因为在那个点上 CBox 类型尚未定义。

