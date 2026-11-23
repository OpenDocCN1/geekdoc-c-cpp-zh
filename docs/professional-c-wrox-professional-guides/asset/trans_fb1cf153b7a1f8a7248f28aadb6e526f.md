

继续继承超类版本。此技术使用 `using` 关键字在子类中显式包含超类方法的定义，如下所示：

```
class Super
{
    public:
    Super();
    virtual void someMethod();
};

class Sub : public Super
{
    public:
    Sub();
    using Super::someMethod; // Explicitly "inherits" the Super version
    virtual void someMethod(int i); // Adds a new version of someMethod
    virtual void someOtherMethod();
};
```

> 在子类中找到与超类中方法同名但使用不同参数列表的方法是很少见的。

## override 关键字

有时，可能会意外创建一个新的虚方法，而不是重写超类中的方法。请看以下 Super 和 Sub 类，其中 Sub 正在正确重写 someMethod()：

```
class Super
{
    public:
    Super();
    virtual void someMethod(double d);
};

class Sub : public Super
{
    public:
    Sub();
    virtual void someMethod(double d);
};
```

可以通过引用调用 someMethod()，如下所示：

```
Sub mySub;
Super& ref = mySub;
ref.someMethod(1); // Calls Sub's version of someMethod()
```

这将正确调用 `Sub` 类中重写的 `someMethod()`。现在，假设你在重写 `someMethod()` 时使用了整数参数而不是 `double`，如下所示：

```
class Sub : public Super
{
    public:
    Sub();
    virtual void someMethod(int i);
};
```

如前一节所示，此代码不会重写 `someMethod()`，而是会创建一个新的 `virtual` 方法。如果尝试通过引用调用 `someMethod()`，如下面的代码所示，将调用 `Super` 的 `someMethod()`，而不是 `Sub` 中的。

```
Sub mySub;
Super& ref = mySub;
ref.someMethod(1); // Calls Super's version of someMethod()
```

当你开始修改 `Super` 类但忘记更新所有子类时，可能会发生这种问题。例如，你最初的 `Super` 类版本可能有一个名为 `someMethod()` 且接受整数的方法。然后你编写了 `Sub` 子类来重写这个接受整数的 `someMethod()`。后来你决定 `Super` 类中的 `someMethod()` 需要 `double` 而不是整数，因此你更新了 `Super` 类中的 `someMethod()`。可能发生的情况是，此时你忘记更新子类中的 `someMethod()` 方法，使其也接受 `double` 而不是整数。由于遗漏了这一点，你实际上是在创建一个新的 `virtual` 方法，而不是正确地重写该方法。

可以通过使用 `override` 关键字来防止这种情况，如下所示：

```
class Sub : public Super
{
    public:
    Sub();
    virtual void someMethod(int i) override;
};
```

`Sub` 的此定义将生成编译器错误，因为使用 `override` 关键字表示 `someMethod()` 应该重写 `Super` 类中的一个方法，但在 `Super` 类中没有接受整数的 `someMethod()`，只有一个接受 `double` 的。

## C++ 继承的构造函数

在前一节中，你已经看到使用 `using` 关键字在子类中显式包含超类方法定义的用法。这对普通类方法非常有效，但在 C++11 之前，它对构造函数无效。C++11 解决了这个问题，允许你在子类中继承基类构造函数。请看以下 Super 和 Sub 类的定义：

```cpp
class Super
{
    public:
        Super(const std::string& str);
};

class Sub : public Super
{
    public:
        Sub(int i);
};
```

只能使用提供的 Super 构造函数来构造 Super 对象，该构造函数需要字符串作为参数。另一方面，构造 Sub 对象只能使用提供的 Sub 构造函数，该构造函数需要一个整数作为参数。不能使用 Super 类中定义的接受字符串的构造函数来构造 Sub 对象。例如：

```cpp
Super super("Hello"); // OK, calls string based Super ctor
Sub sub1(1); // OK, calls integer based Sub ctor
Sub sub2("Hello"); // Error, Sub does not inherit string Super ctor
```

如果希望能够使用基于字符串的 Super 构造函数来构造 Sub 对象，可以在 Sub 类中显式继承 Super 构造函数，如下所示：

```cpp
class Sub : public Super
{
    public:
        using Super::Super;
        Sub(int i);
};
```

现在可以通过以下两种方式构造 Sub 对象：

```cpp
Sub sub1(1); // OK, calls integer based Sub ctor
Sub sub2("Hello"); // OK, calls inherited string based Super ctor
```

Sub 类可以定义一个与 Super 类中某个继承构造函数具有相同参数列表的构造函数。在这种情况下，与任何重写一样，Sub 类的构造函数优先于继承的构造函数。在以下示例中，Sub 类使用 using 关键字继承 Super 类的所有构造函数。但是，由于 Sub 类定义了带有单个 float 类型参数的自己的构造函数，因此 Super 类中带有单个 float 类型参数的继承构造函数被重写。

```cpp
class Super
{
    public:
        Super(const std::string& str);
        Super(float f);
};

class Sub : public Super
{
  public:
    using Super::Super;
    Sub(float f); // Overrides inherited float based Super ctor
};
```

使用此定义，Sub 的对象可以按以下方式创建：

```cpp
Sub sub1("Hello"); // OK, calls inherited string based Super ctor
Sub sub2(1.23); // OK, calls float based Sub ctor
```

使用 using 子句从基类继承构造函数时，有几个限制。当你从基类继承构造函数时，会继承所有构造函数。不可能只继承基类构造函数的一个子集。第二个限制与多重继承有关。如果另一个基类具有相同参数列表的构造函数，则不可能从其中一个基类继承构造函数，因为这会导致歧义。要解决此问题，Sub 类需要显式定义冲突的构造函数。例如，以下 Sub 类尝试从 Super1 和 Super2 类继承所有构造函数，这会导致编译器错误，原因是基于 float 的构造函数存在歧义。

```cpp
class Super1
{
  public:
    Super1(float f);
};

class Super2
{
  public:
    Super2(const std::string& str);
    Super2(float f);
};

class Sub : public Super1, public Super2
{
  public:
    using Super1::Super1;
    using Super2::Super2;
    Sub(char c);
};
```

Sub 中的第一个 using 子句继承 Super1 的构造函数。这意味着 Sub 将获得以下构造函数：

```cpp
Sub(float f); // Inherited from Super1
```

使用 Sub 中的第二个 using 子句，你试图继承 Super2 的所有构造函数。但是，这将生成编译器错误，因为这意味着 Sub 会得到第二个 Sub(float f) 构造函数。通过在 Sub 类中显式声明冲突的构造函数来解决此问题，如下所示：

```cpp
class Sub : public Super1, public Super2
{
  public:
    using Super1::Super1;
    using Super2::Super2;
    Sub(char c);
    Sub(float f);
};
```

Sub 类现在显式声明了一个带有单个 float 类型参数的构造函数，解决了歧义。如果需要，Sub 类中接受 float 参数的此显式声明的构造函数仍然可以在其 ctor-initializer 中将调用转发给 Super1 和 Super2 构造函数，如下所示：

```cpp
Sub::Sub(float f) : Super1(f), Super2(f) {}
```

使用继承的构造函数时，请确保所有成员变量都已正确初始化。例如，请看以下 Super 和 Sub 类的新定义。此示例在所有情况下都未正确初始化 mInt 数据成员，这是一个严重错误。这些情况及解决方案将在示例后给出。

```cpp
class Super
{
public:
    Super(const std::string& str) : mStr(str) {}
protected:
    std::string mStr;
};
class Sub : public Super
{
public:
    using Super::Super;
    Sub(int i) : Super(""), mInt(i) {}
protected:
    int mInt;
};
```

可以按以下方式创建 Sub 对象：

```cpp
Sub s1(2);
```

这将调用 Sub(int i) 构造函数，该构造函数将初始化 Sub 类的 mInt 数据成员，并使用空字符串调用 Super 构造函数以初始化 mStr 数据成员。

由于 Super 构造函数在 Sub 类中被继承，你也可以按以下方式构造 Sub 对象：

```cpp
Sub s2("Hello World");
```

这将调用 Sub 类中继承的 Super 构造函数。但是，此继承的 Super 构造函数仅初始化 Super 类的 mStr 成员变量，而不初始化 Sub 类的 mInt 成员变量，使其处于未初始化状态。这通常不推荐。

