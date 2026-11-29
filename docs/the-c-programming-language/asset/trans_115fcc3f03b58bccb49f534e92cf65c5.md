

```
template<class T>
Matrix<T>& Matrix<T>::operator=(Matrix&& a)    // move assignment
{
  swap(dim, a.dim);    // swap representations
  swap(elem, a.elem);
  return *this;
}
```

移动构造函数和移动赋值接受非常量（右值）引用参数：它们可以，而且通常会写入其参数。然而，移动操作的参数必须始终处于析构函数能够处理的状态（并且最好能以非常廉价且简单的方式处理）。

对于资源句柄，移动操作通常比复制操作简单得多、高效得多。特别是，移动操作通常不抛出异常；它们不获取资源或执行复杂操作，因此不需要这样做。在这一点上，它们与许多复制操作不同（§17.5）。

编译器如何知道何时可以使用移动操作而不是复制操作？在少数情况下，例如返回值，语言规则规定它可以（因为下一个动作被定义为销毁该元素）。然而，一般来说，我们必须通过给出右值引用参数来告诉它。例如：

```
template<class T>
void swap(T& a, T& b)    // “perfect swap” (almost)
{
  T tmp = std::move(a);
  a = std::move(b);
  b = std::move(tmp);
}
```

move() 是一个标准库函数，返回指向其参数的右值引用（§35.1）：move(x) 的意思是“给我一个指向 x 的右值引用”。也就是说，std::move(x) 并不移动任何东西；相反，它允许用户移动 x。如果 move() 曾被称为 rval() 会更好，但 move() 这个名字用于此操作已经多年了。

标准库容器具有移动操作（§3.2、§35.1），其他标准库类型也是如此，例如 pair（§5.4.3、§34.2.4.1）和 unique_ptr（§5.2.1、§34.3.1）。此外，向标准库容器插入新元素的操作，例如 insert() 和 push_back()，有接受右值引用的版本（§7.7.2）。最终结果是，标准容器和算法提供的性能比它们不得不复制时所能达到的性能更好。

如果我们尝试交换没有移动构造函数的类型的对象会怎样？我们会复制并付出代价。一般来说，程序员有责任避免过多的复制。判断什么是多余的、什么是必要的，是编译器的工作。要为你自己的数据结构获得从复制到移动的优化，你必须提供移动操作（显式或隐式；参见 §17.6）。

内置类型（如 int 和 double）被认为具有只是复制的移动操作。像往常一样，你必须小心包含指针的数据结构（§3.3.1）。特别是，不要假设被移动后的指针会被设置为 nullptr。

拥有移动操作会影响从函数返回大型对象的惯用法。考虑：

```cpp
Matrix operator+(const Matrix& a, const Matrix& b)
    // res[i][j] = a[i][j]+b[i][j] for each i and j
{
    if (a.dim()[0]!=b.dim()[0] || a.dim()[1]!=b.dim()[1])
        throw std::runtime_error("unequal Matrix sizes in +");

    Matrix res(a.dim()[0], a.dim()[1]);
    constexpr auto n = a.size();
    for (int i = 0; i < n; ++i)
        res.elem()[i] = a.elem()[i]+b.elem()[i];
    return res;
}
```

Matrix 具有移动构造函数，因此“按值返回”既简单高效，又“自然”。没有移动操作，我们就会遇到性能问题，并且必须求助于变通方法。我们可能会考虑：

```cpp
Matrix& operator+(const Matrix& a, const Matrix& b) // beware!
{
    Matrix& res = *new Matrix; // allocate on free store
    // res[i][j] = a[i][j]+b[i][j] for each i and j
    return res;
}
```

在 operator+() 中使用 new 并不明显，并且迫使 + 的使用者处理棘手的内存管理问题：

- 由 new 创建的对象如何被删除？
- 我们需要垃圾回收器吗？
- 我们应该使用 Matrix 池而不是通用的 new 吗？
- 我们需要使用引用计数的 Matrix 表示吗？
- 我们应该重新设计 Matrix 加法的接口吗？
- operator+() 的调用者必须记得删除结果吗？
- 如果计算抛出异常，新分配的内存会怎样？

这些替代方案都不优雅，也不通用。

## 17.6 生成默认操作

编写常规操作（例如复制和析构函数）可能既繁琐又容易出错，因此编译器可以根据需要为我们生成它们。默认情况下，一个类提供：

- 默认构造函数：X()
- 复制构造函数：X(const X&)
- 复制赋值：X& operator=(const X&)
- 移动构造函数：X(X&&)
- 移动赋值：X& operator=(X&&)
- 析构函数：~X()

默认情况下，如果程序使用了这些操作中的每一个，编译器都会生成它。然而，如果程序员通过定义一个或多个这些操作来接管控制权，相关操作的生成会被抑制：

- 如果程序员为类声明了任何构造函数，则不会为该类生成默认构造函数。
- 如果程序员为类声明了复制操作、移动操作或析构函数，则不会为该类生成任何复制操作、移动操作或析构函数。

不幸的是，第二条规则只是不完全执行：为了向后兼容，即使定义了析构函数，也会生成复制构造函数和复制赋值。然而，这种生成在 ISO 标准中已被弃用（§iso.D），你应该预期现代编译器会对此发出警告。

如有必要，我们可以明确说明哪些函数会被生成（§17.6.1），哪些不会（§17.6.4）。

### 17.6.1 显式默认

由于本来默认的操作的生成可能被抑制，因此必须有一种方法重新获得默认操作。此外，有些人即使不需要完整的操作列表，也更愿意在程序文本中看到完整的操作列表。例如，我们可以写：

```cpp
class gslice {
    valarray<size_t> size;
    valarray<size_t> stride;
    valarray<size_t> d1;
public:
    gslice() = default;
    gslice(size_t) = default;
    gslice(const gslice&) = default;
    gslice(gslice&&) = default;
    gslice& operator=(const gslice&) = default;
    gslice& operator=(gslice&&) = default;
    // ...
};
```

std::gslice 实现的这一片段（§40.5.6）等价于：

```cpp
class gslice {
    valarray<size_t> size;
    valarray<size_t> stride;
    valarray<size_t> d1;
public:
    // ...
};
```

我更喜欢后者，但我能理解在由经验较少的 C++ 程序员维护的代码库中使用前者的意义：你看不到的东西，你可能会忘记。

使用 default 总是比编写你自己对默认语义的实现更好。有人认为写点东西总比什么都不写更好，可能会写：

```cpp
class gslice {
    valarray<size_t> size;
    valarray<size_t> stride;
    valarray<size_t> d1;
public:
    // ...
    gslice(const gslice& a);
};
```

```cpp
gslice::gslice(const gslice& a)
    : size(a.size),
      stride(a.stride),
      d1(a.d1)
{
}
```

这不仅冗长，使 `gslice` 的定义更难阅读，而且还会带来出错的机会。例如，我可能会忘记复制其中一个成员，而让它被默认初始化（而不是被复制）。此外，当用户提供函数时，编译器不再知道该函数的语义，一些优化会被抑制。对于默认操作，这些优化可能是显著的。

### 17.6.2 默认操作

每个生成操作的默认含义（在编译器生成它时实现）是将该操作应用于类的每个基类和**非静态**数据成员。也就是说，我们得到逐成员复制、逐成员默认构造等。例如：

```cpp
struct S {
    string a;
    int b;
};

S f(S arg)
{
    S s0 {};    // default construction: {"",0}
    S s1 {s0};  // copy construction
    s1 = arg;   // copy assignment
    return s1;  // move construction
}
```

`s1` 的复制构造复制 `s0.a` 和 `s0.b`。`s1` 的 `return` 移动 `s1.a` 和 `s1.b`，使 `s1.a` 成为空字符串，而 `s1.b` 保持不变。

注意，内置类型的被移动对象的值保持不变。这是编译器能做的最简单、最快的事情。如果我们希望对类的某个成员做其他事情，我们就必须为该类编写移动操作。

默认的被移动状态是指默认析构函数和默认复制赋值能够正确工作的状态。并不保证（也不要求）对被移动对象执行任意操作都能正确工作。如果你需要更强的保证，请编写你自己的操作。

