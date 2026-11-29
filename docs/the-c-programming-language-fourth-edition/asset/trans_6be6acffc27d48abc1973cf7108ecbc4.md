
相交，并只编写用于选择正确函数的代码骨架。

首先，我们定义 Shape，并为其提供一个用于求交的函数：

```cpp
class Circle;
class Triangle;
class Shape {
public:
    virtual bool intersect(const Shape&) const = 0;
    virtual bool intersect(const Circle&) const = 0;
    virtual bool intersect(const Triangle&) const = 0;
};
```

接下来，我们需要定义 Circle 和 Triangle 来重写这些虚函数：

```cpp
class Circle : public Shape {
public:
    bool intersect(const Shape&) const override;
    virtual bool intersect(const Circle&) const override;
    virtual bool intersect(const Triangle&) const override;
};
```

```cpp
class Triangle : public Shape {
public:
    bool intersect(const Shape&) const override;
    virtual bool intersect(const Circle&) const override;
    virtual bool intersect(const Triangle&) const override;
};
```

现在，每个类都能处理 Shape 层次结构中的所有可能类，因此我们只需决定对每种组合应执行什么操作：

```cpp
bool Circle::intersect(const Shape& s) const { return s.intersect(*this); }
bool Circle::intersect(const Circle&) const { cout << "intersect(circle,circle)\n"; return true; }
bool Circle::intersect(const Triangle&) const { cout << "intersect(circle,triangle)\n"; return true; }
bool Triangle::intersect(const Shape& s) const { return s.intersect(*this); }
bool Triangle::intersect(const Circle&) const { cout << "intersect(triangle,circle)\n"; return true; }
bool Triangle::intersect(const Triangle&) const { cout << "intersect(triangle,triangle)\n"; return true; }
```

这里有趣的函数是 Circle::intersect(const Shape&) 和 Triangle::intersect(const Shape&)。它们需要处理 Shape& 参数，因为该参数必须引用一个派生类。技巧/技术就是简单地以相反的顺序对参数进行虚调用。

完成这一步后，我们就进入了四个能够真正执行相交计算的函数之一。

我们可以通过创建一个包含所有 Shape* 值对的 vector，并对这些对调用 intersect() 来测试这一点：

```cpp
void test(Triangle& t, Circle& c)
{
    vector<pair<Shape*, Shape*>> vs { {&t,&t}, {&t,&c}, {&c,&t}, {&c,&c} };
    for (auto p : vs)
        p.first->intersect(*p.second);
}
```

使用 Shape* 可确保我们依赖类型的运行时解析。我们得到：

- intersect(triangle,triangle)
- intersect(triangle,circle)
- intersect(circle,triangle)
- intersect(circle,circle)

如果你认为这很优雅，那你需要提高标准了，但它确实完成了任务。随着类层次结构增长，对虚函数的需求呈指数级增长。在大多数情况下这是不可接受的。将其扩展到三个或更多参数很简单，但很繁琐。最糟糕的是，每个新操作和每个新派生类都需要修改层次结构中的每个类：这种双重分派技术具有高度侵入性。理想情况下，我更希望有一个简单的 intercept(Shape&,Shape&) 函数，并为特定形状所需组合指定重写器。这是可能的 [Pirkelbauer,2009]，但在 C++11 中不行。

## 第 22.3.1 节 双重分派

双重分派的笨拙并不会使它所试图解决的问题变得不那么重要。想要一个依赖于两个（或更多）操作数类型的操作（例如 intersect(x,y)）并不罕见。变通方法比比皆是。例如，求矩形的交集既简单又高效。因此，对于许多应用，人们发现为每个形状定义一个“边界框”，然后在边界框上计算交集就足够了。例如：

```cpp
class Shape {
public:
    virtual Rectangle box() const = 0;
    // the rectangle encloses the shape
    // ...
};
class Circle : public Shape {
public:
    Rectangle box() const override;
    // ...
};
class Triangle : public Shape {
public:
    Rectangle box() const override;
    // ...
};
```

```cpp
bool intersect(const Rectangle&, const Rectangle&);
// simple to calculate
```

```cpp
bool intersect(const Shape& s1, const Shape& s2)
{
    return intersect(s1.box(), s2.box());
}
```

另一种技术是为类型组合预先计算查找表 [Stroustrup,1994]：

```cpp
bool intersect(const Shape& s1, const Shape& s2)
{
    auto i = index(typeid(s1), typeid(s2));
    return intersect_tbl[i](s1, s2);
}
```

这一思想的变体被广泛使用。许多变体使用存储在对象中的预计算值来加速类型识别（§27.4.2）。

## 22.3.2 访问者

访问者模式 [Gamma,1994] 是对虚函数和重写器指数级增长以及（过于）简单的双重分派技术令人不快的侵入性的部分解决方案。

考虑如何将两个（或更多）操作应用于类层次结构中的每个类。基本上，我们将对节点层次结构和操作层次结构进行双重分派，以为正确的节点选择正确的操作。这些操作称为访问者；这里它们在派生自 Visitor 类的类中定义。节点是一个类层次结构，其中包含一个接受 Visitor& v 的虚函数 accept()。在本例中，我使用一个描述语言构造的 Node 层次结构，这在基于抽象语法树（AST）的工具中很常见：

```cpp
class Visitor;
class Node {
public:
    virtual void accept(Visitor&) = 0;
};
class Expr : public Node {
public:
    void accept(Visitor&) override;
};
class Stmt : public Node {
public:
    void accept(Visitor&) override;
};
```

到目前为止一切顺利：Node 层次结构只是提供了一个虚函数 accept()，它接受一个 Visitor& 参数，表示应对给定类型的 Node 执行什么操作。

我在这里不使用 const，因为一般来说，来自 **Visitor** 的操作可能会更新被“访问”的 Node 或 Visitor 本身。

现在，Node 的 accept() 执行双重分派技巧，并将 Node 本身传递给 Visitor 的 accept()：

```cpp
void Expr::accept(Visitor& v) { v.accept(*this); }
```

```cpp
void Stmt::accept(Visitor& v) { v.accept(*this); }
```

Visitor 声明了一组操作：

```cpp
class Visitor {
public:
    virtual void accept(Expr&) = 0;
    virtual void accept(Stmt&) = 0;
};
```

然后，我们可以通过派生自 **Visitor** 并重写其 accept() 函数来定义操作集。

例如：

```cpp
class Do1_visitor : public Visitor {
public:
    void accept(Expr&) { cout << "do1 to Expr\n"; }
    void accept(Stmt&) { cout << "do1 to Stmt\n"; }
};
```

```cpp
class Do2_visitor : public Visitor {
public:
    void accept(Expr&) { cout << "do2 to Expr\n"; }
    void accept(Stmt&) { cout << "do2 to Stmt\n"; }
};
```

我们可以通过创建一个指针对的 vector 来测试，以确保使用运行时类型解析：

```cpp
void test(Expr& e, Stmt& s)
{
    vector<pair<Node*, Visitor*>> vn { {&e,&do1}, {&s,&do1}, {&e,&do2}, {&s,&do2} };
    for (auto p : vn)
        p.first->accept(*p.second);
}
```

我们得到：

- do1 to Expr
- do1 to Stmt
- do2 to Expr
- do2 to Stmt

与简单的双重分派不同，访问者模式在现实世界编程中被大量使用。它的侵入性仅算轻微（accept() 函数），并且基本思想有许多变体被使用。然而，许多针对类层次结构的操作很难表达为访问者。例如，一个需要访问图中多个不同类型节点的操作无法轻易地实现为访问者。因此，我认为访问者模式是一种不优雅的变通方法。存在替代方案，例如 [Solodkyy,2012]，但在纯 C++11 中不行。

C++ 中大多数访问者的替代方案都基于显式迭代同质数据结构（例如，vector 或包含指向多态类型指针的节点图）的思想。

在每个元素或节点处，可以调用虚函数来执行所需操作，或者可以应用一些基于存储数据的优化（例如，参见 §27.4.2）。

## 22.4 构造与析构

类对象不仅仅是一块内存区域（§6.4）。类对象由其构造函数从“原始内存”构建而来，并在执行其析构函数时恢复为“原始内存”。构造是自底向上的，析构是自顶向下的，并且类对象在其已被构造或析构的范围内是一个对象。这一顺序是必要的，以确保对象不会在初始化之前被访问。通过“巧妙”的指针操作过早或乱序访问基对象和成员对象是不明智的（§17.2.3）。构造和析构的顺序反映在 RTTI、异常处理（§13.3）和虚函数（§20.3.2）的规则中。

依赖构造和析构顺序的细节是不明智的，但你可以通过在对象尚未完整时调用虚函数、dynamic_cast（§22.2）或 typeid（§22.5）来观察该顺序。在构造函数中的这样一个时刻，对象的（动态）类型仅反映到目前为止已构造的内容。例如，如果 §22.2.2 中层次结构里 Component 的构造函数调用了一个虚函数，它将调用为 Storable 或 Component 定义的版本，而不会调用来自 Receiver、Transmitter 或 Radio 的版本。在构造的那个时刻，该对象还不是一个
