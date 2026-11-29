

```cpp
struct D1 : B1 {
    using B1::B1;    // implicitly declares D1(int)
    int x {0};       // note: x is initialized
};

void test()
{
    D1 d {6}; // d.x is zero
}
```

通常最好避免耍小聪明，将继承构造函数的使用限制在不添加数据成员的简单情形中。

### 20.3.6 返回类型放宽

对于“重写函数的类型必须与其所重写的虚函数类型相同”这一规则，存在一种放宽。也就是说，如果原始返回类型是 B*，那么只要 B 是 D 的公有基类，重写函数的返回类型就可以是 D*。类似地，返回类型 B& 可以放宽为 D&。这有时称为协变返回规则。

这种放宽仅适用于指针或引用类型的返回类型，而不适用于诸如 unique_ptr (§5.2.1) 这样的“智能指针”。特别地，参数类型的规则没有类似的放宽，因为那会导致类型违例。

考虑一个表示不同种类表达式的类层次结构。除了用于操纵表达式的操作之外，基类 Expr 还将提供用于创建各种表达式类型的新表达式对象的功能：

```cpp
class Expr {
public:
    Expr();
    Expr(const Expr&);           // copy constructor
    virtual Expr* new_expr()=0;  // default constructor
    virtual Expr* clone()=0;
    // ...
};
```

其思想是，new_expr() 创建一个该表达式类型的默认对象，而 clone() 创建该对象的一个副本。二者都将返回某个从 Expr 派生的特定类的对象。它们绝不会仅仅返回一个“普通 Expr”，因为 Expr 被有意且恰当地声明为抽象类。

派生类可以重写 new_expr() 和/或 clone()，以返回其自身类型的对象：

```cpp
class Cond : public Expr {
public:
    Cond();
    Cond(const Cond&);
    Cond* new_expr() override { return new Cond(); }
    Cond* clone() override { return new Cond(*this); }
    // ...
};
```

这意味着，给定一个 `Expr` 类的对象，用户可以创建一个“完全相同类型”的新对象。例如：

```cpp
void user(Expr* p)
{
    Expr* p2 = p->new_expr();
    // ...
}
```

赋给 `p2` 的指针被声明为指向一个“普通 `Expr`”，但它将指向一个从 `Expr` 派生的类型的对象，例如 `Cond`。

`Cond::new_expr()` 和 `Cond::clone()` 的返回类型是 `Cond*` 而不是 `Expr*`。这使得可以克隆一个 `Cond` 而不丢失类型信息。类似地，派生类 `Addition` 会有一个返回 `Addition*` 的 `clone()`。例如：

```cpp
void user2(Cond* pc, Addition* pa)
{
    Cond* p1 = pc->clone();
    Addition* p2 = pa->clone();
    // ...
}
```

如果对一个 `Expr` 使用 `clone()`，我们只知道结果是一个 `Expr`：

```cpp
void user3(Cond* pc, Expr* pe)
{
    Cond* p1 = pc->clone();
    Cond* p2 = pe->clone();       // error: Expr::clone() returns an Expr*
    // ...
}
```

由于诸如 `new_expr()` 和 `clone()` 这样的函数是*虚*函数，并且它们（间接地）构造对象，因此它们常被称为*虚构造函数*。每个函数都简单地使用构造函数来创建一个合适的对象。

要创建一个对象，构造函数需要知道它将创建的对象的确切类型。因此，构造函数不能是*虚*的。此外，构造函数并不完全是普通函数。特别地，它与内存管理例程的交互方式不同于普通成员函数。因此，你不能取得指向构造函数的指针并将其传递给对象创建函数。

通过定义一个调用构造函数并返回已构造对象的函数，可以绕过这两个限制。这是幸运的，因为在不知道对象确切类型的情况下创建新对象通常很有用。`val_box_maker` (§21.2.4) 就是专门为此设计的一个类的示例。

## 20.4 抽象类

许多类类似于 `Employee` 类，它们本身有用，可作为派生类的接口，并且可作为派生类实现的一部分。对于这样的类，§20.3.2 中描述的技术已经足够。然而，并非所有类都遵循这种模式。有些类，例如 `Shape` 类，表示不能存在对象的抽象概念。`Shape` 只有作为某个从它派生的类的基类时才有意义。从无法为其虚函数提供合理定义这一事实可以看出这一点：

```cpp
class Shape {
public:
    virtual void rotate(int) { throw runtime_error("Shape::rotate"); }  // illegal
    virtual void draw() const { throw runtime_error("Shape::draw"); }
    // ...
};
```

试图创建这种未指定种类的形状是愚蠢的，但合法：

```cpp
Shape s;  // silly: "shapeless shape"
```

这很愚蠢，因为对 s 的每个操作都会导致错误。更好的替代方案是将 Shape 类的虚函数声明为纯虚函数。虚函数通过“伪初始化器” = 0 被“变为纯虚”：

```cpp
class Shape {        // abstract class
public:
    virtual void rotate(int) = 0;        // pure virtual function
    virtual void draw() const = 0;       // pure virtual function
    virtual bool is_closed() const = 0;  // pure virtual function
    // ...
    virtual ~Shape();                    // virtual
};
```

具有一个或多个纯虚函数的类是抽象类，并且不能创建该抽象类的对象：

```cpp
Shape s;  // error: variable of abstract class Shape
```

抽象类旨在作为通过指针和引用访问的对象的接口（以保持多态行为）。因此，抽象类通常拥有虚析构函数很重要（§3.2.4，§21.2.2）。由于抽象类提供的接口不能用于使用构造函数创建对象，因此抽象类通常没有构造函数。抽象类只能用作其他类的接口。例如：

```cpp
class Point { /* ... */ };

class Circle : public Shape {
public:
    void rotate(int) override { }
    void draw() const override;
    bool is_closed() const override { return true; }

    Circle(Point p, int r);
private:
    Point center;
    int radius;
};
```

未在派生类中定义的纯虚函数仍然是纯虚函数，因此该派生类也是抽象类。这使我们能够分阶段构建实现：

```cpp
class Polygon : public Shape {        // abstract class
public:
    bool is_closed() const override { return true; }
    // ... draw and rotate not overridden ...
};

Polygon b(p1,p2,p3,p4);            // error: declaration of object of abstract class Polygon
```

Polygon 仍然是抽象的，因为我们没有重写 draw() 和 rotate()。只有完成这些之后，我们才拥有一个可以从中创建对象的类：

```cpp
class Irregular_polygon : public Polygon
{
  list<Point> lp;
public:
    Irregular_polygon(initializer_list<Point>);

    void draw() const override;
    void rotate(int) override;
    // ...
};

Irregular_polygon poly(p1,p2,p3,p4);      // assume that p1 ... p4 are Points defined somewhere
```

抽象类提供接口而不暴露实现细节。例如，操作系统可能将其设备驱动的细节隐藏在抽象类之后：

```cpp
class Character_device {
public:
    virtual int open(int opt) = 0;
    virtual int close(int opt) = 0;
    virtual int read(char* p, int n) = 0;
    virtual int write(const char* p, int n) = 0;
    virtual int ioctl(int ...) = 0;              // device I/O control

    virtual ~Character_device() { }              // virtual destructor
};
```

然后，我们可以将驱动程序指定为从 Character_device 派生的类，并通过该接口操作各种驱动程序。

抽象类所支持的设计风格称为接口继承，与具有状态和/或已定义成员函数的基类所支持的实现继承相对。两种方法的组合是可能的。也就是说，我们可以定义和使用同时具有状态和纯虚函数的基类。然而，这种方法的混合可能会令人困惑，并需要格外小心。

随着抽象类的引入，我们拥有了使用类作为构建块以模块化方式编写完整程序的基本设施。

