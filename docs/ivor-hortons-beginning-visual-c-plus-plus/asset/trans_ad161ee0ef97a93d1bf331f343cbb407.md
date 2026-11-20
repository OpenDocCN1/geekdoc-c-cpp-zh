

显然，你不会直接做这么愚蠢的事，但它很容易隐藏在指针后面，例如，如下语句所示，

```
motto1 = *pMess;
```

如果指针 `pMess` 指向 `motto1`，那么你实际上就得到了前面的赋值语句。在这种情况下，按当前形式的运算符函数将删除 `motto1` 的内存，根据已删除字符串的长度分配更多内存，并尝试复制旧内存，而到那时旧内存可能已经损坏。你可以在函数开头添加对左右操作数是否相同的检查来修复此问题，因此现在，`operator=()` 函数的定义将变成如下所示：

```
// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
{
    if(this == &aMess)       // Check addresses, if equal
        return *this;        // return the 1st operand

    // Return memory for 1st operand
    delete[] pmessage;
    pmessage = new char[strlen(aMess.pmessage) + 1];

    // Copy 2nd operand string to 1st
    strcpy_s(this->pmessage, strlen(aMess.pmessage)+1, aMess.pmessage);

    // Return a reference to 1st operand
    return *this;
}
```

此代码假设函数定义出现在类定义之内。

## 试一试 重载赋值运算符

让我们将这些整合到一个可运行的示例中。我们同时向类中添加一个名为 `Reset()` 的函数。该函数只是将消息重置为一串星号。

```
// Ex8_05.cpp
// Overloaded assignment operator working well
#include <iostream>
#include <cstring>
using std::cout;
using std::endl;

class CMessage
{
   private:
   char* pmessage;          // Pointer to object text string
   public:
   // Function to display a message
   void ShowIt() const
   {
      cout << endl << pmessage;
   }

// Function to reset a message to *
void Reset()
{
    char* temp = pmessage;
    while(*temp)
    *(temp++) = '*';
}

// Overloaded assignment operator for CMessage objects
CMessage& operator=(const CMessage& aMess)
{
    if(this == &aMess) // Check addresses, if equal
        return *this; // return the 1st operand

    // Release memory for 1st operand
    delete[] pmessage;
    pmessage = new char[strlen(aMess.pmessage) + 1];

    // Copy 2nd operand string to 1st
    strcpy_s(this->pmessage, strlen(aMess.pmessage) + 1, aMess.pmessage);

    // Return a reference to 1st operand
    return *this;
}

// Constructor definition
CMessage(const char* text = "Default message")
{
    pmessage = new char[strlen(text) + 1]; // Allocate space for text
    strcpy_s(pmessage, strlen(text)+1, text); // Copy text to new memory
}

// Copy constructor definition
CMessage(const CMessage& aMess)
{
    size_t len = strlen(aMess.pmessage)+1;
    pmessage = new char[len];
    strcpy_s(pmessage, len, aMess.pmessage);
}

// Destructor to free memory allocated by new
~CMessage()
{
    cout << "Destructor called. " // Just to track what happens
    << endl;
    delete[] pmessage; // Free memory assigned to pointer
}
};

int main()
{
    CMessage motto1("The devil takes care of his own");
    CMessage motto2;

    cout << "motto2 contains - ";
    motto2.ShowIt();
    cout << endl;

    motto2 = motto1;      // Use new assignment operator
    cout << "motto2 contains - ";
    motto2.ShowIt();
    cout << endl;

    motto1.Reset();       // Setting motto1 to * doesn't
                          // affect motto2
    cout << "motto1 now contains - ";
    motto1.ShowIt();
    cout << endl;

    cout << "motto2 still contains - ";
    motto2.ShowIt();
    cout << endl;

    return 0;
}
```

从该程序的输出可以看出，一切都按要求正常工作，两个对象的消息之间没有关联，除非你显式地将它们设置为相等：

```
motto2 contains -
Default message -
motto2 contains -
The devil takes care of his own
motto1 contains -
****************************************
motto2 still contains -
The devil takes care of his own
Destructor called.
Destructor called.
```

因此，从这一切中我们可以得出另一条金科玉律：

- 如果为类的数据成员动态分配空间，请务必实现赋值运算符。

实现赋值运算符后，诸如 `+=` 之类的操作会怎样？嗯，除非你实现它们，否则它们无法工作。对于你希望与类对象一起使用的每种 `op=` 形式，都需要编写另一个运算符函数。

## 重载加法运算符

让我们来看看为 CBox 类重载加法运算符。这很有趣，因为它涉及创建并返回一个新对象。新对象将是其操作数的两个 CBox 对象的和（无论你如何定义“和”）。

那么，我们希望两个盒子的和意味着什么呢？嗯，有很多合理的可能性，但我们在这里保持简单。让我们将两个 CBox 对象的和定义为一个 CBox 对象，该对象足够大，可以容纳上下堆叠的另外两个盒子。你可以通过让新对象具有一个 m_Length 成员（为相加对象中 m_Length 成员的较大值）以及以类似方式推导的 m_Width 成员来实现这一点。m_Height 成员将是两个操作数对象的 m_Height 成员之和，这样生成的 CBox 对象就可以容纳另外两个 CBox 对象。这不一定是最优解，但对于我们的目的来说已经足够了。通过修改构造函数，我们还会安排 CBox 对象的 m_Length 成员始终大于或等于 m_Width 成员。

我们版本的盒子加法运算在图形上更容易解释，因此在图 8-4 中进行了说明。

![](img/285328c3dc38864544b261ce1963585c_501_0.png)

因为你需要直接访问 CBox 对象的成员，所以你会将 operator+() 设为成员函数。类定义中的函数成员声明将如下所示：

```
CBox operator+(const CBox& aBox) const; // Function adding two CBox objects
```

你将参数定义为引用，以避免在调用函数时对右参数进行不必要的复制，并将其设为 const 引用，因为函数不会修改参数。如果不将参数声明为 const 引用，编译器将不允许将 const 对象传递给函数，因此 + 的右操作数将无法是 const CBox 对象。你还将函数声明为 const，因为它不会更改被调用的对象。如果没有这一点，+ 的左操作数将无法是 const CBox 对象。

operator+() 函数的定义现在如下所示：

```
// Function to add two CBox objects
CBox CBox::operator+(const CBox& aBox) const
{
  // New object has larger length and width, and sum of heights
  return CBox(m_Length > aBox.m_Length ? m_Length : aBox.m_Length,
              m_Width > aBox.m_Width ? m_Width : aBox.m_Width,
              m_Height + aBox.m_Height);
}
```

你从当前对象 (*this) 和作为参数传递的对象 aBox 构造一个局部 CBox 对象。请记住，返回过程会对局部对象制作一个临时副本，并将该副本传回给调用函数，而不是局部对象本身（局部对象在函数返回时会被销毁）。

## 试一试 使用我们的加法运算符

通过这个示例，你将能够看到 CBox 类中重载的加法运算符是如何工作的：

```
// Ex8_06.cpp
// Adding CBox objects
#include <iostream> // For stream I/O
using std::cout;
using std::endl;

class CBox
{
public:
  // Constructor definition
  // explicit CBox(double lv = 1.0, double wv = 1.0, double hv = 1.0): m_Height(hv)
  {
    m_Length = lv > wv ? lv : wv; // Ensure that
    m_Width = wv < lv ? wv : lv; // length >= width
  }

  // Function to calculate the volume of a box
  double Volume() const
  {
    return m_Length*m_Width*m_Height;
  }
```

