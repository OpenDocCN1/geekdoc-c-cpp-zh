

v3.resize(100, No_default(2)); // add 100 copies of No_default(2)
v3.resize(200); // error: tries to add 100 No_default()s

析构函数问题更难解决。基本上，我们需要处理一件非常尴尬的事情：在存在析构函数和异常的情况下，一个由一些已初始化数据和一些未初始化数据组成的数据结构。到目前为止，我们一直竭力避免未初始化数据以及通常伴随它的编程错误。现在——作为 `Vector` 的实现者——我们必须面对这个问题，以便我们——作为 `Vector` 的用户——在应用程序中不必面对它。

### 18.2.1 分配器

首先，我们需要找到一种方法，在操作未初始化存储时正确地完成构造和销毁。幸运的是，标准库提供了一个名为 `allocator` 的类，它提供未初始化内存。一个稍微简化的版本如下：

```cpp
template<typename T>
class allocator {
public:
...
T* allocate(int n); // allocate space for n objects of type T
void deallocate(T* p, int n); // deallocate n objects of type T starting at p
};
```

不出所料，`allocator` 正是我们实现 `Vector<T>::reserve()` 所需要的。我们首先给 `Vector` 添加一个分配器参数：

```cpp
template<Element T, typename A = allocator<T>>
class Vector {
A alloc; // use allocate to handle memory for elements
...
};
```

标准库的分配器模型基于一种名为 `pmr` (_多态内存资源_) 的类型，它是我们 `allocator` 的泛化。如果你觉得需要比运算符 `new` 使用的默认分配器更高级的东西，请查阅它。

除了提供一个 `allocator` —— 并且默认使用标准分配器而非 `new` —— 之外，一切都与以前一样。作为 `Vector` 的用户，我们可以忽略分配器，直到我们发现自己需要一个以不寻常方式为其元素管理内存的 `Vector`。作为 `Vector` 的实现者，以及试图理解基本问题和学习基本技术的学生，我们必须了解 `Vector` 如何处理未初始化内存，并向其用户呈现正确构造的对象。受影响的唯一代码是直接处理内存的 `Vector` 成员函数，例如 `Vector<T>::reserve()`：

```cpp
template<Element T, Allocator A>
void Vector<T,A>::reserve(int newalloc)
{
    if (newalloc<=space) // never decrease allocation
        return;
    T* p = alloc.allocate(newalloc); // allocate new space
    uninitialized_move(elem,&elem[sz],p); // move elements into uninitialized space
    destroy(elem,space); // destroy old elements
    alloc.deallocate(elem,capacity()); // deallocate old space
    elem = p;
    space = newalloc;
}
```

我们通过在未初始化空间中构造副本然后销毁原件的方式，将元素移动到新空间。我们不能使用赋值，因为对于 string 等类型，赋值假设目标区域已被初始化。我们使用标准库函数 uninitialized_move() 将元素移动到新分配的空间：uninitialized_move(b,e,p) 将范围 [b:e) 中的元素移动到范围 [p+p-(e-b)) 中。我们使用标准库函数 destroy() 来调用旧副本的析构函数；destroy(b,e) 会为范围 [b:e) 中的元素调用析构函数。在第 21 章中，我们展示了许多在半开区间上运行的更多算法，例如 [b:e)。

```cpp
template<Element T, Allocator A> void Vector<T,A>::push_back(const T& val)
{
    reserve((space==0) ? 8 : 2*space); // get more space
    construct_at(&elem[sz],val); // add val at end
    ++sz; // increase the size
}
```

这使用了标准库函数 construct_at()，在未初始化空间的正确位置构造新元素。

同样，Vector<T,A>::resize() 也并不太难：

```cpp
template<Element T, Allocator A> void Vector<T,A>::resize(int newsize, T val = T())
{
    reserve(newsize);
    if (sz<newsize)
        uninitialized_fill(&elem[sz],&elem[newsize],val); // initialize added elements to val
    if (newsize<sz)
        destroy(&elem[newsize],&elem[sz]); // destroy surplus original elements
    sz = newsize;
}
```

请注意，由于某些类型没有默认构造函数，我们再次提供提供一个值作为新元素初始值的选项。uninitialized_fill() 是 uninitialized_move() 的“表亲”，它反复赋予单个值，而不是从一系列元素中移动。

这里的另一件新事是，在缩小 Vector 时销毁“多余元素”。可以把析构函数看作将类型化对象转回“原始内存”。相反，构造函数将“原始内存”转变为类型化对象。

“摆弄分配器”是相当高级且棘手的内容。在你准备成为专家之前，请不要碰它。

## 18.3 范围检查和异常

我们审视目前的 Vector，发现（恐惧的是）访问没有进行范围检查。operator[] 的实现很简单：

```cpp
template<Element T, Allocator A>
T& Vector<T,A>::operator[](int n)
{
    return elem[n];
}
```

那么，考虑：

```cpp
Vector<int> v(100);
v[-200] = v[200];        // oops!
for (int i = cin>>i; )
    v[i] = 99;            // maul an arbitrary memory location
```

这段代码可以编译和运行，访问不属于我们 Vector 的内存。这可能意味着大麻烦！在实际程序中，这样的代码是不可接受的。让我们尝试改进我们的 Vector 来解决这个问题。最简单的方法是添加一个名为 at() 的检查访问操作：

```cpp
struct out_of_range { /* ... */ };   // class used to report range access errors

template<Element T, Allocator A = allocator<T>>
class Vector {
    // ...
    T& at(int n);                    // checked access
    const T& at(int n) const;        // checked access

    T& operator[](int n);            // unchecked access
    const T& operator[](int n) const; // unchecked access
    // ...
};
```

```cpp
template<Element T, Allocator A>
T& Vector<T,A>::at(int n)
{
    if (n<0 || sz<=n)
        throw out_of_range();
    return elem[n];
}
```

```cpp
template<Element T, Allocator A>
T& Vector<T,A>::operator[](int n)     // as before
{
    return elem[n];
}
```

有了这个，我们可以编写：

```cpp
void print_some(Vector<int>& v)
{
    int i = -1;
    while(cin>>i && i!=-1)
    try {
        cout << "v[" << i << "]=" << v.at(i) << "\n";
    }
    catch(out_of_range) {
        cout << "bad index: " << i << "\n";
    }
}
```

在这里，我们使用 at() 来获取经过范围检查的访问，并在发生非法访问时捕获 out_of_range。

一般思路是：当我们知道索引有效时使用 [] 下标，而当索引可能超出范围时使用 at()。

显然，这些范围检查只有在 Vector 的 size() 合理时才有意义。Vector(–100) 怎么样？这说不通，我们“忘记”检查 Vector 构造函数的 size 参数。然而，我们的构造函数使用了 new T[s]，而 new 会测试其 size 参数，–100 会导致它抛出 bad_array_new_length 异常。标准库 vector 对什么是合理有自己的看法，并会抛出 length_error。我们可以为 Vector 做同样的事：

```cpp
int reasonable_size = std::numeric_limits<int>::max(); // largest int (possibly 2'147'483'647)

template<Element T>
explicit Vector(int s) :sz(s), elem(new T[s]), space(s)
{
    if (!(0<s && s<reasonable_size))
        throw std::length_error("size too large for Vector");
    for (int i=0; i<sz; ++i)
        elem[i]=T(); // elements are initialized
}
```

### 18.3.1 旁注：设计考量

目前为止一切良好，但我们为什么不直接在 operator[]() 中添加范围检查呢？嗯，std::vector 提供了检查过的 at() 和潜在未检查的 operator[]()，如这里所示。让我们尝试解释这如何说得通。基本上有四个论点：
- [1] 兼容性：在 C++ 有异常之前很久，人们就一直在使用未检查的下标。
- [2] 效率：你可以在一个最快的未检查访问运算符之上构建一个检查访问运算符，但你不能在一个检查访问运算符之上构建一个最快的访问运算符。
- [3] 约束：在某些环境中，异常是不可接受的。
- [4] 可选检查：标准实际上并没有说你不能对 vector 进行范围检查，所以如果你想要检查，请使用一个进行检查的实现，例如来自 PPP_support 的实现，但最好是由你的标准库提供商支持的实现。

