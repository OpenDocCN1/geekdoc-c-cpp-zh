
“资源获取即初始化”技术（§13.3）可用于减少必须编写的代码量，并使代码风格更加规范。在这种情况下，**vector** 所需的关键资源是用于保存其元素的内存。通过提供一个辅助类来表示被 **vector** 使用的内存概念，我们可以简化代码并降低意外忘记释放内存的可能性：

```cpp
template<class T, class A = allocator<T>>
struct vector_base { // memory structure for vector
    A alloc; // allocator
    T* elem; // start of allocation
    T* space; // end of element sequence, start of space allocated for possible expansion
    T* last; // end of allocated space

    vector_base(const A& a, typename A::size_type n)
        : alloc(a), elem(alloc.allocate(n)), space(elem + n), last(elem + n) { }

    ~vector_base() { alloc.deallocate(elem, last - elem); }

    vector_base(const vector_base&) = delete; // no copy operations
    vector_base& operator=(const vector_base&) = delete;

    vector_base(vector_base&&); // move operations
    vector_base& operator=(vector_base&&);
};
```

只要 **elem** 和 **last** 正确，**vector_base** 就可以被销毁。类 **vector_base** 处理的是类型 T 的内存，而不是类型 T 的对象。因此，**vector_base** 的用户必须在分配的内存空间中显式构造所有对象，并在销毁 **vector_base** 本身之前销毁在 **vector_base** 中构造的所有对象。

**vector_base** 专门设计为 **vector** 实现的一部分。由于预测一个类在哪里以及如何被使用总是很困难的，因此我确保 **vector_base** 不能被复制，并且 **vector_base** 的移动会正确转移分配给元素的内存所有权：

```cpp
template<class T, class A>
vector_base<T, A>::vector_base(vector_base&& a)
    : alloc(a.alloc),
      elem(a.elem),
      space(a.space),
      last(a.space)
{
    a.elem = a.space = a.last = nullptr; // No longer owns any memory
}

template<class T, class A>
vector_base<T, A>& vector_base<T, A>::operator=(vector_base&& a)
{
    swap(*this, a);
    return *this;
}
```

移动赋值的这个定义使用 **swap()** 来转移为元素分配的内存的所有权。这里没有类型 T 的对象需要销毁：**vector_base** 处理内存，并将类型 T 对象的问题留给 **vector**。

给定 **vector_base**，**vector** 可以定义如下：

```cpp
template<class T, class A = allocator<T>>
class vector {
    vector_base<T, A> vb; // the data is here
    void destroy_elements();

public:
    using size_type = unsigned int;

    explicit vector(size_type n, const T& val = T(), const A& = A());

    vector(const vector& a); // copy constructor
    vector& operator=(const vector& a); // copy assignment

    vector(vector&& a); // move constructor
    vector& operator=(vector&& a); // move assignment

    ~vector() { destroy_elements(); }

    size_type size() const { return vb.space - vb.elem; }
    size_type capacity() const { return vb.last - vb.elem; }

    void reserve(size_type); // increase capacity

    void resize(size_type, T = {}); // change the number of elements
    void clear() { resize(0); } // make the vector empty
    void push_back(const T&); // add an element at the end

    // ...
};

template<class T, class A>
void vector<T, A>::destroy_elements()
{
    for (T* p = vb.elem; p != vb.space; ++p)
        p->~T(); // destroy element (§17.2.4)
    vb.space = vb.elem;
}
```

**vector** 的析构函数显式为每个元素调用 T 的析构函数。这意味着如果元素析构函数抛出异常，**vector** 的销毁将失败。如果这种情况发生在由异常引起的栈展开期间并调用了 **terminate()**（§13.5.2.5），那就是一场灾难。在正常销毁的情况下，从析构函数抛出异常通常会导致资源泄漏以及依赖于对象合理行为的代码不可预测的行为。没有什么真正的好方法来防御从析构函数抛出的异常，因此如果元素析构函数抛出异常，库不作任何保证（§13.2）。

现在构造函数可以简单地定义为：

```cpp
template<class T, class A>
vector<T, A>::vector(size_type n, const T& val, const A& a)
    : vb(a, n) // allocate space for n elements
{
    uninitialized_fill(vb.elem, vb.elem + n, val); // make n copies of val
}
```

为此构造函数实现的简化也延伸到处理初始化或分配的每个 **vector** 操作。例如，拷贝构造函数主要不同之处在于使用 `uninitialized_copy()` 而不是 `uninitialized_fill()`：

```cpp
template<class T, class A>
vector<T, A>::vector(const vector<T, A>& a)
    : vb(a.alloc, a.size())
{
    uninitialized_copy(a.begin(), a.end(), vb.elem);
}
```

这种构造函数风格依赖于基本语言规则：当从构造函数抛出异常时，已经完全构造的子对象（包括基类）将被正确销毁（§13.3）。`uninitialized_fill()` 算法及其近亲（§13.6.1）为部分构造的序列提供等效的保证。

移动操作甚至更简单：

```cpp
template<class T, class A>
vector<T, A>::vector(vector&& a)
    : vb(move(a.vb)) // move constructor
{
} // transfer ownership
```

**vector_base** 的移构造函数会将参数的表示设置为“空”。

对于移动赋值，我们必须处理目标旧值：

```cpp
template<class T, class A>
vector<T, A>& vector<T, A>::operator=(vector&& a) // move assignment
{
    clear(); // destroy elements
    swap(*this, a); // transfer ownership
}
```

严格来说，`clear()` 是多余的，因为我可以假设右值 `a` 在赋值后立即被销毁。然而，我不知道是否有程序员在折腾 `std::move()`。

## 13.6.3 赋值

通常，赋值与构造的不同之处在于必须处理旧值。首先考虑一种直接的实现：

```cpp
template<class T, class A>
vector<T, A>& vector<T, A>::operator=(const vector& a) // offers the strong guarantee (§13.2)
{
    vector_base<T> b(alloc(a.size())); // get memory
    uninitialized_copy(a.begin(), a.end(), b.elem); // copy elements
    destroy_elements(); // destroy old elements
    swap(vb, b); // transfer ownership
    return *this; // implicitly destroy the old value
}
```

此 vector 赋值提供了强保证，但它重复了很多来自构造函数和析构函数的代码。我们可以避免重复：

```cpp
template<class T, class A>
vector<T, A>& vector<T, A>::operator=(const vector& a) // offers the strong guarantee (§13.2)
{
    vector temp(a); // copy allocator
    std::swap(*this, temp); // swap representations
    return *this;
}
```

旧元素由 temp 的析构函数销毁，用于保存它们的内存由 temp 的 vector_base 的析构函数释放。

标准库 swap()（§35.5.2）之所以对 vector_base 有效，是因为我们定义了 vector_base 的移动操作供 swap() 使用。

这两个版本的性能应该是等效的。本质上，它们只是指定相同操作集的不同方式。然而，第二个实现更短，并且没有复制相关 vector 函数的代码，因此以这种方式编写赋值应该更少出错并导致更简单的维护。

注意，我没有测试自我赋值，例如 v=v。这种 = 实现通过首先构造一个副本然后交换表示来工作。这显然正确处理了自我赋值。我决定，在罕见自我赋值情况下测试带来的效率提升，远远无法抵消其在分配不同 vector 的常见情况下带来的成本。

在其他情况下，缺少两个潜在的重要优化：

- 如果分配给目标的 vector 的容量足以容纳被分配的 vector，我们不需要分配新的内存。
- 元素赋值可能比先销毁元素再构造元素更高效。

实现这些优化，我们得到：

```cpp
template<class T, class A>
vector<T, A>& vector<T, A>::operator=(const vector& a) // optimized, basic guarantee (§13.2) only
{
    if (capacity() < a.size()) { // allocate new vector representation
        vector temp(a); // copy allocator
        swap(*this, temp); // swap representations
        return *this; // implicitly destroy the old value
    }
    // else: in-place assignment
    auto first = begin();
    auto last = end();
    std::copy(a.begin(), a.end(), first);
    // ... handle surplus elements or resize
    return *this;
}
```

