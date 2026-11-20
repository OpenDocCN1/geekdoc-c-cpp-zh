

仅仅因为你没有显式地用另一个CMessage类对象来初始化一个对象，就不要认为你很安全，无需关心拷贝构造函数。自由存储区中潜伏着另一个怪物，它可能在你最意想不到的时候跳出来咬你。请考虑以下语句：

```
CMessage thought ("Eye ahl weighs yews my spell checker.");
displayMessage(thought); // Call a function to output a message
```

其中函数displayMessage()定义如下：

```
void displayMessage(CMessage localMsg)
{
    cout << "The message is: " << endl;
    localMsg.showit();
    return;
}
```

看起来足够简单，不是吗？那里可能有什么问题？一场灾难性错误，就是这样！displayMessage()的作用无关紧要。问题在于参数。参数类型为CMessage，因此调用中的实参是按值传递的。使用默认拷贝构造函数时，事件顺序如下：

- 1. 创建对象thought，为消息"Eye ahl weighs yews my spell checker"在自由存储区分配空间。
- 2. 调用函数displayMessage()，由于实参按值传递，使用默认拷贝构造函数创建一个副本localMsg。现在，副本中的指针指向自由存储区中与原始对象相同的字符串。
- 3. 在函数结束时，局部对象超出作用域，因此会调用CMessage类的析构函数。这会删除局部对象（副本）并释放myMessage所指向的内存。
- 4. 从displayMessage()返回后，原始对象thought中的指针仍然指向刚刚被删除的内存。下次使用原始对象时，你的程序将以奇怪而神秘的方式运行。

任何向函数按值传递具有动态定义成员的类对象的调用都会引起问题。因此，由此你得出一条绝对100%、24K金的黄金法则：

如果为类的成员动态分配空间，请务必实现拷贝构造函数。你还应该实现析构函数，除非你使用的是第10章将要介绍的智能指针。

## 运算符重载

运算符重载是一项非常重要的功能。它使你能够让标准C++运算符（如+、-、*等）与你自己的数据类型的对象一起工作。你可以编写一个重新定义运算符的函数，使其在与类类型的对象一起使用时执行特定操作。例如，你可以重新定义<运算符来比较CBox对象，如果第一个CBox实参的体积小于第二个，则返回true。

运算符重载不允许你发明新运算符。你也不能更改运算符优先级，因此你重载的运算符版本在表达式求值序列中的优先级与原始运算符相同。运算符优先级表在第2章和MSDN库中。

虽然你不能重载所有运算符，但限制并不特别严苛。以下是你不能重载的运算符：

| 运算符 | 定义 |
| :--- | :--- |
| :: | 作用域解析运算符 |
| ?: | 条件运算符 |
| . | 直接成员选择运算符 |
| sizeof | 字节大小运算符 |
| .* | 解引用指向类成员的指针运算符 |

其他运算符都可以重载，这为你提供了很大的灵活性。显然，确保你的运算符版本与其原始用法比较一致，或者至少在操作上比较直观，是个好主意。为一个类生成重载的+运算符，而该运算符对类对象执行相当于乘法的操作，这显然不是一个明智的做法。理解运算符重载工作原理的最佳方法是通过示例来学习，因此让我们实现我刚才提到的CBox类的小于运算符<。

### 实现重载运算符

为类定义重载运算符的函数必须采用特定形式。假设它是CBox类的成员，则在类定义中重载<运算符的函数声明如下：

```
class Box
{
public:
    bool operator<(const Box& aBox) const; // Overloaded 'less than'
};
// Rest of the class definition...
```

operator是一个关键字。它与运算符符号或名称（在此例中为<）组合，用于指定运算符函数名。在此例中，函数名为operator<。你可以在关键字operator和运算符本身之间加空格，也可以不加，只要没有歧义即可。歧义出现在带有名称而非符号的运算符上，例如new或delete。如果你不加空格地写operatornew和operatordelete，它们是普通函数的合法名称，因此对于这些运算符的运算符函数，必须在关键字operator和运算符名称之间留出空格。重载运算符函数的奇怪名称是operator()。这看起来像是一个输入错误，但实际上，它是重载函数调用运算符()、()的函数。你将operator()声明为const，因为它不修改类的数据成员。

operator()函数的右操作数由实参指定。左操作数由指针this隐式定义。假设你有以下if语句：

![](img/a15a882028969bf2beb78a417e3d0eec_372_0.png)

### 图8-2

```
if (box1 < box2)
   cout << "box1 is less than box2" << endl;
```

括号中的表达式将调用我们的运算符函数，因此该语句等效于：

```
if (box1.operator< (box2))
   cout << "box1 is less than box2" << endl;
```

表达式中的CBox对象与运算符函数参数之间的对应关系如图8-2所示。

让我们看看operator<()函数的代码是如何工作的：

```
// Operator function for 'less than', which
// compares volumes of CBox objects.
bool CBox::operator<(const CBox& aBox) const
{
   return this->volume() < aBox.volume();
}
```

使用引用参数可以避免在调用函数时复制实参。由于该函数不更改被调用的对象，你可以将参数声明为const。如果不这样做，你将无法将const CBox对象作为右操作数使用该运算符。你还将函数声明为const，因为它不修改被调用的CBox对象。

返回表达式使用volume()成员计算this所指向对象的体积，并使用基本运算符<将结果与aBox的体积进行比较。

比较CBox对象的相等性同样容易实现：

```
bool CBox::operator==(const CBox& aBox) const
{
   return this->volume() == aBox.volume();
}
```

此实现假设如果两个对象的体积相同，则它们相等。不过，你可能希望以不同方式定义相等性。更严格且可能更现实的相等性实现可能是对象具有相同的尺寸，但我将此留给你去探索。

## 试一试 运算符重载

你可以通过一个示例来练习CBox对象的运算符函数：

```
// Ex8_03.cpp
// Exercising the overloaded 'less than' and equality operators
#include <iostream>
using std::cout; // For stream I/O
using std::endl;

class CBox // Class definition at global scope
{
public:
  // Constructor definition
  // Explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0):
  m_Length(lv), m_Width(wv), m_Height(hv)
  {
    cout << "Constructor called." << endl;
  }

  // Function to calculate the volume of a box
  double volume() const
  {
    return m_Length*m_Width*m_Height;
  }

  bool operator<(const CBox& aBox) const; // Overloaded 'less than'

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
  double m_Length; // Length of a box in inches
  double m_Width; // Width of a box in inches
  double m_Height; // Height of a box in inches
};

// Operator function for 'less than' that
// compares volumes of CBox objects.
inline bool CBox::operator<(const CBox& aBox) const
{
  return this->volume() < aBox.volume();
}

int main()
{
  const CBox smallBox {4.0, 2.0, 1.0};
  const CBox mediumBox {10.0, 4.0, 2.0};
  CBox bigBox {30.0, 20.0, 40.0};

