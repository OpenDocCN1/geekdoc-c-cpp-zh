

> **注意** 从其他代码的角度来看，一个对象既属于其定义类，也属于任何基类。

对象的指针或引用可以指向声明类或其任何派生类的对象。这个棘手的主题将在本章后面详细解释。现在需要理解的概念是，指向 Base 的指针实际上可能指向一个 Derived 对象。引用也是如此。客户端仍然只能访问 Base 中存在的方法和数据成员，但通过这种机制，任何操作 Base 的代码也可以操作 Derived。

例如，以下代码可以编译并正常工作，尽管乍看之下似乎存在类型不匹配：

```cpp
Base* base = new Derived(); // Create Derived, store it in Base pointer.
```

但是，不能通过 Base 指针调用 Derived 类的方法。以下代码无效：

```cpp
base->someOtherMethod();
```

编译器会将其标记为错误，因为虽然该对象是 Derived 类型并且确实定义了 someOtherMethod()，但编译器只能将其视为 Base 类型，而 Base 类型未定义 someOtherMethod()。

## 派生类视角下的继承

对于派生类而言，在编写方式和行为方面几乎没有什么变化。你仍然可以像在普通类上一样，在派生类上定义方法和数据成员。之前的 Derived 定义声明了一个名为 someOtherMethod() 的方法。因此，Derived 类通过添加一个额外的方法来扩展 Base 类。

派生类可以访问其基类中声明的 public 和 protected 方法及数据成员，仿佛它们是自己的成员，因为从技术上讲，它们确实是。例如，Derived 上 someOtherMethod() 的实现可以使用作为 Base 一部分声明的数据成员 mProtectedInt。以下代码展示了这一点。访问基类数据成员或方法，与将数据成员或方法声明为派生类一部分并无不同。

```cpp
void Derived::someOtherMethod()
{
    cout << "I can access base class data member mProtectedInt." << endl;
    cout << "Its value is " << mProtectedInt << endl;
}
```

在第 8 章介绍访问说明符（public、private 和 protected）时，private 与 protected 之间的区别可能令人困惑。现在你已经理解了派生类，这个区别应该很清楚了。如果一个类将方法或数据成员声明为 protected，派生类可以访问它们。如果它们被声明为 private，派生类则无法访问。以下 someOtherMethod() 的实现无法编译，因为派生类试图访问基类中的私有数据成员。

```cpp
void Derived::someOtherMethod()
{
    cout << "I can access base class data member mProtectedInt." << endl;
    cout << "Its value is " << mProtectedInt << endl;
    cout << "The value of mPrivateInt is " << mPrivateInt << endl; // Error!
}
```

private 访问说明符让你控制潜在派生类如何与你的类交互。我建议你默认将所有数据成员设为 private。如果你想允许任何人访问这些数据成员，可以提供 public getter 和 setter；如果你只希望派生类访问它们，可以提供 protected getter 和 setter。默认将数据成员设为 private 的原因是，这提供了最高级别的封装。这意味着你可以更改数据的表示方式，同时保持 public 和 protected 接口不变。在不直接访问数据成员的前提下，你还可以轻松在 public 和 protected setter 中对输入数据添加检查。方法也应默认设为 private。只将设计为 public 的方法设为 public，如果你只希望派生类能访问某个方法，则将其设为 protected。

> **注意** 从派生类的角度来看，基类中的所有 public 和 protected 数据成员及方法均可供使用。

## 防止继承

C++ 允许你将类标记为 final，这意味着尝试从中继承会导致编译错误。可以在类名后紧跟 final 关键字来将类标记为 final。例如，以下 Base 类被标记为 final：

```cpp
class Base final
{
    // Omitted for brevity
};
```

如果一个类试图从这个 Base 类继承，编译器会报错，因为 Base 被标记为 final。

```cpp
class Derived : public Base
{
    // Omitted for brevity
};
```

## 重写方法

继承类的主要原因是添加或替换功能。Derived 的定义通过提供一个名为 someOtherMethod() 的附加方法，为其父类添加了功能。另一个方法 someMethod() 从 Base 继承而来，在派生类中的表现与在基类中完全相同。在许多情况下，你会希望通过替换（或重写）一个方法来修改类的行为。

## 我如何学会不再担忧并让一切都变为 virtual

在 C++ 中重写方法有一个小小的变化，这与 virtual 关键字有关。只有在基类中声明为 virtual 的方法才能被派生类正确重写。该关键字放在方法声明的开头，如以下修改后的 Base 所示：

```cpp
class Base
{
public:
    virtual void someMethod();
protected:
    int mProtectedInt;
private:
    int mPrivateInt;
};
```

virtual 关键字有一些细微之处。一个好的经验法则是，只需将所有方法都设为 virtual。这样，你就不必担心重写方法是否会生效。唯一的缺点是性能损耗非常小。virtual 关键字的细微之处将在“关于 virtual 的真相”一节中介绍。

Derived 类也是如此。其方法也应标记为 virtual：

```cpp
class Derived : public Base
{
public:
    virtual void someOtherMethod();
};
```

> **注意** 作为经验法则，请将所有方法都设为 virtual（包括析构函数，但不包括构造函数），以避免因省略 virtual 关键字而引起的问题。请注意，编译器生成的析构函数不是 virtual！

## 重写方法的语法

要重写一个方法，你需要在派生类定义中以与基类中完全相同的方式重新声明它，并添加 override 关键字。在派生类的实现文件中，提供新的定义。

例如，Base 类包含一个名为 someMethod() 的方法。someMethod() 的定义在 Base.cpp 中提供，如下所示：

```cpp
void Base::someMethod()
{
    cout << "This is Base's version of someMethod()." << endl;
}
```

请注意，在方法定义前不必重复 virtual 关键字。

如果你想在 Derived 类中为 someMethod() 提供新定义，必须先将其添加到 Derived 的类定义中，如下所示：

```cpp
class Derived : public Base
{
public:
    virtual void someMethod() override; // Overrides Base's someMethod()
    virtual void someOtherMethod();
};
```

添加 override 关键字不是强制性的，但强烈建议这样做，并在查看客户端对重写方法的视角后的章节中详细讨论。someMethod() 的新定义与 Derived 的其他方法一起在 Derived.cpp 中指定。

```cpp
void Derived::someMethod()
{
    cout << "This is Derived's version of someMethod()." << endl;
}
```

一旦方法或析构函数被标记为 virtual，即使从派生类中移除了 virtual 关键字，它对于所有派生类仍然是 virtual。例如，在以下 Derived 类中，someMethod() 仍然是 virtual，并且仍然可以被继承自 Derived 的类重写，因为它在 Base 类中被标记为 virtual。

```cpp
class Derived : public Base
{
public:
    void someMethod() override; // Overrides Base's someMethod()
};
```

## 客户端对重写方法的视角

有了上述更改，其他代码调用 someMethod() 的方式与之前相同。与之前一样，该方法可以在 Base 类对象或 Derived 类对象上调用。然而现在，someMethod() 的行为取决于对象的类。

例如，以下代码与之前一样工作，调用 Base 版本的 someMethod()：

```cpp
Base myBase;
myBase.someMethod(); // Calls Base's version of someMethod().
```

此代码的输出如下：

This is Base's version of someMethod().

如果代码声明了一个 Derived 类对象，则会自动调用另一个版本：

```cpp
Derived myDerived;
myDerived.someMethod(); // Calls Derived's version of someMethod()
```

这次的输出如下：

This is Derived's version of someMethod().

Derived 类对象的其他方面保持不变。可能从 Base 继承的其他方法仍然保留 Base 提供的定义，除非它们在 Derived 中被显式重写。

如前所述，指针或引用可以指向一个类或其任何派生类的对象。对象本身“知道”它实际所属的类，因此只要该方法被声明为 virtual，就会调用适当的方法。例如，如果你有一个 Base 引用，它

