

## 模板与类型安全

清单 14.3 中的模板函数 `DisplayComparison()` 和 `GetMax()` 是类型安全的。这意味着它们不会允许像下面这样毫无意义的调用：

```cpp
DisplayComparison(num1, name1);
```

这样的调用会立即导致编译失败。

## 模板类

第 9 课，“类与对象”，教导你类是封装某些属性以及操作这些属性的方法的编程单元。属性通常是私有成员，例如类 `Human` 中的 `int age`。类是设计蓝图，类的现实世界表现是类的对象。因此，`Tom` 可以被视为类 `Human` 的一个对象，其属性 `age` 包含值 15，例如。看起来在这种情况下，年龄是以年为单位提供的。如果出于应用程序特有的某些原因，你需要将年龄存储为自出生以来的秒数，那么 `int` 可能不够用。为保险起见，你可能想改用 `long long`。这时模板类就派上用场了。模板类是 C++ 类的模板化版本；它们是蓝图的蓝图。使用模板类时，你可以指定要为其专门化类的“类型”。这使你可以创建一些人，其模板参数 `Age` 为 `long long`，一些为 `int`，还有一些 `Age` 为 `short` 类型的整数。

使用单个模板参数 `T` 来保存类型 `T` 的成员变量的简单模板类可以定义如下：

```cpp
template <typename T>
class HoldVarType
{
private:
    T value;

public:
    void SetValue (const T& newValue) { value = newValue; }
    T& GetValue() { return value; }
};
```

变量 `value` 的类型是 `T`，而 `T` 在模板使用时（即模板被 *实例化* 时）才被解析。那么，让我们看看这个模板类的示例用法：

```cpp
HoldVarType<int> holdInt; // template instantiation for int
holdInt.SetValue(5);
cout << "The value stored is: " << holdInt.GetValue() << endl;
```

这个示例展示了如何使用这个模板类来保存和检索类型 `int` 的对象；也就是说，`Template` 类是针对类型 `int` 的模板参数实例化的。同样，你可以使用同一个类以类似的方式处理字符串：

```cpp
HoldVarType<string> holdStr;
holdStr.SetValue("Sample string");
cout << "The value stored is: " << holdStr.GetValue() << endl;
```

因此，模板类为类定义了一个模式，并帮助在模板可能实例化的不同数据类型上实现该模式。

> **提示**
>
> 模板类可以使用除 `int` 等简单类型或标准模板库提供的类以外的类型进行实例化。你可以使用自己定义的类来实例化模板。例如，当你将定义模板类 `HoldVarType` 的代码添加到第 9 课清单 9.1 中时，你可以通过将以下代码追加到 `main()` 来为类 `Human` 实例化模板：
>
> ```cpp
> HoldVarType<Human> holdHuman;
> holdHuman.SetValue(firstMan);
> holdHuman.GetValue().IntroduceSelf();
> ```

## 声明带有多个参数的模板

你可以扩展模板参数列表来声明多个参数，用逗号分隔。因此，如果你想声明一个保存一对对象的泛型类，这些对象可以是不同类型，你可以使用下面示例中所示的构造（该示例显示了一个带有两个模板参数的模板类）：

```cpp
template <typename T1, typename T2>
class HoldsPair
{
private:
  T1 value1;
  T2 value2;

public:
  // Constructor that initializes member variables
  HoldsPair(const T1& val1, const T2& val2)
  {
    value1 = val1;
    value2 = val2;
  };

  // ... Other member functions
};
```

在这个示例中，类 HoldsPair 接受名为 T1 和 T2 的两个模板参数。你可以使用这个类来保存两个相同类型或不同类型的对象，如下所示：

```cpp
// A template instantiation that pairs an int with a double
HoldsPair<int, double> pairIntDouble(6, 1.99);
// A template instantiation that pairs an int with an int
HoldsPair<int, int> pairIntDouble(6, 500);
```

## 声明带有默认参数的模板

你可以修改 `HoldsPair <...,>` 的先前版本，将 `int` 声明为默认模板参数类型：

```cpp
template <typename T1=int, typename T2=int>
class HoldsPair
{
// ... method declarations
};
```

这与定义默认输入参数值的函数在构造上相似，区别在于在此情况下，你定义的是默认类型。

因此，`HoldsPair` 的用法可以简化为

```cpp
// Pair an int with an int (default type)
HoldsPair<> pairInts (6, 500);
```

## 示例模板类：HoldsPair

是时候进一步开发迄今为止介绍过的 `HoldsPair` 的模板版本了。请看清单 14.4。

### 输入

### 清单 14.4 带有一对成员属性的模板类

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: // template with default params: int & double
4: template <typename T1=int, typename T2=double>
5: class HoldsPair
6: {
7: private:
8: T1 value1;
9: T2 value2;
10: public:
11: HoldsPair(const T1& val1, const T2& val2) // constructor
: value1(val1), value2(val2) {}
// Accessor functions
const T1& GetFirstValue() const
{
return value1;
}

const T2& GetSecondValue() const
{
return value2;
}
};

int main ()
{
HoldsPair<> pairIntDbl (300, 10.09);
HoldsPair<short, const char*> pairShortStr(25, "Learn templates, love C++");
cout << "The first object contains -" << endl;
cout << "Value 1: " << pairIntDbl.GetFirstValue() << endl;
cout << "Value 2: " << pairIntDbl.GetSecondValue() << endl;

cout << "The second object contains -" << endl;
cout << "Value 1: " << pairShortStr.GetFirstValue() << endl;
cout << "Value 2: " << pairShortStr.GetSecondValue() << endl;

return 0;
}
```

### 输出

第一个对象包含 -
值 1：300
值 2：10.09
第二个对象包含 -
值 1：25
值 2：Learn templates, love C++

### 分析

这个简单的程序说明了如何声明模板类 HoldsPair 来保存一对值，这些值的类型取决于模板的参数列表。第 4 行包含一个模板参数列表，定义了两个模板参数 T1 和 T2，默认类型分别为 int 和 double。访问器函数 GetFirstValue() 和 GetSecondValue() 可用于查询对象所持有的值。请注意，GetFirstValue 和 GetSecondValue 如何根据模板实例化语法进行调整，以返回适当的对象类型。你已经成功在 HoldsPair 中定义了一个模式，可以重复使用该模式为不同变量类型提供相同的逻辑。因此，模板提高了代码的可重用性。

## 模板实例化与特化

模板类是类的蓝图，因此在以某种形式被使用之前，它对编译器来说并不真正存在。也就是说，就编译器而言，你定义但未使用的模板类只是被忽略的代码。但是，你可以通过提供模板参数来实例化模板类，例如 `HoldsPair`：

```cpp
HoldsPair<int, double> pairIntDbl;
```

这里你指示编译器使用模板为你创建一个类，并为指定为模板参数的类型（本例中为 `int` 和 `double`）实例化它。因此，在模板的情况下，*实例化* 是使用一个或多个模板参数创建特定类型的行为或过程。

另一方面，可能存在需要你在使用特定类型实例化模板时显式定义模板（不同）行为的情况。在这种情况下，你会为该类型特化模板（或其行为）。模板类 `HoldsPair` 在使用类型 `int` 的模板参数实例化时的特化如下所示：

```cpp
template<> class HoldsPair<int, int>
{
    // implementation code here
};
```

不用说，特化模板的代码必须遵循模板定义。清单 14.5 是一个模板特化示例，演示了特化版本与其特化的模板可以有多么不同。

### 输入

### 清单 14.5 演示模板特化

```cpp
0: #include <iostream>
1: using namespace std;
2:
3: template <typename T1 = int, typename T2 = double>
4: class HoldsPair
5: {
6:   private:
7:     T1 value1;
8:     T2 value2;
9:   public:
10:    HoldsPair(const T1& val1, const T2& val2) // constructor
```

