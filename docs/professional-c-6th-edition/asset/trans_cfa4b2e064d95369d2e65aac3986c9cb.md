

> 注意 如果类具有已删除默认构造函数的数据成员，则该类的默认构造函数也会自动被删除。

## 构造函数初始化器，又称 Ctor-Initializers

到目前为止，本章在构造函数体中初始化数据成员，如本示例所示：

```
SpreadsheetCell::SpreadsheetCell(double initialValue)
{
    setValue(initialValue);
}
```

C++ 提供了一种在构造函数中初始化数据成员的替代方法，称为构造函数初始化器，也称为 ctor-initializer 或成员初始化列表。以下是重写为使用 ctor-initializer 语法的相同 SpreadsheetCell 构造函数：

```
SpreadsheetCell::SpreadsheetCell(double initialValue)
    : m_value { initialValue }
{
}
```

如您所见，ctor-initializer 在语法上出现在构造函数参数列表和构造函数体左大括号之间。列表以冒号开头，并用逗号分隔。列表中的每个元素都是使用函数表示法或统一初始化语法初始化数据成员、对基类构造函数的调用（参见第 10 章），或对委托构造函数的调用，后者将在本章后面讨论。

使用 ctor-initializer 初始化数据成员与在构造函数体内初始化数据成员的行为不同。当 C++ 创建对象时，它必须在调用构造函数之前创建对象的所有数据成员。作为创建这些数据成员的一部分，它必须对其中本身是对象的数据成员调用构造函数。当你在构造函数体内为对象赋值时，你并没有实际构造该对象。你只是修改其值。ctor-initializer 允许你在创建数据成员时为其提供初始值，这比稍后为其赋值更高效。

如果你的类有一个数据成员是具有默认构造函数的类的对象，则无需在 ctor-initializer 中显式初始化该对象。例如，如果你将 std::string 作为数据成员，其默认构造函数将字符串初始化为空字符串，因此在 ctor-initializer 中将其初始化为 "" 是多余的。

另一方面，如果你的类有一个数据成员是没有默认构造函数的类的对象，则必须使用 ctor-initializer 来正确构造该对象。例如，考虑以下 SpreadsheetCell 类：

```
export class SpreadsheetCell
{
    public:
        SpreadsheetCell(double d);
};
```

此类只有一个接受 double 的构造函数，不包含默认构造函数。
你可以将此类用作另一个类的数据成员，如下所示：

```
class SomeClass
{
    public:
        SomeClass();
    private:
        SpreadsheetCell m_cell;
};
```

你可以按如下方式实现 SomeClass 构造函数：

```
SomeClass::SomeClass() { }
```

但是，使用此实现，代码无法编译。编译器不知道如何初始化 SomeClass 的 m_cell 数据成员，因为它没有默认构造函数。

你必须按如下方式在 ctor-initializer 中初始化 m_cell 数据成员：

```
SomeClass::SomeClass() : m_cell { 1.0 } { }
```

> 注意 构造函数初始化器允许在创建数据成员时对其进行初始化。

一些程序员更喜欢在构造函数体中赋初始值，尽管这可能效率较低。但是，几种数据类型必须在 ctor-initializer 或通过类内初始化器进行初始化。下表总结了这些类型：

| 数据类型 | 说明 |
|---|---|
| const 数据成员 | 在创建 const 变量后，不能合法地为其赋值。任何值都必须在创建时提供。 |
| 引用数据成员 | 引用不能不指向某物而存在，并且一旦创建，引用就不能更改为指向其他东西。 |
| 没有默认构造函数的对象数据成员 | C++ 尝试使用默认构造函数初始化成员对象。如果不存在默认构造函数，则无法初始化该对象，你必须明确告诉它调用哪个构造函数。 |
| 没有默认构造函数的基类 | 这些内容在第 10 章中介绍。 |

ctor-initializer 有一个重要的注意事项：它们按照数据成员在类定义中出现的顺序进行初始化，而不是它们在 ctor-initializer 中的顺序！考虑名为 Foo 的类的以下定义。其构造函数仅存储一个 double 值并将该值打印到控制台。

```
class Foo
{
    public:
    Foo(double value);
    private:
    double m_value { 0 };
};
Foo::Foo(double value) : m_value ( value )
{
    println("Foo::m_value = {}", m_value);
}
```

假设你有另一个类 MyClass，它包含一个 Foo 对象作为其数据成员之一。

```
class MyClass
{
    public:
    MyClass(double value);
    private:
    double m_value { 0 };
    Foo m_foo;
};
```

其构造函数可以按如下方式实现：

```
MyClass::MyClass(double value) : m_value { value }, m_foo { m_value }
{
    println("MyClass::m_value = {}", m_value);
}
```

ctor-initializer 首先将给定值存储在 m_value 中，然后使用 m_value 作为参数调用 Foo 构造函数。你可以按如下方式创建 MyClass 的实例：

```
MyClass instance { 1.2 };
```

程序的输出如下：

```
Foo::m_value = 1.2
MyClass::m_value = 1.2
```

所以，一切看起来都很好。现在对 MyClass 定义做一个微小的更改；只需交换 m_value 和 m_foo 数据成员的顺序。其他内容不变。

```
class MyClass
{
    public:
    MyClass(double value);
    private:
    Foo m_foo;
    double m_value { 0 };
};
```

程序的输出现在取决于你的系统。例如，可能如下所示：

```
Foo::m_value = -9.255963134931783e+61
MyClass::m_value = 1.2
```

这与你预期的相去甚远。你可能会根据你的 ctor-initializer 假设，在调用 `Foo` 构造函数时先初始化 `m_value`。但 C++ 并非如此工作。数据成员按照它们在类定义中出现的顺序进行初始化，而不是 ctor-initializer 中的顺序。因此，在这种情况下，`Foo` 构造函数首先被调用，使用的是未初始化的 `m_value`。

请注意，当 ctor-initializer 中的顺序与类定义中的顺序不匹配时，某些编译器会发出警告。

对于此示例，有一个简单的修复方法。不要将 `m_value` 传递给 `Foo` 构造函数，而只需传递 value 参数：

```
MyClass::MyClass(double value) : m_value { value }, m_foo { value }
{
    println("MyClass::m_value = {}", m_value);
}
```

> 警告 构造函数初始化器按照类定义中声明的顺序初始化数据成员，而不是 ctor-initializer 列表中的顺序。

## 拷贝构造函数

C++ 中有一种称为 _拷贝构造函数_ 的特殊构造函数，它允许你创建另一个对象的精确副本。以下是 `SpreadsheetCell` 类中拷贝构造函数的声明：

```
export class SpreadsheetCell
{
    public:
        SpreadsheetCell(const SpreadsheetCell& src);
        // Remainder of the class definition omitted for brevity
};
```

拷贝构造函数接受源对象的常量引用。与其他构造函数一样，它不返回值。拷贝构造函数应从源对象复制所有数据成员。当然，从技术上讲，你可以在拷贝构造函数中做任何你想做的事，但通常最好遵循预期行为，将新对象初始化为旧对象的副本。以下是 `SpreadsheetCell` 拷贝构造函数的示例实现。请注意 ctor-initializer 的使用。

```
SpreadsheetCell::SpreadsheetCell(const SpreadsheetCell& src)
    : m_value { src.m_value }
{
}
```

如果你不自己编写拷贝构造函数，C++ 会为你生成一个，它从源对象的等效数据成员初始化新对象中的每个数据成员。对于对象数据成员，此初始化意味着将调用它们的拷贝构造函数。给定一组数据成员，称为 `m1`、`m2`、...、`mn`，此编译器生成的拷贝构造函数可以表示如下：

```
classname::classname(const classname& src)
    : m1 { src.m1 }, m2 { src.m2 }, ... mn { src.mn } { }
```

