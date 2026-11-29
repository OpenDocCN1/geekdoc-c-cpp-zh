
形状。这在[Pirkelbauer,2009]中是可能的，但在C++11中不行。
双重分发的笨拙并不会使其试图解决的问题变得不那么重要。想要一个操作，例如intersect(x,y)，其行为取决于两个（或多个）操作数的类型，这并不罕见。变通方法多如牛毛。例如，查找矩形的交集既简单又高效。因此，对于许多应用，人们发现为每个形状定义一个“边界框”，然后在边界框上计算交集就足够了。例如：

```cpp
class Shape {
public:
    virtual Rectangle box() const = 0;  // the rectangle encloses the shape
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
bool intersect(const Rectangle&, const Rectangle&);  // simple to calculate

bool intersect(const Shape& s1, const Shape& s2)
{
    return intersect(s1.box(),s2.box());
}
```

另一种技术是为类型组合预先计算查找表[Stroustrup,1994]:

```cpp
bool intersect(const Shape& s1, const Shape& s2)
{
    auto i = index(typeid(s1),typeid(s2));
    return intersect_tbl[i](s1,s2);
}
```

此想法的变体被广泛使用。许多变体使用存储在对象中的预计算值来加速类型识别（§27.4.2）。

## 22.3.2 访问者

访问者模式[Gamma,1994]是虚函数和重载函数指数级增长以及（过于）简单的双重分发技术带来的不愉快侵入性的部分解决方案。

考虑如何将两个（或多个）操作应用到类层次结构中的每个类。基本上，我们将对节点层次结构和操作层次结构进行双重分发，以便为正确的节点选择正确的操作。这些操作称为访问者；在这里，它们定义在从类Visitor派生的类中。节点是带有虚函数accept()的类层次结构，该函数接受Visitor&。在本示例中，我使用描述语言构造的节点层次结构，这在基于抽象语法树（AST）的工具中很常见：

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

到目前为止，一切都好：Node层次结构仅提供一个虚函数accept()，它接受一个Visitor&参数，表示应该对给定类型的Node执行什么操作。

我在这里没有使用const，因为一般来说，来自访问者的操作可能会更新被访问的'visited'或访问者本身。

现在，Node的accept()执行双重分发技巧，并将Node本身传递给访问者的accept()：

```cpp
void Expr::accept(Visitor& v) { v.accept(*this); }
void Stmt::accept(Visitor& v) { v.accept(*this); }
```

访问者声明了一组操作：

```cpp
class Visitor {
public:
    virtual void accept(Expr&) = 0;
    virtual void accept(Stmt&) = 0;
};
```

然后我们可以通过从Visitor派生并重写其accept()函数来定义操作集。例如：

```cpp
class Do1_visitor : public Visitor {
    void accept(Expr&) { cout << "do1 to Expr\n"; }
    void accept(Stmt&) { cout << "do1 to Stmt\n"; }
};
```

```cpp
class Do2_visitor : public Visitor {
    void accept(Expr&) { cout << "do2 to Expr\n"; }
    void accept(Stmt&) { cout << "do2 to Stmt\n"; }
};
```

我们可以通过创建指针对的向量来进行测试，以确保使用运行时类型解析：

```cpp
void test(Expr& e, Stmt& s)
{
vector<pair<Node*,Visitor*>> vn = {{&e,&do1}, {&s,&do1}, {&e,&do2}, {&s,&do2}};
for (auto p : vn)
p.first->accept(*p.second);
}
```

我们得到：

- 对Expr执行do1
- 对Stmt执行do1
- 对Expr执行do2
- 对Stmt执行do2

与简单的双重分发相比，访问者模式在实际编程中被广泛使用。它只有轻微的侵入性（accept函数），并且基本思想的许多变体都在使用。然而，类层次结构中的许多操作很难表示为访问者。例如，需要访问图中不同类型的多个节点的操作不能简单地实现为访问者。因此，我认为访问者模式是一种不优雅的变通方法。存在替代方案，例如[Solodkyy,2012]，但不在标准C++11中。

C++中大多数访问者的替代方案都基于对同构数据结构（例如，包含指向多态类型指针的节点向量或图）进行显式迭代的思想。在每个元素或节点上，调用虚函数可以执行所需操作，或者可以应用基于存储数据的某些优化（例如，参见§27.4.2）。

## 22.4 构造和析构

类对象不仅仅是一块内存区域（§6.4）。类对象由其构造函数从“原始内存”构建而成，并在其析构函数执行时恢复为“原始内存”。构造是自底向上的，析构是自顶向下的，类对象在多大程度上是一个对象，取决于它已被构造或析构的程度。这种顺序是必要的，以确保对象在初始化之前不会被访问。试图通过“巧妙”的指针操作提前或乱序访问基对象和成员对象是不明智的（§17.2.3）。构造和析构的顺序体现在RTTI、异常处理（§13.3）和虚函数（§20.3.2）的规则中。

依赖构造和析构顺序的细节是不明智的，但你可以通过在对象不完整的点上调用虚函数、dynamic_cast（§22.2）或typeid（§22.5）来观察该顺序。在构造函数中的这样一个点上，对象的动态类型仅反映迄今已构造的内容。例如，如果§22.2.2层次结构中Component的构造函数调用一个虚函数，它将调用为Storable或Component定义的版本，但不会调用来自Receiver、Transmitter或Radio的版本。在构造的那个点上，对象尚不是Radio。同样，从析构函数调用虚函数将仅反映尚未销毁的内容。最好在构造和析构期间避免调用虚函数。

## 22.5 类型识别

dynamic_cast运算符满足大部分关于运行时对象类型信息的需求。重要的是，它确保使用它编写的代码能正确地与程序员明确提及的类所派生的类一起工作。因此，dynamic_cast以类似于虚函数的方式保持灵活性和可扩展性。

然而，有时了解对象的确切类型是至关重要的。例如，我们可能想知道对象的类名或其布局。typeid运算符通过产生表示其操作数类型的对象来服务于此目的。如果typeid()是一个函数，其声明将类似于这样：

```cpp
class type_info;
const type_info& typeid(expression); // pseudo declaration
```

也就是说，typeid()返回对名为type_info的标准库类型的引用，该类型定义在<typeinfo>中：

- 以类型名作为其操作数，typeid(type_name)返回一个表示type_name的type_info的引用；type_name必须是一个完全定义的类型（§8.2.2）。
- 以表达式作为其操作数，typeid(expr)返回一个表示expr所表示的对象类型的type_info的引用；expr必须引用一个完全定义的类型（§8.2.2）。如果expr的值为nullptr，typeid(expr)抛出一个std::bad_typeid。

typeid()可以查找由引用或指针引用的对象的类型：

```cpp
void f(Shape& r, Shape* p)
{
    typeid(r); // type of the object referred to by r
    typeid(*p); // type of the object pointed to by p
    typeid(p); // type of the pointer, that is, Shape* (uncommon, except as a mistake)
}
```

如果typeid()的操作数是值为nullptr的多态类型的指针或引用，typeid()抛出一个std::bad_typeid。如果typeid()的操作数具有非多态类型或不是左值，则结果在编译时确定，而不计算操作数表达式。

如果由解引用指针或对多态类型的引用所表示的对象，则返回的type_info是该对象的最派生类的类型，即定义对象时使用的类型。例如：

```cpp
struct Poly { // polymorphic base class
    virtual void f();
    // ...
};

struct Non_poly { /* ... */ }; // no virtual functions

struct D1
: Poly { /* ... */ };
struct D2
: Non_poly { /* ... */ };
```
