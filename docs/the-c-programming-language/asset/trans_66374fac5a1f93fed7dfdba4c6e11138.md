
## 22.2 对象 I/O

```cpp
template<typename T>
T* get_val(Io_obj* p)
{
    if (auto pp = dynamic_cast<Io<T>*>(p))
        return &pp->val;
    return nullptr;
}
```

user() 函数现在变为：

```cpp
void user()
{
    // ... open file assumed to hold shapes, and attach ss as an istream for that file ...

    unique_ptr<Io_obj> p {get_obj(ss)}; // read object from stream

    if (auto sp = get_val<Shape>(p.get())) {
        sp->draw();  // use the Shape
        // ...
    }
    else {
        // ... oops: cope with non-shape in Shape file ...
    }
}
```

这个简单的对象 I/O 系统并不能做到任何人曾经想要的一切，但它几乎可以写在一页纸上，而且关键机制有很多用途。它是以类型安全的方式通过通信信道传输任意对象的系统的“接收端”的蓝图。更一般地，这些技术可用于根据用户提供的字符串调用函数，并通过运行时类型识别发现的接口来操作未知类型的对象。

一般来说，这种对象 I/O 系统的发送方部分也会使用 RTTI。考虑：

```cpp
class Face : public Shape {
public:
    Shape* outline;
    array<Shape*> eyes;
    Shape* mouth;

    // ...
};
```

为了正确写出 outline 指向的 Shape，我们需要弄清楚它是哪种 Shape。这是 typeid()（§22.5）的工作。一般来说，我们还必须保留一个（指针，唯一标识符）对的表，以便能够传输链接的数据结构，并避免重复由多个指针（或引用）指向的对象。

### 22.3 双重分派与访问者

经典面向对象编程基于：仅给定指向接口（基类）的指针或引用时，根据对象的动态类型（最派生类的类型）选择虚函数。特别地，C++ 一次只能对一个类型执行这种运行时查找（也称为动态分派）。在这方面，C++ 类似于 Simula 和 Smalltalk，以及较新的语言，如 Java 和 C#。不能根据两个动态类型选择函数可能是一个严重限制。此外，虚函数必须是成员函数。这意味着，如果不修改提供接口的基类以及所有应受影响的派生类，我们就不能向类层次结构添加虚函数。这也可能是一个严重问题。本节描述这些问题的基本变通方法：

-   §22.3.1 双重分派展示了如何根据两个类型选择虚函数。
-   §22.3.2 访问者展示了如何使用双重分派向类层次结构添加多个函数，而层次结构中只需增加一个虚函数。

这些技术的大多数现实示例出现在我们处理数据结构时，例如向量、图或指向多态类型对象的指针。在这种情况下，对象的实际类型（例如向量元素或图节点）只能通过（隐式或显式地）检查基类提供的接口来动态获知。

### 22.3.1 双重分派

考虑如何根据两个参数选择函数。例如：

```cpp
void do_something(Shape& s1, Shape& s2)
{
    if (s1.intersect(s2)) {
        // the two shapes overlap
    }
    // ...
}
```

我们希望它能适用于以 Shape 为根的类层次结构中的任意两个类，例如 Circle 和 Triangle。

基本策略是执行一次虚函数调用，为 s1 选择正确的函数，然后再执行第二次调用，为 s2 选择正确的函数。为简化起见，我将省略两个形状是否实际相交的计算，只写出选择正确函数的代码骨架。首先，我们定义带有相交函数的 Shape：

```cpp
class Circle;
class Triangle;

class Shape {
public:
    virtual bool intersect(const Shape&) const =0;
    virtual bool intersect(const Circle&) const =0;
    virtual bool intersect(const Triangle&) const =0;
};
```

接下来，我们需要定义 Circle 和 Triangle 来覆盖这些虚函数：

```cpp
class Circle : public Shape {
public:
    bool intersect(const Shape&) const override;
    virtual bool intersect(const Circle&) const override;
    virtual bool intersect(const Triangle&) const override;
};

class Triangle : public Shape {
public:
    bool intersect(const Shape&) const override;
    virtual bool intersect(const Circle&) const override;
    virtual bool intersect(const Triangle&) const override;
};
```

现在每个类都可以处理 Shape 层次结构中的所有可能类，因此我们只需决定对每个组合应做什么。

```cpp
bool Circle::intersect(const Shape &) const { return s.intersect(this); }
bool Circle::intersect(const Circle&) const { cout <<"intersect(circle,circle)\n"; return true; }
bool Circle::intersect(const Triangle&) const { cout <<"intersect(circle,triangle)\n"; return true; }

bool Triangle::intersect(const Shape&) const { return s.intersect(this); }
bool Triangle::intersect(const Circle&) const { cout <<"intersect(triangle,circle)\n"; return true; }
bool Triangle::intersect(const Triangle&) const { cout <<"intersect(triangle,triangle)\n"; return true; }
```

这里有趣的函数是 Circle::intersect(const Shape&) 和 Triangle::intersect(const Shape&)。它们需要处理 Shape& 参数，因为该参数必须引用一个派生类。技巧就是简单地以相反的顺序对参数进行虚调用。这样之后，我们就进入了四个能够实际执行相交计算的函数之一。

我们可以通过创建一个由所有 Shape* 值对组成的 vector，并对它们调用 intersect() 来测试这一点：

```cpp
void test(Triangle& t, Circle& c)
{
    vector<pair<Shape*,Shape*>> vs { {&t,&t}, {&t,&c}, {&c,&t}, {&c,&c} };
    for(auto p : vs)
        p.first->intersect(p.second);
}
```

使用 Shape* 可确保我们依赖类型的运行时解析。我们得到：

```
intersect(triangle,triangle)
intersect(triangle,circle)
intersect(circle,triangle)
intersect(circle,circle)
```

如果你认为这很优雅，那你需要提高标准，但它确实完成了任务。随着类层次结构增长，对虚函数的需求呈指数级增长。在大多数情况下这是不可接受的。将其扩展到三个或更多参数很简单，但很繁琐。最糟糕的是，每个新操作和每个新派生类都需要修改层次结构中的每个类；这种双重分派技术侵入性很强。理想情况下，我更希望有一个简单的 intercept(Shape&,Shape&) 函数，并为特定形状所需组合指定重写函数。这是可能的 [Pirkelbauer,2009]，但在 C++11 中不行。

双重分派的笨拙并不会使其试图解决的问题变得不那么重要。想要一个依赖于两个（或更多）操作数类型的操作（例如 intersect(x,y)）并不罕见。变通方法很多。例如，求矩形的交集简单且高效。因此，对于许多应用，人们发现为每个形状定义一个“包围盒”，然后在包围盒上计算交集就足够了。例如：

```cpp
class Shape {
public:
    virtual Rectangle box() const = 0; // the rectangle encloses the shape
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

bool intersect(const Rectangle& s1, const Rectangle& s2) { // simple to calculate

bool intersect(const Shape& s1, const Shape& s2)
{
    return intersect(s1.box(),s2.box());
}
```

另一种技术是为类型组合预计算查找表 [Stroustrup,1994]：

```cpp
bool intersect(const Shape& s1, const Shape& s2)
{
    auto i = index(type_id(s1),type_id(s2));
    return intersect_tbl[i](s1,s2);
}
```

这一思想的变体被广泛使用。许多变体使用存储在对象中的预计算值来加速类型识别（§27.4.2）。

### 22.3.2 访问者

访问者模式 [Gamma,1994] 是对虚函数和重写函数的指数级增长，以及（过于）简单的双重分派技术令人不快的侵入性的一种部分解决方案。

考虑如何将两个（或更多）操作应用于类层次结构中的每个类。基本上，我们将对节点层次结构和操作层次结构进行双重分派，以为正确的节点选择正确的操作。这些操作称为访问者；它们在这里定义于
