

```cpp
void user(ival_maker& im)
{
    unique_ptr<dval_box> pb (im.dial(0.99)); // create appropriate dial
    ...
}

BB_maker BB_impl; // for BB users
LS_maker LS_impl; // for LS users

void driver()
{
    user(BB_impl); // use BB
    user(LS_impl); // use LS
}
```

将参数传递给这种“虚拟构造函数”有点棘手。特别是，我们不能用不同参数重写代表接口的基类函数，以适应不同的派生类。这意味着设计工厂类的接口需要相当多的前瞻性。

## 21.3 多重继承

如§20.1所述，继承旨在提供两种好处之一：

- 共享接口：减少使用类的代码复制，并使此类代码更加统一。这通常称为运行时多态或接口继承。
- 共享实现：减少代码量，并使实现代码更加统一。这通常称为实现继承。

一个类可以结合这两种风格的方面。

在这里，我们探讨多个基类的更通用用途，并检查与从多个基类合并和访问特性相关的更多技术问题。

### 21.3.1 多个接口

抽象类（例如，Ival_box §21.2.2）是表示接口的显而易见的方式。对于没有可变状态的抽象类，在类层次结构中单次和多次使用基类之间实际上几乎没有区别。潜在歧义的解决在§21.3.3、§21.3.4和§21.3.5中讨论。事实上，任何没有可变状态的类都可以在多重继承格子中用作接口，而不会带来显著的复杂性和开销。关键观察是，没有可变状态的类可以在必要时复制，或在需要时共享。

在面向对象设计中，使用多个抽象类作为接口几乎是普遍的（在任何具有接口概念的语言中）。

### 21.3.2 多个实现类

考虑一个模拟绕地球运行天体的仿真，其中运行对象表示为`Satellite`类的对象。`Satellite`对象将包含轨道、大小、形状、反照率、密度参数等，并提供轨道计算、修改属性等操作。卫星的示例包括岩石、旧航天器碎片、通信卫星和国际空站。这些类型的卫星将是派生自`Satellite`的类的对象。这些派生类将添加数据成员和函数，并重写`Satellite`的一些虚函数以适当调整其含义。

现在假设我想以图形方式显示这些仿真的结果，并且我有一个可用的图形系统，它采用（不罕见）策略，即将要显示的对象派生自一个包含图形信息的公共基类。这个图形类将提供屏幕放置、缩放等操作。为了通用性、简单性以及隐藏实际图形系统的细节，我将提供图形（或实际上是非图形）输出的类称为`Display`。

我们现在可以定义一个模拟通信卫星的类，类`Comm_sat`：

```cpp
class Comm_sat : public Satellite, public Displayed {
public:
// ...
};
```

![](img/998771956065977f4779cce408a47b13_639_0.png)

除了专门为`Comm_sat`定义的操作外，`Satellite`和`Displayed`上的操作并集可以应用。例如：

```cpp
void f(Comm_sat& s) {
    s.draw(); // Displayed::draw()
    Pos p = s.center(); // Satellite::center()
    s.transmit(); // Comm_sat::transmit()
}
```

同样，`Comm_sat`可以传递给期望`Satellite`的函数，也可以传递给期望`Displayed`的函数。例如：

```cpp
void highlight(Displayed&);
Pos center_of_gravity(const Satellite*);
```

```cpp
void g(Comm_sat* p) {
    highlight(p); // pass a pointer to the Displayed part of the Comm_sat
    Pos x = center_of_gravity(p); // pass a pointer to the Satellite part of the Comm_sat
}
```

这显然涉及一些（简单的）编译器技术，以确保期望`Satellite`的函数看到的`Comm_sat`部分与期望`Displayed`的函数看到的不同。虚函数照常工作。例如：

```cpp
class Satellite {
public:
    virtual Pos center() const = 0; // center of gravity
    // ...
};
```

```cpp
class Displayed {
public:
    virtual void draw() = 0;
    // ...
};
```

```cpp
class Comm_sat : public Satellite, public Displayed {
public:
    Pos center() const override; // override Satellite::center()
    void draw() override; // override Displayed::draw()
    // ...
};
```

这确保了当`Comm_sat`被当作`Comm_sat`和`Displayed`对待时，将分别调用`Comm_sat::center()`和`Displayed::draw()`。

为什么我不只是让`Comm_sat`的`Satellite`和`Displayed`部分完全分开？我可以定义`Comm_sat`拥有一个`Satellite`成员和一个`Displayed`成员。或者，我可以定义`Comm_sat`拥有一个`Satellite*`成员和一个`Displayed*`成员，并让其构造函数设置适当的连接。对于许多设计问题，我会这样做。然而，启发这个示例的系统是基于带有虚函数的`Satellite`类和（单独设计的）带有虚函数的`Displayed`类的理念构建的。你通过派生提供自己的卫星和自己的显示对象。特别是，你必须重写`Satellite`虚成员函数和`Displayed`虚成员函数来指定你自己的对象的行为。这就是带有状态和实现的基类多重继承难以避免的情况。变通方法可能既痛苦又难以维护。

使用多重继承将两个原本不相关的类作为第三个类实现的一部分“粘合”在一起，这种做法粗糙、有效且相对重要，但并不十分有趣。基本上，它使程序员免于编写大量转发函数（以补偿我们只能重写在基类中定义的函数这一事实）。这种技术不会显著影响程序的整体设计，并且偶尔会与希望隐藏实现细节的愿望发生冲突。但是，一种技术不必聪明才有用。

我通常更喜欢有一个单一的实现层次结构，并在需要时有几个提供接口的抽象类。这通常更灵活，并导致更容易演进的系统。但是，你并不总能做到这一点——特别是如果你需要使用不想修改的现有类（例如，因为它们是别人库的一部分）。

请注意，只有单继承时，程序员实现`Displayed`、`Satellite`和`Comm_sat`类的选择将受到限制。`Comm_sat`可以是`Satellite`或`Displayed`，但不能同时是两者（除非`Satellite`派生自`Displayed`或反之亦然）。无论哪种选择都涉及灵活性的丧失。

为什么有人想要一个类`Comm_sat`？与某些人的猜测相反，`Satellite`示例是真实的。确实存在——也许现在仍然存在——一个沿着这里描述的多重实现继承方式构建的程序。它用于研究涉及卫星、地面站等的通信系统的设计。事实上，`Satellite`是从早期的并发任务概念派生的。给定这样的仿真，我们可以回答关于通信流量流动的问题，确定对被暴雨阻挡的地面站的适当响应，考虑卫星连接和地面连接之间的权衡，等等。

### 21.3.3 歧义消除

两个基类可能具有同名的成员函数。例如：

```cpp
class Satellite {
public:
    virtual Debug_info get_debug();
    // ...
};
```

```cpp
class Displayed {
public:
    virtual Debug_info get_debug();
    // ...
};
```

当使用`Comm_sat`时，这些函数必须消除歧义。这可以通过用类名限定成员名称来简单完成：

```cpp
void f(Comm_sat& cs)
{
    Debug_info di = cs.get_debug();    // error: ambiguous
    di = cs.Satellite::get_debug();    // OK
    di = cs.Displayed::get_debug();    // OK
}
```

但是，显式消除歧义很麻烦，因此通常最好通过在派生类中定义新函数来解决此类问题：

```cpp
class Comm_sat : public Satellite, public Displayed {
public:
    Debug_info get_debug() // override Comm_sat::get_debug() and Displayed::get_debug()
    {
        Debug_info d1 = Satellite::get_debug();
        Debug_info d2 = Displayed::get_debug();
        return merge_info(d1,d2);
    }
    // ...
};
```

在派生类中声明的函数会重写其基类中所有同名同类型的函数。通常，这正是正确的做法，因为在单个类中为语义不同的操作使用相同的名称通常是个坏主意。虚函数的理想是为一个

