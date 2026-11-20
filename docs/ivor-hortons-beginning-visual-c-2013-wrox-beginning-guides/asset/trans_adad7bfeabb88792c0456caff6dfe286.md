

```cpp
// compares volumes of CBox objects.
bool operator<(const CBox& aBox) const
{
   return this->volume() < aBox.volume();
}
```

```cpp
// 'Less than' operator function to compare a CBox object volume with a constant
bool operator<(const double value) const
{
   return this->volume() < value;
}
```

```cpp
// 'Greater than' function to compare a CBox object volume with a constant
bool operator>(const double value) const
{
   return this->volume() > value;
}
```

```cpp
// Overloaded equality operator
bool operator==(const CBox& aBox) const
{
   return this->volume() == aBox.volume();
}
```

```cpp
// Function to add two CBox objects
CBox operator+(const CBox& aBox) const
{
   // New object has larger length & width, and sum of heights
   return CBox(std::max(m_Length, aBox.m_Length),
               std::max(m_Width, aBox.m_Width),
               m_Height + aBox.m_Height);
}
```

```cpp
// Function to show the dimensions of a box
void showBox() const
{
   cout << m_Length << "  " << m_Width << "  " << m_Height << endl;
}
```

```cpp
private:
   double m_Length;         // Length of a box in inches
   double m_Width;          // Width of a box in inches
   double m_Height;         // Height of a box in inches
};
```

```cpp
// Function comparing with a constant
inline bool operator>(const double value, const CBox& aBox)
{
   return value > aBox.volume();
}
```

```cpp
int main()
{
   CBox smallBox {4.0, 2.0, 1.0};
   CBox mediumBox {10.0, 4.0, 2.0};
   CBox aBox;
   CBox bBox;
   cout << "smallBox dimensions are ";
   smallBox.showBox();
   cout << "mediumBox dimensions are ";
   mediumBox.showBox();
   aBox = smallBox + mediumBox;
   cout << "aBox dimensions are ";
   aBox.showBox();
   bBox = aBox + smallBox + mediumBox;
   cout << "bBox dimensions are ";
   bBox.showBox();
   return 0;
}
```

本章后面几页您将再次使用 CBox 类定义，因此请注意，您可能需要回到本书的此位置。

## 它是如何工作的

在本示例中，我对 CBox 类做了一些小改动。我删除了析构函数，因为对于这个类来说默认析构函数即可，并且我修改了构造函数，以确保 m_Length、m_Width 和 m_Height 成员按大小降序排列。这使用了在 algorithm 头文件中定义的 max()、min() 和 swap() 模板函数。swap() 模板函数交换其参数的值。

我还添加了 showBox() 函数来输出对象的尺寸。我们可以使用它来验证我们重载的加法运算符是否正常工作。

我们程序的输出是：

```
smallBox dimensions are 4 2 1
mediumBox dimensions are 10 4 2
aBox dimensions are 10 4 3
bBox dimensions are 10 6 4
```

这似乎与我们定义的添加 CBox 对象的概念一致，并且，如您所见，运算符在表达式中支持多个加法操作。对于 bBox 的计算，加法运算符函数被调用了两次。结果显示该组合不是最优的。

您本可以将加法操作实现为友元函数。其原型将是：

```
friend CBox operator+(const CBox& aBox, const CBox& bBox);
```

生成结果的过程大致相同，只不过您将使用直接成员选择运算符来获取函数两个参数的成员。

> 注意 algorithm 头文件定义了许多其他模板函数，在使用容器（将在第 10 章介绍）时非常有用。

## 重载递增和递减运算符

我将简要介绍在类中重载递增和递减运算符的机制，因为它们具有一些特殊特征，使其与其他一元运算符不同。您需要一种方法来处理这些运算符具有前缀和后缀形式的事实，并且两种形式的效果不同。递增和递减运算符的前缀和后缀形式的运算符函数不同。例如，以下是名为 Length 的类中它们的定义方式：

```
class Length
{
    private:
        double m_Length;          // Length value for the class

    public:
        Length& operator++();     // Prefix increment operator
        const Length operator++(int); // Postfix increment operator
        Length& operator--();     // Prefix decrement operator
        const Length operator--(int); // Postfix decrement operator

    // rest of the class...
};

```

这个简单的类假设长度仅作为 double 类型的值存储。您可能会让长度类比这个更复杂，但它足以说明如何重载这些运算符。

运算符函数的前缀和后缀形式通过参数列表来区分；前缀形式没有参数，而后缀形式具有一个 int 类型的参数。后缀运算符函数中的参数仅用于将其与前缀形式区分开，在函数实现中不使用。

前缀 ++ 和 -- 运算符在表达式中使用操作数的值之前对其递增或递减，因此在对象被递增或递减后，您返回对当前对象的引用。以下是 Length 类中前缀 operator++() 函数的实现示例：

```
inline Length& Length::operator++()
{
    ++(this->m_Length);
    return *this;
}

```

对于后缀形式，操作数在其值在表达式中被使用后才递增。您通过在对象递增前创建当前对象的副本，并在修改当前对象后返回副本来实现这一点。以下是您可能为 Length 类实现后缀 ++ 运算符的方式：

```
inline const Length Length::operator++(int)
{
    Length length {*this};        // Copy the current object
    ++*this;                      // Increment the current object
    return length;                // Return the copy
}

```

复制对象后，您使用类的前缀 ++ 运算符对其递增。您返回原始对象未递增的副本，因此在运算符出现的表达式中将使用此值。将返回值指定为 const 可防止诸如 data+++ 之类的表达式编译通过。

## 重载函数调用运算符

函数调用运算符是 ()，因此用于重载它的类函数是 operator()()。重载函数调用运算符的类的对象被称为函数对象或仿函数，因为您可以像使用函数一样使用对象名。让我们看一个示例。以下是重载函数调用运算符的类：

```
class Area
{
public:
    int operator() (int length, int width) { return length*width; }
};
```

此类中的函数调用运算符计算其整数参数的乘积作为面积。要使用此运算符函数，您只需创建一个 Area 类型的对象，例如：

```
Area area;
int pitchLength (100), pitchWidth (50); // Create function object
int pitchArea = area(pitchLength, pitchWidth); // Execute function call overload
```

第一条语句创建一个 area 对象。该对象在第三条语句中用于调用其函数调用运算符重载。在此示例中，这将返回一个足球场的面积。

当然，您可以像传递任何其他对象一样将函数对象传递给另一个函数。请看这个函数：

```
void printArea(int length, int width, Area& area)
{
    std::cout << "Area is " << area(length, width) << std::endl;
}
```

以下是使用此函数的语句：

```
printArea(20, 35, Area());
```

此语句调用 printArea() 函数，前两个参数指定矩形的长和宽。第三个参数调用默认 Area 类构造函数来创建一个对象，该对象在函数中用于计算面积。因此，您可以使用函数对象将函数作为参数传递给另一个函数，这比使用函数指针更简单、更易于处理。

定义函数对象的类通常不需要数据成员且未定义构造函数，因此创建和使用函数对象的开销很小。函数对象类通常定义为模板，因为这使它们非常灵活。

> 注意 在第 10 章中，您将了解 std::function<T> 模板，它在传递函数时提供了更多灵活性。

