

会有许多带有单参数构造函数的类，你不希望这种情况发生。
在这种情况下，你可以在构造函数的定义中使用 explicit 关键字来防止这种情况：

```
explicit CBox(double side): m_Length(side), m_Width(side), m_Height(side) {}
```

当构造函数被声明为 explicit 时，它只会在被显式调用时才会被调用，并且不会用于隐式转换。当构造函数被声明为 explicit 时，将值 99.0 赋给 box 对象的语句将无法编译。通常情况下，除非你希望你的单参数构造函数被用作隐式类型转换，否则最好将所有此类构造函数都声明为 explicit。

还有另一种方式可能会让你得到不想要的隐式转换。在 CBox 类的先前版本中，构造函数为所有三个参数提供了默认值。使用初始化列表时，它的样子如下：

```
CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0) :
m_Length(lv), m_Width(bv), m_Height(hv)
{
cout << endl << "Constructor called.";
}
```

由于第二个和第三个参数有默认值，以下语句将能够编译：

```
CBox box;
box = 99.0;
```

这一次，你将得到对上面构造函数的隐式调用，第一个参数值为 99.0，另外两个参数使用默认值。这不太可能是你想要的。为防止这种情况，请将构造函数声明为 explicit：

```
explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0) :
m_Length(lv), m_Width(bv), m_Height(hv)
{
cout << endl << "Constructor called.";
}
```

## 类的私有成员

拥有一个为类对象的数据成员设置值的构造函数，却又允许程序的任何部分随意篡改对象的核心内部，这几乎是自相矛盾的。打个比方，在你安排了一位像 Kildare 博士这样经过多年训练、技艺精湛的杰出外科医生对你的内脏进行手术之后，让当地水管工或砖匠也来试试，似乎并不合适。你需要为类的数据成员提供一些保护。

你可以在定义类成员时使用 private 关键字来获得所需的安全性。一般来说，私有类成员只能由类的成员函数访问。有一个例外情况，但我们稍后再讨论。普通函数没有直接访问类私有成员的方法。图 7-6 说明了这一点。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_424_0.png)

## 图 7-6

能够将类成员指定为私有，还使你能够将类的接口与其内部实现分离。类的接口由公有成员和公有成员函数组成，特别是因为它们可以提供对类所有成员（包括私有成员）的间接访问。通过将类的内部保持为私有，你可以稍后修改它们以提高性能，例如，而无需修改通过公共接口使用该类的代码。为了保护类的数据和函数成员免受不必要的干扰，最佳实践是将不需要暴露的成员声明为私有。只公开使用你的类所必需的内容。

## 试一试：私有数据成员

你可以重写 CBox 类，将其数据成员设为私有。

```cpp
// Ext_07.cpp
// A class with private members
#include <iostream>
using std::cout;
using std::endl;

class CBox                             // Class definition at global scope
{
   public:
   // Constructor definition using an initialization list
   explicit CBox(double lv = 1.0, double bv = 1.0, double hv = 1.0):
      m_Length(lv), m_Width(bv), m_Height(hv)
   {
      cout << endl << "Constructor called.";
   }

   // Function to calculate the volume of a box
   double Volume()
   {
      return m_Length*m_Width*m_Height;
   }

   private:
   double m_Length;                     // Length of a box in inches
   double m_Width;                      // Width of a box in inches
   double m_Height;                     // Height of a box in inches
};

int main()
{
   CBox match(2.2, 1.1, 0.5);           // Declare match box
   CBox box2;                           // Declare box2 - no initial values

   cout << endl
      << "Volume of match = "
      << match.Volume();

   // Uncomment the following line to get an error
   // box2.m_Length = 4.0;

   cout << endl
      << "Volume of box2 = "
      << box2.Volume();

   cout << endl;
   return 0;
}
```

## 工作原理

CBox 构造函数现在是 explicit 的，以防止不需要的隐式转换。CBox 类的定义现在有两个部分。第一部分是公有部分，包含构造函数和成员函数 Volume()。第二部分被指定为私有，包含数据成员。现在，数据成员只能由类的成员函数访问。你不需要修改任何成员函数——它们无论如何都可以访问类的所有数据成员。但是，如果你取消注释 main() 函数中向对象 box2 的 m_Length 成员赋值的语句，你将收到编译器错误消息，确认该数据成员不可访问。如果你还没有这样做，请查看类视图中 CBox 类的成员；你会看到每个成员旁边的图标指示其可访问性；图标中的小挂锁表示成员是私有的。

需要记住的一点是，使用构造函数或成员函数现在是将值放入对象私有数据成员的唯一方式。你必须确保你可能想要设置或修改类私有数据成员的所有方式都通过成员函数提供。

你还可以将函数放入类的私有部分。在这种情况下，它们只能由同一类的其他函数成员调用。如果你将函数 Volume() 放在私有部分，那么在 main() 函数中尝试使用它的语句会导致编译器错误。如果你将构造函数放在私有部分，你将无法声明该类类型的任何对象。

前面的示例生成以下输出：

```
Constructor called.
Constructor called.
Volume of match = 1.21
Volume of box2 = 1
```

输出表明该类仍然工作正常，其数据成员的访问属性定义为私有。主要区别在于，它们现在完全受到保护，免受未经授权的访问和修改。

如果你没有另行指定，适用于类成员的默认访问属性是私有。因此，你可以将所有私有成员放在类定义的开头，并通过省略关键字让它们默认为私有。但是，最好还是费点事在每种情况下都明确声明访问属性，这样就不会对你的意图产生疑问。

当然，你不必将所有数据成员都设为私有。如果你的类的应用程序需要，你可以将一些数据成员定义为私有，另一些定义为公有。这完全取决于你想要做什么。如果没有理由将类的成员设为公有，那么最好将它们设为私有，因为这会使类更安全。普通函数将无法访问你类的任何私有成员。

### 访问私有类成员

仔细考虑一下，将类的数据成员声明为私有有些过分。保护它们免受未经授权的修改固然好，但这并不是保密其值的理由。你需要一份针对私有成员的《信息自由法》。

你不必开始给你的州参议员写信来获得它——它已经可供你使用。所需要的就是编写一个成员函数来返回数据成员的值。请看类 CBox 的这个成员函数：

```
inline double CBox::GetLength()
{
   return m_Length;
}
```

