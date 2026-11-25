

默认情况下，结构体的成员是公有的（§9.3），这将包括基类的公有成员。我们也可以等价地说

```
class Circle : public Shape { public: /* ... */ };
```

Circle的这两个声明完全等价，但你可以和人们就哪个更好进行许多漫长而无果的讨论。我们认为，时间可以更有成效地用于其他话题。

当你需要public时，当心忘记写它。例如：

```
class Circle : Shape { public: /* ... */ }; // probably a mistake
```

这会使Shape成为Circle的私有基类，从而使Circle无法访问Shape的公有函数。这不太可能是你的本意。一个好的编译器会警告这个可能的错误。私有基类是有用的，但那些超出了本书的范围。

虚函数必须在其类声明中声明为virtual，但如果你将函数定义放在类外部，那么virtual关键字在那里既不需要也不允许。例如：

```
struct Shape {
// virtual void draw_lines() const;
virtual void move();
... };

virtual void Shape::draw_lines() const /* ... */ // error
void Shape::move() /* ... */ // OK
```

## 14.3.3 重写

当你想要重写一个虚函数时，必须使用与基类中完全相同的名称和类型。例如：

```
struct Circle : Shape {
void draw_lines(int) const; // probably a mistake (int argument?)
void drawlines() const; // probably a mistake (misspelled name?)
void draw_lines(); // probably a mistake (const missing?)
... };
```

在这里，编译器会看到三个与Shape::draw_lines()独立的函数（因为它们有不同的名称或不同的类型），并且不会重写它们。一个好的编译器会警告这些可能的错误。在重写函数中，你无需也不能说任何东西来确保它实际上重写了基类函数。

draw_lines()的示例是真实的，因此在所有细节上可能难以跟随，所以这里有一个纯粹技术性的示例来说明重写：

```
struct B {
    virtual void f() const { cout << "B::f "; }
    void g() const { cout << "B::g "; } // not virtual
};
```

```
struct D : B {
    void f() const { cout << "D::f "; } // overrides B::f
    void g() { cout << "D::g "; }
};
```

```
struct DD : D {
    void f() { cout << "DD::f "; } // doesn't override D::f (not const)
    void g() const { cout << "DD::g "; }
};
```

这里，我们有一个带有（仅）一个虚函数f()的小类层次结构。我们可以尝试使用它。特别是，我们可以尝试调用f()和非虚函数g()，这是一个不知道它必须处理什么类型的对象的函数，只知道它是B（或从B派生的某个东西）：

```
void call(const B& b)
    // if a D is a kind of B, so call() can accept a D
    // if a DD is a kind of D and a D is a kind of B, so call() can accept a DD
{
    b.f();
    b.g();
}
```

```
int main()
{
    B b;
    D d;
    DD dd;

    call(b);
    call(d);
    call(dd);

    b.f();
    b.g();

    d.f();
    d.g();

    dd.f();
    dd.g();
}
```

你会得到

```
B::f B::g D::f B::g D::g B::f B::g D::f D::g DD::f DD::g
```

当你明白为什么时，你就会了解继承和虚函数的机制。

显然，很难跟踪哪个派生类函数旨在重写哪个基类函数。幸运的是，我们可以获得编译器的帮助来检查。我们可以显式声明一个函数旨在重写。假设派生类函数旨在重写，我们可以通过添加override来说明，示例变为

```
struct B {
    virtual void f() const { cout << "B::f "; }
    void g() const { cout << "B::g "; }    // not virtual
};
```

```
struct D : B {
    void f() const override { cout << "D::f "; }    // overrides B::f
    void g() override { cout << "D::g "; }    // error: no virtual B::g to override
};
```

```
struct DD : D {
    void f() override { cout << "DD::f "; }    // error: doesn't override
    // D::f not const
    void g() const override { cout << "DD::g "; }    // error: no virtual D::g
    // to override
};
```

## 14.3.4 访问控制

C++提供了访问类成员的简单模型。类的成员可以是

- 私有：如果成员是私有的，其名称只能由声明它的类的成员使用。
- 保护：如果成员是保护的，其名称只能由声明它的类的成员以及从该类派生的类的成员使用。
- 公有：如果成员是公有的，其名称可以由所有函数使用。

或者图形化地：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_544_0.png)

基类也可以是私有、保护或公有：

- 如果类D的基类是私有的，其公有和保护成员名称只能由D的成员使用。
- 如果类D的基类是保护的，其公有和保护成员名称只能由D的成员以及从D派生的类的成员使用。
- 如果基类是公有的，其公有成员名称可以由所有函数使用。

这些定义忽略了“友元”概念和一些次要细节，这些超出了本书的范围。如果你想成为语言律师，你需要学习Stroustrup的《C++的设计与演进》和《C++程序设计语言》，以及ISO C++标准。我们不建议成为语言律师（一个了解语言定义中每个微小细节的人）：成为程序员（软件开发人员、工程师；用户，无论你喜欢如何称呼实际使用语言的人）要有趣得多，并且通常对社会更有用。

## 14.3.5 纯虚函数

抽象类是只能用作基类的类。我们使用抽象类来表示抽象概念；也就是说，我们使用抽象类来表示相关实体共同特征的概括。为了精确定义*抽象概念*（或抽象、概括或……），已经写了大量哲学著作。无论你在哲学上如何定义它，抽象概念的概念都非常有用。例如，“动物”（与任何特定种类的动物相对），“设备驱动程序”（与任何特定种类设备的驱动程序相对），以及“出版物”（与任何特定种类的书籍或杂志相对）。在程序中，抽象类通常定义一组相关类（*类层次结构*）的接口。

在§14.2.1中，我们了解了如何通过将构造函数声明为*保护*来使类抽象。使类抽象的另一种——且更常见——方法是：声明其一个或多个虚函数需要在某个派生类中被重写。例如：

```
class B {
public:
    virtual void f()=0;   // pure virtual function
    virtual void g()=0;
};

B b;    // error: B is abstract
```

古怪的=0表示法表示虚函数B::f()和B::g()是“纯”的；也就是说，它们必须在某个派生类中被重写。由于B具有纯虚函数，我们无法创建类B的对象。重写纯虚函数解决了这个“问题”：

```
class D1 : public B {
public:
    void f() override;
    void g() override;
};

D1 d1;    // OK
```

请注意，除非所有纯虚函数都被重写，否则生成的类仍然是抽象的：

```
class D2 : public B {
public:
    void f() override;
    // no g()
};
D2 d2; // error: D2 is (still) abstract
```

```
class D3 : public D2 {
public:
    void g() override;
};
D3 d3; // OK
```

具有纯虚函数的类往往是纯接口；也就是说，它们往往没有数据成员（数据成员将在派生类中），因此没有构造函数（如果没有数据成员需要初始化，构造函数不太可能被需要）。

## 14.4 面向对象编程的优点

当我们说Circle是从Shape派生的，或者Circle是一种Shape时，我们这样做是为了获得（两者之一或两者兼有）

- 接口继承：期望一个Shape（通常作为引用参数）的函数可以接受一个Circle（并可以通过Shape提供的接口使用Circle）。
- 实现继承：当我们定义Circle及其成员函数时，可以利用Shape提供的设施（例如数据和成员函数）。

不提供接口继承的设计（即派生类对象不能作为其公有基类对象使用的设计）是糟糕且容易出错的设计。例如，我们可能定义一个名为Never_do_this的类，以Shape作为其公有基类。然后我们可以先用一个不绘制形状，而是将其中心向左移动100像素的函数来重写Shape::draw()。这种“设计”有致命缺陷，因为尽管Never_do_this

