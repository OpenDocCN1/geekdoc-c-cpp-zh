

```
class CBox
// Class definition at global scope
{
public:
// Constructor definition
explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0)
{
cout << endl << "Constructor called.";
m_Length = lv; // Set values of
m_Width = bv; // data members
m_Height = hv;
}
// Function to calculate the volume of a box
double Volume()
{
return m_Length*m_Width*m_Height;
}
// Function to compare two boxes which returns true
// If the first is greater than the second, and false otherwise
bool Compare(CBox& xBox)
{
return this->Volume() > xBox.Volume();
}
private:
double m_Length; // Length of a box in inches
double m_Width; // Width of a box in inches
double m_Height; // Height of a box in inches
};
int main()
{
CBox match(2.2, 1.1, 0.5); // Declare match box
CBox cigar(8.0, 5.0,1.0); // Declare cigar box
if(cigar.Compare(match))
cout << endl
<< "match is smaller than cigar";
else
cout << endl
<< "match is equal to or larger than cigar";
cout << endl;
return 0;
}
```

## 工作原理

成员函数 Compare() 在函数调用中，如果带前缀的 CBox 对象的体积大于作为参数指定的 CBox 对象，则返回 true，否则返回 false。Compare() 函数的参数是引用，以避免不必要的参数拷贝。在返回语句中，带前缀的对象通过指针 this 引用，并配合你在本章前面看到的间接成员访问运算符 -> 使用。

请记住，通过对象访问成员时使用直接成员访问运算符，而通过指向对象的指针访问成员时使用间接成员访问运算符。this 是一个指针，因此你使用 -> 运算符。

-> 运算符对指向类对象的指针的作用，与你处理结构体时相同。在这里，使用指针 this 演示了它的存在和功能，但在这种情况下，显式使用它完全没有必要。如果将 Compare() 函数中的返回语句更改为：

```
return Volume() > xBox.Volume();
```

你会发现程序运行效果同样良好。对未修饰的成员名称的任何引用，都会自动被视为 this 所指向对象的成员。

你在 main() 中使用 Compare() 函数来检查对象 match 和 cigar 之间体积的关系。程序输出如下：

```
Constructor called.
Constructor called.
match is smaller than cigar
```

这证实了 cigar 对象比 match 对象大。

将 Compare() 函数定义为类成员也并非必要。你完全可以将其编写为一个以对象为参数的普通函数。请注意，这对函数 Volume() 不成立，因为它需要访问类的私有数据成员。当然，如果将 Compare() 函数实现为普通函数，它将无法访问指针 this，但它仍然非常简单：

```
// Comparing two CBox objects - ordinary function version
int Compare(CBox& B1, CBox& B2)
{
   return B1.Volume() > B2.Volume();
}
```

该函数将两个对象作为参数，如果第一个对象的体积大于最后一个对象，则返回 true。你可以使用此函数来执行与上一个示例相同的功能，语句如下：

```
if(Compare(cigar, match))
   cout << endl
        << "match is smaller than cigar";
else
   cout << endl
        << "match is equal to or larger than cigar";
```

与原始版本相比，这看起来稍好一些，更易读；然而，有一种更好的方法来实现这一点，你将在下一章中学到。

## 常量对象

你为 CBox 类定义的 Volume() 函数不会更改其被调用的对象；像 getHeight() 这样返回 m_Height 成员值的函数也不会。同样，前一个示例中的 Compare() 函数根本没有更改类对象。乍看之下，这似乎是一个略感有趣但大多无关紧要的观察，但事实并非如此——它非常重要。让我们思考一下。

你无疑有时会希望创建固定的类对象，就像你可能将 pi 或 inchesPerFoot 等值声明为 const double 一样。假设你想将一个 CBox 对象定义为 const——例如，因为它是一个非常重要的标准尺寸盒子。你可以使用以下语句定义它：

```
const CBox standard(3.0, 5.0, 8.0);
```

既然你已经定义了尺寸为 3 x 5 x 8 的标准盒子，你就不希望它被随意修改。特别是，你不希望允许其数据成员中存储的值被更改。你如何确保它们不会被更改？

其实，你已经做到了。如果将类的对象声明为 const，编译器将不允许调用任何可能更改它的成员函数。你可以通过将前一个示例中对象 cigar 的声明修改为以下内容来轻松演示这一点：

```
const CBox cigar(8.0, 5.0, 1.0); // Declare cigar box
```

如果尝试带着此更改重新编译程序，它将无法编译。你会看到错误消息：

```
error C2662: 'CBox::Compare' : cannot convert 'this' pointer from 'const CBox' to CBox &' Conversion loses qualifiers
```

这是针对调用 cigar 的 Compare() 成员函数的 if 语句生成的。你声明为 const 的对象将始终拥有一个 const this 指针，因此编译器不允许调用任何不保证传递给它的 this 指针是 const 的成员函数。你需要找出如何使成员函数中的 this 指针为 const。

## 类的 const 成员函数

要使成员函数中的 this 指针为 const，必须在类定义中将函数声明为 const。请看如何对 CBox 的 Compare() 成员执行此操作。类定义需要修改如下：

```
class CBox // Class definition at global scope {
public:
// Constructor definition
explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0)
{
    cout << endl << "Constructor called.";
    m_Length = lv;        // Set values of
    m_Width = bv;         // data members
    m_Height = hv;
}

// Function to calculate the volume of a box
double Volume() const
{
    return m_Length*m_Width*m_Height;
}

// Function to compare two boxes which returns true (1)
// if the first is greater than the second, and false (0) otherwise
bool Compare(const CBox& xBox) const
{
    return this->Volume() > xBox.Volume();
}

private:
    double m_Length;      // Length of a box in inches
    double m_Width;       // Width of a box in inches
    double m_Height;      // Height of a box in inches
};
```

要指定成员函数为 const，只需在函数头部追加 const 关键字。请注意，这只能用于类成员函数，而不能用于普通全局函数。将函数声明为 const 仅在函数是类成员的情况下才有意义。其效果是使函数中的 this 指针为 const，这反过来意味着你不能在函数定义中将类的数据成员写在赋值语句的左侧；编译器会将其标记为错误。const 成员函数不能调用同一类的非 const 成员函数，因为这可能会修改对象。这意味着，由于 Compare() 函数调用 Volume()，Volume() 成员也必须声明为 const。在 Volume() 函数声明为 const 后，你可以将 Compare() 函数的参数设为 const。当 Volume() 是类的非 const 成员时，将 Compare() 函数参数设为 const 会导致编译器报出 C2662 错误消息。当你将对象声明为 const 时，你为其调用的成员函数必须声明为 const；否则，程序将无法编译。Compare() 函数现在可与 const 和非 const CBox 对象一起工作。

## 类外的成员函数定义

当 const 成员函数的定义出现在类外部时，定义的头部必须添加 const 关键字，就像类内部的声明一样。事实上，你应该始终将不更改其被调用的类对象的所有成员函数声明为 const。考虑到这一点，CBox 类可以定义为：

