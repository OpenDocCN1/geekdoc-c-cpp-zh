
## 17.6.3 使用默认操作

本节通过几个示例展示拷贝、移动和析构函数在逻辑上是如何关联的。如果它们不关联，那些一想就明显的错误将不会被编译器捕获。

### 17.6.3.1 默认构造函数

考虑：

```
struct X {
    X(int); // require an int to initialize an X
};
```

通过声明一个需要整数参数的构造函数，程序员明确指出用户需要提供一个 int 来初始化 X。如果我们允许生成默认构造函数，那条简单的规则就会被违反。我们有：

```
X a (1); // OK
X b {}; // error: no default constructor
```

如果我们也需要默认构造函数，可以定义一个，或者声明希望由编译器生成默认构造函数。例如：

```
struct Y {
    string s;
    int n;
    Y(const string& ss); // initialize Y with a string
    Y() = default; // allow default initialization with the default meaning
};
```

默认（即生成的）默认构造函数会对每个成员执行默认构造。在这里，Y() 将 s 设置为空字符串。内置成员的“默认初始化”会使该成员未初始化。唉！希望有编译器警告。

### 17.6.3.2 维持不变式

通常，一个类会有一个不变式。如果是这样，我们希望拷贝和移动操作能维持它，并且析构函数释放涉及的任何资源。不幸的是，编译器在每种情况下都无法知道程序员认为什么是不变式。考虑一个有些牵强的例子：

```
struct Z { // If invariant:
    int my_favorite; // my favorite is the index of my favorite element of elem
    vector<int> elem; // largest points to the element with the highest value in elem
    int my_favorite;
    int* largest;
};
```

程序员在注释中陈述了一个不变式，但编译器不读注释。此外，程序员没有留下关于如何建立和维护该不变式的提示。特别是，没有声明构造函数或赋值运算符。该不变式是隐式的。结果是，Z 可以使用默认操作进行拷贝和移动：

```
Z v0; // no initialization (oops! possibility of undefined values)
Z val {{1,2,3},1,&val[2]}; // OK, but ugly and error-prone
Z v2 = val; // copies: v2.largest_points into val
Z v3 = move(val); // moves: val.elem becomes empty; v3.my_favorite is out of range
```

这是一团糟。根本问题是 Z 设计糟糕，因为关键信息“隐藏”在注释中，或者完全缺失。生成默认操作的规则是启发式的，旨在捕获常见错误，并鼓励对构造、拷贝、移动和销毁采取系统化的方法。尽可能

- [1] 在构造函数中建立不变式（包括可能的资源获取）。
- [2] 使用拷贝和移动操作维护不变式（使用通常的名称和类型）。
- [3] 在析构函数中执行所需的任何清理（包括可能的资源释放）。

### 17.6.3.3 资源不变式

不变式最关键和最明显的用途之一与资源管理相关。考虑一个简单的 Handle：

```
template<class T> class Handle {
    T* p;
public:
    Handle(T* pp):p(pp) { }
    T& operator*() { return *p; }
    ~Handle() { delete p; }
};
```

其思想是：给定一个指向使用 new 分配的对象的指针来构造一个 Handle。Handle 提供对所指对象的访问，并最终删除该对象。例如：

```
void f1()
{
    Handle<int> h (new int(99));
    // ...
}
```

Handle 声明了一个带参数的构造函数；这抑制了默认构造函数的生成。这是件好事，因为默认构造函数可能会让 Handle<T>::p 保持未初始化：

```
void f2()
{
    Handle<int> h; // error: no default constructor
    // ...
}
```

没有默认构造函数使我们免于使用随机内存地址进行 delete 的可能性。

此外，Handle 声明了一个析构函数：这抑制了拷贝和移动操作的生成。同样，这使我们免于一个棘手的问题。考虑：

```
void f3()
{
    Handle<int> h1 (new int(7));
    Handle<int> h2 (h1);        // error: no copy constructor
    ...
}
```

如果 Handle 有一个默认拷贝构造函数，h1 和 h2 都会拥有该指针的副本，并且都会删除它。结果将是未定义的，并且很可能是灾难性的（§3.3.1）。注意：拷贝操作的生成只是被不推荐，而不是被禁止，所以如果你忽略警告，可能会让这个示例通过编译器。一般来说，如果一个类有指针成员，默认的拷贝和移动操作应被视为可疑。如果该指针成员表示所有权，成员逐个拷贝是错误的。如果该指针成员不表示所有权且成员拷贝是合适的，显式 =default 和注释很可能是个好主意。

如果我们想要拷贝构造，可以定义类似这样的东西：

```
template<class T>
class Handle {
    // ...
    Handle(const T& a) :p(new T(a)) { }    // clone
};
```

### 17.6.3.4 部分指定的不变式

依赖不变式但仅通过构造函数或析构函数部分表达它们的棘手示例较少见，但并非没有。考虑：

```
class Tic_tac_toe {
public:
    Tic_tac_toe():pos(9) { }    // always 9 positions

    Tic_tac_toe& operator=(const Tic_tac_toe& arg)
    {
        for(int i = 0; i<9; ++i)
            pos.at(i) = arg.pos.at(i);
        return *this;
    }

    // ... other operations ...

private:
    enum State { empty, nought, cross };
    vector<State> pos;
};
```

据报这是真实程序的一部分。它使用“魔法数字”9 来实现拷贝赋值，该赋值访问其参数 arg 而不检查参数是否实际上有九个元素。此外，它显式实现了拷贝赋值，但没有实现拷贝构造函数。这不是我认为的好代码。

我们定义了拷贝赋值，因此也必须定义析构函数。该析构函数可以 =default，因为它只需要确保成员 pos 被销毁，即使没有定义拷贝赋值，也会自动完成。此时，我们注意到用户定义的拷贝赋值本质上就是默认情况下会得到的那个，因此我们也可以将其 =default。为完整起见添加一个拷贝构造函数，我们得到：

```
class Tic_tac_toe {
public:
    Tic_tac_toe(): pos{9} {} // always 9 positions
    Tic_tac_toe(const Tic_tac_toe&) = default;
    Tic_tac_toe& operator=(const Tic_tac_toe&) = default;
    Tic_tac_toe() = default;

    // ... other operations ...

    enum State { empty, nought, cross };
private:
    vector<State> pos;
};
```

看到这里，我们意识到这些 =default 的净效果只是消除了移动操作。这是我们想要的吗？可能不是。当我们将拷贝赋值设为 =default 时，我们消除了对魔法常数 9 的糟糕依赖。除非目前为止未提及的 Tic_tac_toe 的其他操作也“硬编码了魔法数字”，否则我们可以安全地添加移动操作。最简单的方法是删除显式的 =default，然后我们会发现 Tic_tac_toe 实际上是一个非常普通的类型：

```
class Tic_tac_toe {
public:
    // ... other operations ...
    enum State { empty, nought, cross };
private:
    vector<State> pos{9}; // always 9 positions
};
```

从这个以及其他定义了“奇怪组合”的默认操作的示例中，我得出的一个结论是：我们应该对这类类型高度怀疑：它们的不规则性往往隐藏着设计缺陷。对于每个类，我们应该问：

- [1] 是否需要默认构造函数（因为默认构造函数不充分，或已被另一个构造函数抑制）？
- [2] 是否需要析构函数（例如，因为某些资源需要释放）？
- [3] 是否需要拷贝操作（因为默认拷贝语义不充分，例如，因为该类旨在作为基类，或因为它包含必须由类删除的对象指针）？
- [4] 是否需要移动操作（因为默认语义不充分，例如，因为空对象没有意义）？

特别是，我们永远不应该孤立地只考虑其中一个操作。
