

```
class Derived : public Base
{
public:
	Derived(int i);
};
```

只能使用提供的 Base 构造函数来构造 Base 对象，可以是默认构造函数，也可以是带 string_view 参数的构造函数。另一方面，构造 Derived 对象只能使用提供的 Derived 构造函数，该构造函数需要一个整数作为参数。不能使用 Base 类中定义的接受 string_view 的构造函数来构造 Derived 对象。示例如下：

```
Base base("Hello"); // OK, calls string_view Base ctor
Derived derived1(1); // OK, calls integer Derived ctor
Derived derived2("Hello"); // Error, Derived does not inherit string_view ctor
```

如果希望能够使用基于 string_view 的 Base 构造函数来构造 Derived 对象，可以在 Derived 类中显式继承 Base 构造函数，如下所示：

```
class Derived : public Base
{
public:
	using Base::Base;
	Derived(int i);
};
```

using 语句继承父类的所有构造函数，除了默认构造函数，因此现在可以通过以下两种方式构造 Derived 对象：

```
Derived derived1(); // OK, calls integer Derived ctor
Derived derived2("Hello"); // OK, calls inherited string_view Base ctor
```

Derived 类可以定义一个与 Base 类中某个继承构造函数具有相同参数列表的构造函数。在这种情况下，与任何重写一样，Derived 类的构造函数优先于继承的构造函数。在以下示例中，Derived 类使用 using 语句从 Base 类继承所有构造函数（默认构造函数除外）。但是，由于 Derived 类定义了带有单个 float 类型参数的自身构造函数，因此来自 Base 类的带有单个 float 类型参数的继承构造函数被重写。

```
class Base
{
public:
	virtual ~Base() = default;
	Base() = default;
	Base(std::string_view str);
	Base(float f);
};
```

```
class Derived : public Base
{
public:
	using Base::Base;
	Derived(float f); // Overrides inherited float Base ctor
};
```

使用此定义，可以按以下方式创建 Derived 对象：

```
Derived derived1("Hello"); // OK, calls inherited string_view Base ctor
Derived derived2(1.23f); // OK, calls float Derived ctor
```

使用 using 子句从基类继承构造函数时存在一些限制。当从基类继承构造函数时，会继承所有构造函数，默认构造函数除外。不可能只继承基类的部分构造函数。第二个限制与多重继承有关。如果另一个基类具有相同参数列表的构造函数，则不可能从其中一个基类继承构造函数，因为这会导致歧义。要解决此问题，Derived 类需要显式定义冲突的构造函数。例如，以下 Derived 类尝试同时从 Base1 和 Base2 继承所有构造函数，但由于基于 float 的构造函数存在歧义，导致编译错误。

```
class Base1
{
public:
    virtual ~Base1() = default;
    Base1() = default;
    Base1(float f);
};
```

```
class Base2
{
public:
    virtual ~Base2() = default;
    Base2() = default;
    Base2(std::string_view str);
};
```

```
class Derived : public Base1, public Base2
{
public:
    using Base1::Base1;
    using Base2::Base2;
    Derived(char c);
};
```

Derived 中的第一个 using 子句继承 Base1 的所有构造函数。这意味着 Derived 获得以下构造函数：

```
Derived(float f); // Inherited from Base1
```

使用 Derived 中的第二个 using 子句，你试图继承 Base2 的所有构造函数。但是，这会导致编译错误，因为这意味着 Derived 获得第二个 Derived(float f) 构造函数。可以通过在 Derived 类中显式声明冲突的构造函数来解决此问题，如下所示：

```
class Derived : public Base1, public Base2
{
public:
    using Base1::Base1;
    using Base2::Base2;
    Derived(char c);
    Derived(float f);
};
```

Derived 类现在显式声明了一个带有单个 float 类型参数的构造函数，解决了歧义。如果需要，Derived 类中接受 float 参数的此显式声明构造函数仍可在其 ctor-initializer 中将调用转发给 Base1 和 Base2 构造函数，如下所示：

```
Derived::Derived(float f) : Base1(f), Base2(f) {}
```

使用继承的构造函数时，请确保所有成员变量都已正确初始化。例如，请参阅 Base 和 Derived 的以下新定义。此示例在所有情况下都未正确初始化 mInt 数据成员，这是一个严重错误。

```
class Base
{
public:
    virtual ~Base() = default;
    Base(std::string_view str) : mStr(str) {}
private:
    std::string mStr;
};
```

```
class Derived : public Base
{
public:
    using Base::Base;
    Derived(int i) : Base("**"), mInt(i) {}
private:
    int mInt;
};
```

可以按以下方式创建 Derived 对象：

```
Derived s1(2);
```

这会调用 Derived(int i) 构造函数，该构造函数初始化 Derived 类的 mInt 数据成员，并使用空字符串调用 Base 构造函数以初始化 mStr 数据成员。

由于 Base 构造函数在 Derived 类中被继承，你也可以按以下方式构造 Derived 对象：

```
Derived s2("Hello World");
```

这会调用 Derived 类中的继承 Base 构造函数。但是，此继承的 Base 构造函数仅初始化 Base 类的 mStr，而不初始化 Derived 类的 mInt，使其处于未初始化状态。不推荐这样做！

在这种情况下，解决方案是使用类内成员初始化器（在第 8 章中讨论）。以下代码使用类内成员初始化器将 mInt 初始化为 0。Derived(int i) 构造函数仍可更改此值并将 mInt 初始化为构造函数参数 i。

```
class Derived : public Base
{
public:
    using Base::Base;
    Derived(int i) : Base("**"), mInt(i) {}
private:
    int mInt = 0;
};
```

## 重写方法的特殊情况

重写方法时有几种特殊情况需要注意。本节概述了你可能遇到的情况。

### 基类方法是 static

在 C++ 中，不能重写 static 方法。大部分情况下，你只需要知道这一点。但是，有一些推论你需要理解。

首先，一个方法不能既是 static 又是 virtual。这是第一个线索，表明尝试重写 static 方法不会达到你预期的效果。如果在派生类中有一个与基类中 static 方法同名的 static 方法，那么你实际上拥有两个独立的方法。

以下代码展示了两个类，它们都恰好有一个名为 beStatic() 的 static 方法。这两个方法毫无关联。

```
class BaseStatic
{
    public:
        static void beStatic() {
            cout << "BaseStatic being static." << endl;
        }
};

class DerivedStatic : public BaseStatic
{
    public:
        static void beStatic() {
            cout << "DerivedStatic keepin' it static." << endl;
        }
};
```

由于 static 方法属于其类，因此在两个不同的类上调用同名方法会调用各自的方法：

```
BaseStatic::beStatic();
DerivedStatic::beStatic();
```

这将输出以下内容：

BaseStatic being static.
DerivedStatic keepin' it static.

只要通过类名访问方法，一切都很合理。当涉及对象时，行为就不那么清楚了。在 C++ 中，可以使用对象调用 static 方法，但由于该方法是 static，它没有 this 指针且无法访问对象本身，因此相当于通过 classname::method() 调用它。引用前面的示例类，你可以编写如下代码，但结果可能会令人惊讶。

```
DerivedStatic myDerivedStatic;
BaseStatic ref = myDerivedStatic;
myDerivedStatic.beStatic();
ref.beStatic();
```

