
```cpp
void f()
{
    S2 y (x3);

    *y.p = 1;
    *x.p = 2;
    y.p.reset(new int[3]);
    *x.p = 4;
}
```

事实上，浅拷贝以及此类纠缠对象正是对垃圾回收产生需求的原因之一。纠缠对象会导致代码在没有某种形式垃圾回收（例如 shared_ptr）的情况下极难管理。

然而，shared_ptr 仍然是一个指针，因此我们不能孤立地考虑包含 shared_ptr 的对象。谁可以更新所指向的对象？如何更新？何时更新？如果我们在多线程系统中运行，访问共享数据是否需要同步？我们如何能确定？纠缠对象（这里由浅拷贝导致）是复杂性和错误的来源，而垃圾回收（任何形式）充其量只能部分解决这些问题。

注意，不可变的共享状态不是问题。除非我们比较地址，否则我们无法判断两个相等的值恰好是用一个副本还是两个副本表示的。这是一个有用的观察，因为许多副本永远不会被修改。例如，按值传递的对象很少被写入。这一观察引出了写时复制的概念。其思想是，副本在共享状态被写入之前实际上并不需要独立性，因此我们可以将共享状态的复制延迟到第一次写入之前。考虑：

```cpp
class Image {
public:
    // ...
    Image(const Image& a); // copy constructor
    // ...
    void write_block(Descriptor);
    // ...
private:
    Representation* clone(); // copy “rep”
    Representation* rep;
    bool shared;
};
```

假设 Representation 可能非常大，并且与测试一个 bool 相比，write_block() 的开销很高。那么，根据 Images 的使用方式，将拷贝构造函数实现为浅拷贝可能是有意义的：

```cpp
Image::Image(const Image& a) // do shallow copy and prepare for copy-on-write
    : rep(a.rep),
      shared(true)
{
}
```

我们通过在写入之前复制 Representation 来保护该拷贝构造函数的参数：

```cpp
void write_block(Descriptor d)
{
    if (shared) {
        rep = clone();          // Make a copy of *rep
        shared = false;         // No more sharing
    }
    // ... now we can safely write to our own copy of rep ...
}
```

与任何其他技术一样，写时复制并非万能药，但它可以有效地结合真正拷贝的简单性与浅拷贝的效率。

### 17.5.1.4 切片

指向派生类的指针会隐式转换为指向其公有基类的指针。当应用于拷贝操作时，这条简单而必要的规则（§3.2.4，§20.2）会给不小心的人设下陷阱。考虑：

```cpp
struct Base {
    int b;
    Base(const Base&);
    // ...
};

struct Derived : Base {
    int d;
    Derived(const Derived&);
    // ...
};

void naive(Base* p)
{
    Base b2 = *p;      // may slice: invokes Base::Base(const Base&)
    // ...
}

void user()
{
    Derived d;
    naive(&d);
    Base bb = d;    // slices: invokes Base::Base(const Base&), not Derived::Derived(const Derived&)
    // ...
}
```

变量 b2 和 bb 包含 d 的 **Base** 部分的副本，也就是 *d.b* 的副本。成员 *d.d* 不会被复制。这种现象称为切片。它可能正是你想要的（例如，参见 §17.5.1.2 中 D 的拷贝构造函数，我们在那里向基类传递选定的信息），但通常它是一个隐蔽的错误。如果你不希望发生切片，你有两个主要工具可以阻止它：

- 1. 禁止复制基类：使用 `delete` 删除拷贝操作（§17.6.4）。
- 2. 阻止将指向派生类的指针转换为指向基类的指针：将基类设为 `private` 或 `protected` 基类（§20.5）。

前者会使 `b2` 和 `bb` 的初始化成为错误；后者会使 `naive()` 的调用和 `bb` 的初始化成为错误。

### 17.5.2 移动

将值从 `a` 传递到 `b` 的传统方式是复制它。对于计算机内存中的整数来说，这几乎是唯一有意义的事情；这也是硬件用一条指令就能完成的事情。然而，从一般和逻辑的角度来看并非如此。考虑 `swap()` 交换两个对象的值的显而易见实现：

```cpp
template<class T>
void swap(T& a, T& b)
{
    const T tmp = a;    // put a copy of a into tmp
    a = b;              // put a copy of b into a
    b = tmp;            // put a copy of tmp into b
};
```

在初始化 `tmp` 之后，我们有了 `a` 的值的两个副本。在对 `a` 赋值之后，我们有了 `b` 的值的两个副本。在对 `b` 赋值之后，我们有了 `tmp` 的值的两个副本（也就是 `a` 的原始值）。然后我们销毁 `tmp`。这听起来工作量很大，而且确实可能如此。例如：

```cpp
void f(string& s1, string& s2,
       vector<string>& vs1, vector<string>& vs2,
       Matrix& m1, Matrix& m2)
{
    swap(s1,s2);
    swap(vs1,vs2);
    swap(m1,m2);
}
```

如果 `s1` 有一千个字符怎么办？如果 `vs2` 有一千个元素，每个元素又有一千个字符怎么办？如果 `m1` 是一个 1000*1000 的 `doubles` 矩阵怎么办？复制这些数据结构的代价可能相当大。事实上，标准库中的 `swap()` 一直经过精心设计，以避免对 `string` 和 `vector` 产生此类开销。也就是说，人们已经努力避免复制（利用 `string` 和 `vector` 对象实际上只是其元素句柄这一事实）。为了避免 `Matrixes` 的 `swap()` 出现严重性能问题，也必须做类似的工作。如果我们拥有的唯一操作是复制，那么对于大量不属于标准库的函数和数据结构，也必须做类似的工作。

根本问题是我们实际上根本不想进行任何复制：我们只是想交换一对值。

我们也可以从完全不同的角度来看待复制问题：我们通常不会复制实体物品，除非绝对必要。如果你想借我的手机，我会把手机递给你，而不是让你自己制作一份副本。如果我把车借给你，我会给你一把钥匙，你开着我的车离开，而不是开着你刚刚制作的我车的副本。一旦我把一个对象给了你，你就拥有它，而我就不再拥有。因此，我们会谈论“送出”、“移交”、“转移所有权”和“移动”实体对象。计算机中的许多对象更像实体对象（我们不会无端复制它们，而且复制成本相当高），而不像整数值（我们通常会复制整数值，因为复制比替代方案更简单、更便宜）。例如锁、套接字、文件句柄、线程、长字符串和大向量。

为了让用户避免复制的逻辑和性能问题，C++ 直接支持移动的概念以及复制的概念。特别地，我们可以定义移动构造函数和移动赋值，以移动而不是复制其参数。再次考虑 §17.5.1 中的简单二维 Matrix：

```cpp
template<class T>
class Matrix {
    std::array<int,2> dim;
    T* elem;    // pointer to sz elements of type T

    Matrix(int d1, int d2) :dim{d1,d2}, elem{new T[d1*d2]} {}
    int size() const { return dim[0]*dim[1]; }

    Matrix(const Matrix&);                // copy constructor
    Matrix(Matrix&&);                     // move constructor

    Matrix& operator=(const Matrix&);     // copy assignment
    Matrix& operator=(Matrix&&);          // move assignment

    ~Matrix(); // destructor
    // ...
};
```

&& 表示右值引用（§7.7.2）。

移动赋值背后的思想是将左值与右值分开处理：拷贝赋值和拷贝构造函数接受左值，而移动赋值和移动构造函数接受右值。对于返回值，会选择移动构造函数。

我们可以定义 Matrix 的移动构造函数，让它直接从源对象获取表示，并用一个空的 Matrix 替换它（销毁空 Matrix 的开销很低）。例如：

```cpp
template<class T>
Matrix<T>::Matrix(Matrix&& a)          // move constructor
    :dim{a.dim}, elem{a.elem}          // grab a's representation
{
    a.dim = {0,0};                     // clear a's representation
    a.elem = nullptr;
}
```

对于移动赋值，我们可以简单地执行一次交换。使用交换来实现移动赋值背后的思想是，源对象即将被销毁，因此我们可以直接让源对象的析构函数为我们完成必要的清理工作：
