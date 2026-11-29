

## 678 模板

### 第 23 章

仅当底层类型已知（§8.4）时，才允许在类外定义成员枚举。

通常，非类枚举的枚举器放置在枚举的作用域中；也就是说，对于成员枚举，枚举器位于其所属类的作用域中。

### 23.4.6 成员模板

类或类模板可以拥有自身即为模板的成员。这允许我们以令人满意的控制度和灵活性来表示相关类型。例如，复数最好表示为某个标量类型值的对：

```cpp
template<typename Scalar>
class complex {
    Scalar re, im;
public:
    complex() :re{}, im{} {} // 默认构造函数
    template<typename T>
    complex(T rr, T ii = 0) :re{rr}, im{ii} {}
    complex(const complex&) = default; // 拷贝构造函数
```

```cpp
    template<typename T>
    complex(const complex<T>& c) : re{c.real()}, im{c.imag()} { }
    // ...
};
```

这允许在复数类型之间进行数学上有意义的转换，同时禁止不期望的窄化转换（§10.5.2.6）：

```cpp
complex<float> cf; // 默认值
complex<double> cd {cf}; // 正常：使用从 float 到 double 的转换
complex<float> cf2 {cd}; // 错误：没有隐式的 double->float 转换
complex<float> cf3 {2.0,3.0}; // 错误：没有隐式的 double->float 转换
complex<double> cd2 {2.0f,3.0f}; // 正常：使用从 float 到 double 的转换

class Quad { // 无法转换为 int
};
complex<Quad> cq;
complex<int> ci {cq}; // 错误：没有从 Quad 到 int 的转换
```

基于 **complex** 的这个定义，当且仅当我们能从 T2 构造 T1 时，我们就能从 **complex<T2>** 或一对 T2 值构造出 **complex<T1>**。这似乎是合理的。

请注意，**complex<double>** 到 **complex<float>** 的窄化错误直到 **complex<float>** 的模板构造函数实例化时才会被发现，而且这仅仅是因为我在构造函数的成员初始化器中使用了 {} 初始化语法（§6.3.5）。该语法不允许窄化。

使用（旧的）() 语法可能会让我们暴露于窄化错误之下。例如：`template<typename Scalar>`

```cpp
class complex { // 旧风格
    Scalar re, im;
public:
    complex() :re(0), im(0) {}
    template<typename T>
    complex(T rr, T ii =0):re(rr), im(ii) {}
    complex(const complex&) = default; // 拷贝构造函数
```

```cpp
    template<typename T>
    complex(const complex<T>& c) : re(c.real()), im(c.imag()) {}
    // ...
};
```

```cpp
complex<float> cf4 {2.1,2.9}; // 糟糕！发生了窄化
complex<float> cf5 {cd}; // 糟糕！发生了窄化
```

我认为这是另一个要在初始化中一致使用 {} 符号的理由。

### 23.4.6.1 模板与构造函数

为了最大限度地减少混淆的机会，我显式添加了一个默认拷贝构造函数。省略它不会改变定义的含义：complex 仍然会得到一个默认拷贝构造函数。

出于技术原因，模板构造函数永远不会被用来生成拷贝构造函数，因此如果没有显式声明的拷贝构造函数，就会生成一个默认拷贝构造函数。

类似地，拷贝赋值、移动构造函数和移动赋值（§17.5.1，§17.6，§19.3.1）必须被定义为非模板运算符，否则将生成默认版本。

### 23.4.6.2 模板与 virtual

成员模板不能是虚函数。例如：

```cpp
class Shape {
    // ...
    template<typename T>
    virtual bool intersect(const T&) const =0; // 错误：虚函数模板
};
```

这必须是不合法的。如果允许这样做，实现虚函数的传统虚函数表技术（§3.2.3）将不再可用。每当有人使用新的参数类型调用 intersect() 时，链接器都必须为类 Shape 的虚函数表添加一个新条目。

以这种方式使链接器的实现复杂化被认为是不被接受的。特别是，处理动态链接需要与最常用方法截然不同的实现技术。

### 23.4.6.3 嵌套的使用

一般来说，尽可能保持信息的局部性是一个好主意。这样，名称更容易找到，也不太可能与程序中的其他内容发生干扰。这种思维方式导致类型被定义为成员。这样做通常是个好主意。然而，对于类模板的成员，我们必须考虑参数化是否适合成员类型。形式上，模板的成员依赖于模板的所有参数。在某些情况下，当成员的行为实际上没有使用每个模板参数时，这可能会产生不幸的副作用。一个著名的例子是链表的链接类型。考虑以下代码：

```cpp
template<typename T, typename Allocator>
class List {
private:
    struct Link {
        T val;
        Link* succ;
        Link* prev;
    };
    // ...
};
```

在这里，Link 是 List 的一个实现细节。因此，它似乎是最好定义在 List 作用域内甚至保持私有的一种类型的完美例子。这一直是一个流行的设计，并且通常运行得非常好。但令人惊讶的是，与使用非局部的 Link 类型相比，它可能会暗示性能开销。假设 Link 没有任何成员依赖于 Allocator 参数，并且我们需要 List<double, My_allocator> 和 List<double, Your_allocator>。现在 List<double, My_allocator>::Link 和 List<double, Your_allocator>::Link 是不同的类型，因此使用它们的代码不能（除非有巧妙的优化器）是相同的。也就是说，当 Link 仅使用 List 的两个模板参数中的一个时，使 Link 成为成员会导致一些代码膨胀。这引导我们考虑一种 Link 不是成员的设计：

```cpp
template<typename T, typename Allocator>
class List;

template<typename T>
class Link {
    friend class List;
    T val;
    Link* succ;
    Link* prev;
};

template<typename T, typename Allocator>
class List {
    // ...
};
```

我将 Link 的所有成员设为私有并授予 List 访问权限。除了让名称 Link 变为非局部外，这保留了 Link 是 List 实现细节的设计意图。

但如果嵌套类不被视为实现细节呢？也就是说，如果我们需要一个旨在供各种用户使用的关联类型时会怎样？考虑以下代码：

```cpp
template<typename T, typename A>
class List {
public:
    class Iterator {
        Link<T>* current_position;
    public:
        // ... 通常的迭代器操作 ...
    };
    Iterator<T,A> begin();
    Iterator<T,A> end();
    // ...
};
```

在这里，成员类型 List<T,A>::Iterator（显然）没有使用第二个模板参数 A。

然而，由于 Iterator 是一个成员，因此形式上依赖于 A（编译器不了解相反的情况），我们无法编写一个独立于如何使用分配器构造 List 来处理 List 的函数：

```cpp
void fct(List<int>::Iterator b, List<int>::Iterator e) // 错误：List 接受两个参数
{
    auto p = find(b,e,17);
    // ...
}

void user(List<int,My_allocator>& lm, List<int,Your_allocator>& ly)
{
    fct(lm.begin(),lm.end());
    fct(ly.begin(),ly.end());
}
```

相反，我们需要编写一个依赖于分配器参数的函数模板：

```cpp
template<typename A>
void fct(List<int,A>::Iterator b, List<int,A>::Iterator e)
{
    auto p = find(b,e,17);
    // ...
}
```

然而，这破坏我们的 user()：

```cpp
void user(List<int,My_allocator>& lm, List<int,Your_allocator>& ly)
{
    fct(lm.begin(),lm.end());
    fct(ly.begin(),ly.end()); // 错误：fct 接受 List<int,My_allocator>::Iterators
}
```

我们可以使 fct 成为模板并为每个分配器生成单独的实例。但是，这将为每次使用 Iterator 生成一个新的实例，因此这可能导致严重的代码膨胀 [Tsafrir,2009]。

