

Shy 类中受保护的 talk() 版本正确地重写了 Gregarious::talk() 方法。任何尝试在 Shy 对象上调用 talk() 的客户端代码都会得到编译错误：

```
Shy myShy;
myShy.talk(); // Error! Attempt to access protected method.
```

然而，该方法并未完全受保护。只需获得 Gregarious 的引用或指针，即可访问你以为受保护的方法：

```
Shy myShy;
Gregarious& ref = myShy;
ref.talk();
```

此代码的输出如下：

```
Shy reluctantly says hello.
```

这证明，在派生类中将方法设为受保护实际上会重写该方法（因为派生类版本被正确调用），但也证明，如果基类将其设为公有，则无法完全强制执行受保护的访问。

> NOTE 没有合理的方式（或充分理由）来限制对公有基类方法的访问。

> NOTE 前一个示例在派生类中重新定义了该方法，因为它想显示不同的消息。如果你不想更改实现，而只是想更改方法的访问级别，推荐的方式是在派生类定义中简单地添加带所需访问级别的 using 语句。

在派生类中放宽访问限制要容易得多（也更合理）。最简单的方法是提供一个公有方法，调用基类中的受保护方法，如下所示：

```
class Secret
{
 protected:
 virtual void dontTell() { cout << "I'll never tell." << endl; }
};
```

```
class Blabber : public Secret
{
 public:
 virtual void tell() { dontTell(); }
};
```

客户端调用 Blabber 对象的公有 tell() 方法，实际上是在访问 Secret 类的受保护方法。当然，这并未真正改变 dontTell() 的访问级别，只是提供了一种公有的访问方式。

你也可以在 Blabber 中显式重写 dontTell() 并赋予其公有访问级别的新行为。这比降低访问级别更合理，因为通过基类引用或指针会发生什么完全清晰。例如，假设 Blabber 实际上将 dontTell() 方法设为公有：

```
class Blabber : public Secret
{
    public:
        virtual void dontTell() override { cout << "I'll tell all" << endl; }
};
```

现在你可以在 Blabber 对象上调用 dontTell()：

```
myBlabber.dontTell(); // Outputs "I'll tell all"
```

如果你不想更改重写方法的实现，而只是想更改访问级别，则可以使用 using 子句。例如：

```
class Blabber : public Secret
{
    public:
        using Secret::dontTell;
};
```

这也允许你在 Blabber 对象上调用 dontTell()，但这次输出将是 "I'll never tell."：

```
myBlabber.dontTell(); // Outputs "I'll never tell."
```

然而，在两种情况下，基类中的受保护方法仍然保持受保护，因为任何通过 Secret 指针或引用调用 Secret 的 dontTell() 方法的尝试都无法编译。

```
Blabber myBlabber;
Secret& ref = myBlabber;
Secret* ptr = myBlabber;
ref.dontTell(); // Error! Attempt to access protected method.
ptr->dontTell(); // Error! Attempt to access protected method.
```

> NOTE 更改方法访问级别的唯一真正有用的方式是为受保护方法提供一个限制较少的访问器。

## 派生类中的拷贝构造函数和赋值运算符

第 9 章指出，当类中包含动态分配的内存时，提供拷贝构造函数和赋值运算符被视为良好的编程实践。在定义派生类时，你需要小心处理拷贝构造函数和运算符。

如果你的派生类没有任何特殊数据（通常是指针）需要非默认的拷贝构造函数或 operator=，那么无论基类是否有，你都不需要提供一个。如果你的派生类省略了拷贝构造函数或 operator=，则会为派生类中指定的数据成员提供默认的拷贝构造函数或 operator=，而基类的拷贝构造函数或 operator= 将用于基类中指定的数据成员。

另一方面，如果你在派生类中指定了拷贝构造函数，则需要显式链接到父类拷贝构造函数，如下面的代码所示。如果不这样做，对象的父类部分将使用默认构造函数（而不是拷贝构造函数！）。

```
class Base
{
    public:
        virtual ~Base() = default;
        Base() = default;
        Base(const Base& src);
};

Base::Base(const Base& src)
{
}

class Derived : public Base
{
    public:
        Derived() = default;
        Derived(const Derived& src);
};

Derived::Derived(const Derived& src) : Base(src)
{
}
```

同样，如果派生类重写了 operator=，则几乎总是需要调用父类的 operator= 版本。唯一不这样做的情况是，当你在赋值时只想对对象的一部分进行赋值的某种奇怪原因。下面的代码展示了如何从派生类调用父类的赋值运算符：

```
Derived& Derived::operator=(const Derived& rhs)
{
    if (&rhs == this) {
        return *this;
    }

    Base::operator=(rhs); // Calls parent's operator=.
    // Do necessary assignments for derived class.
    return *this;
}
```

> WARNING 如果你的派生类没有指定自己的拷贝构造函数或 operator=，基类功能将继续工作。但是，如果派生类确实提供了自己的拷贝构造函数或 operator=，则需要显式调用基类版本。

> NOTE 当你需要在继承层次结构中实现拷贝功能时，专业 C++ 开发者常用的惯用法是实现一个多态的 clone() 方法，因为依赖标准拷贝构造函数和拷贝赋值运算符是不够的。多态 clone() 惯用法在第 12 章中讨论。

## 运行时类型设施

与其他面向对象语言相比，C++ 非常侧重编译时。如前面所学，重写方法之所以有效，是因为方法与其实现之间存在一个间接层，而不是因为对象内置了对其自身类的知识。

然而，C++ 中有一些功能提供了对象的运行时视图。这些功能通常归纳在一个称为运行时类型信息（RTTI）的功能集下。RTTI 提供了一些有用的功能，用于处理有关对象类成员身份的信息。其中一个功能是 dynamic_cast()，它允许你在面向对象层次结构中安全地在类型之间进行转换；这在本章前面已经讨论过。在没有虚表（即没有任何虚方法）的类上使用 dynamic_cast() 会导致编译错误。

第二个 RTTI 功能是 typeid 运算符，它允许你在运行时查询对象以了解其类型。大部分情况下，你不应该需要使用 typeid，因为任何基于对象类型有条件地运行的代码，最好都使用虚方法来处理。

下面的代码使用 typeid 根据对象的类型打印消息：

```
#include <typeinfo>

class Animal { public: virtual ~Animal() = default; };
class Dog : public Animal {};
class Bird : public Animal {};

void speak(const Animal& animal)
{
    if (typeid(animal) == typeid(Dog)) {
        cout << "Woof!" << endl;
    } else if (typeid(animal) == typeid(Bird)) {
        cout << "Chirp!" << endl;
    }
}
```

每当你看到这样的代码，都应立即考虑将其重新实现为虚方法。在这种情况下，更好的实现是在 Animal 类中声明一个名为 speak() 的虚方法。Dog 将重写该方法以打印 "Woof!"，Bird 将重写该方法以打印 "Chirp!"。这种方法更符合面向对象编程，即将与对象相关的功能赋予这些对象。

