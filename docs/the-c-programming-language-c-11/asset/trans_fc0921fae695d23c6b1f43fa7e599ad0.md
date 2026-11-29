

移动赋值的定义使用 **swap()** 来转移为元素分配的任何内存的所有权。没有类型为 **T** 的对象需要销毁：`vector_base` 处理内存，并将关于类型为 **T** 的对象的问题留给 `vector`。

给定 `vector_base`，`vector` 可以这样定义：

```cpp
template<class T, class A = allocator<T> >
class vector {
    vector_base<T,A> vb;        // The data is here
    void destroy_elements();
public:
    using size_type = unsigned int;

    explicit vector(size_type n, const T& val = T(), const A& = A());

    vector(const vector& a);            // copy constructor
    vector& operator=(const vector& a); // copy assignment

    vector(vector&& a);                 // move constructor
    vector& operator=(vector&& a);      // move assignment

    ~vector() { destroy_elements(); }

    size_type size() const { return vb.space-vb.elem; }
    size_type capacity() const { return vb.last-vb.elem; }

    void reserve(size_type);            // increase capacity

    void resize(size_type, T = {});     // change the number of elements
    void clear() { resize(0); }         // make the vector empty
    void push_back(const T&);           // add an element at the end

    // ...
};

template<class T, class A>
void vector<T,A>::destroy_elements()
{
    for (T* p = vb.elem; p!=vb.space; ++p)
        p->~T();                        // destroy element (§17.2.4)
    vb.space=vb.elem;
}
```

`vector` 析构函数会为每个元素显式调用 **T** 析构函数。这意味着，如果元素析构函数抛出异常，`vector` 销毁将失败。如果在由异常引起的栈展开期间发生这种情况，并且调用了 **terminate()**（§13.5.2.5），这可能是一场灾难。在正常销毁的情况下，从析构函数抛出异常通常会导致资源泄漏，以及依赖对象合理行为的代码出现不可预测的行为。没有真正好的方法来防止析构函数抛出的异常，因此如果元素析构函数抛出异常，库不做任何保证（§13.2）。

现在，构造函数可以简单地定义为：

```cpp
template<class T, class A>
vector<T,A>::vector(size_type n, const T& val, const A& a)
    :vb(a,n)      // allocate space for n elements
{
    uninitialized_fill(vb.elem,vb.elem+n,val); // make n copies of val
}
```

为该构造函数实现的简化也适用于每个涉及初始化或分配的 vector 操作。例如，拷贝构造函数主要区别在于使用 uninitialized_copy() 而不是 uninitialized_fill()：

```cpp
template<class T, class A>
vector<T,A>::vector(const vector<T,A>& a)
    :vb(a.alloc,a.size())
{
    uninitialized_copy(a.begin(),a.end(),vb.elem);
}
```

这种构造函数风格依赖于语言的基本规则：当从构造函数抛出异常时，已经完全构造的子对象（包括基类）将被正确销毁（§13.3）。uninitialized_fill() 算法及其同类算法（§13.6.1）为部分构造的序列提供了等效的保证。

移动操作更加简单：

```cpp
template<class T, class A>
vector<T,A>::vector(vector<T,A>&& a)
    :vb(move(a.vb))      // transfer ownership
{
}
```

vector_base 的移动构造函数会将参数的表示设置为“空”。对于移动赋值，我们必须处理目标的旧值：

```cpp
vector<T,A>& vector<T,A>::operator=(vector<T,A>&& a)      // move assignment
{
    clear();         // destroy elements
    swap(*this,a);   // transfer ownership
}
```

严格来说，clear() 是多余的，因为我可以假设右值 a 会在赋值后立即被销毁。但是，我不知道是否有程序员在玩弄 `std::move()` 的花招。

## 13.6.3 赋值

与往常一样，赋值与构造的区别在于必须处理旧值。首先考虑一种直接的实现：

```cpp
template<class T, class A>
vector<T,A>& vector<T,A>::operator=(const vector& a) // offers the strong guarantee (§13.2)
{
    vector_base<T,A> b(a.alloc, a.size()); // get memory
    uninitialized_copy(a.begin(),a.end(),b.elem); // copy elements
    destroy_elements(); // destroy old elements
    swap(vb,b); // transfer ownership
    return *this; // implicitly destroy the old value
}
```

这个 vector 赋值提供了强保证，但它重复了构造函数和析构函数中的大量代码。我们可以避免重复：

```cpp
template<class T, class A>
vector<T,A>& vector<T,A>::operator=(const vector& a) // offers the strong guarantee (§13.2)
{
    vector temp (a); // copy allocator
    std::swap(*this,temp); // swap representations
    return *this;
}
```

旧元素由 temp 的析构函数销毁，用于保存它们的内存由 temp 的 vector_base 析构函数释放。

标准库 swap()（§35.5.2）之所以对 vector_base 有效，是因为我们定义了 vector_base 的移动操作供 swap() 使用。

两个版本的性能应该是等价的。本质上，它们只是指定同一组操作的两种不同方式。然而，第二种实现更简短，并且不会复制相关 vector 函数的代码，因此以这种方式编写赋值操作应该更不容易出错，并带来更简单的维护。

请注意，我没有测试自赋值，例如 v=v。这个 = 的实现是先构造一个副本，然后交换表示。这显然能正确处理自赋值。我决定，在罕见的自赋值情况下测试所带来的效率提升，远不及在为不同 vector 赋值的常见情况下所付出的代价。

无论哪种情况，都缺少两个潜在的重要优化：

- [1] 如果被赋值的 vector 的容量足够大，可以容纳要赋值的 vector，则不需要分配新内存。
- [2] 元素赋值可能比元素销毁后跟元素构造更高效。

实现这些优化，我们得到：

```cpp
template<class T, class A>
vector<T,A>& vector<T,A>::operator=(const vector& a) // optimized, basic guarantee (§13.2) only
{
    if (capacity() < a.size()) { // allocate new vector representation:
        vector temp (a); // copy allocator
        swap(*this,temp); // swap representations
        return *this; // implicitly destroy the old value
    }

    if (this == &a) return *this;          // optimize self assignment

    size_type sz = size();
    size_type asz = a.size();
    vb_alloc = a.vb_alloc;                 // copy the allocator
    if (asz < sz) {
        copy(a.begin(),a.begin()+asz,vb.elem);
        for (T* p = vb.elem+asz; p!=vb.space; ++p)
            p->~T();                       // destroy surplus elements (§16.2.6)
    }
    else {
        copy(a.begin(),a.begin()+asz,vb.elem);
        uninitialized_copy(a.begin()+asz,a.end(),vb.space); // construct extra elements
    }
    vb.space = vb.elem+asz;
    return *this;
}
```

这些优化并非没有代价。显然，代码的复杂度要高得多。这里，我也测试了自赋值。但是，我这样做主要是为了展示如何做，因为在这里它只是一个优化。

copy() 算法（§32.5.1）不提供强异常安全保证。因此，如果在 copy() 期间 T::operator=() 抛出异常，被赋值的 vector 不必是被赋值 vector 的副本，也不必保持不变。例如，前五个元素可能是被赋值 vector 中元素的副本，其余元素保持不变。另一个合理的情况是，某个元素——即在 T::operator=() 抛出异常时正在被复制的元素——最终的值既不是旧值，也不是被赋值 vector 中对应元素的副本。但是，如果 T::operator=() 在抛出异常之前将其操作数保持在有效状态（如其应有），则 vector 仍处于有效状态——即使这不是我们希望的状态。

标准库 vector 赋值提供了最后一种实现的（较弱的）基本异常安全保证——以及其潜在的性能优势。如果你需要一个在抛出异常时保持 vector 不变的赋值操作，你必须要么使用提供强保证的库实现，要么提供你自己的赋值操作。例如：

```cpp
template<class T, class A>
void safe_assign(vector<T,A>& a, const vector<T,A>& b) // simple a = b
{
    vector<T,A> temp(b);         // copy the elements of b into a temporary
    swap(a,temp);
}
```

或者，我们可以简单地使用按值传递（§12.2）：

```cpp
template<class T, class A>
void safe_assign(vector<T,A>& a, vector<T,A> b) // simple a = b (note: b is passed by value)
{
    swap(a,b);
}
```

我永远无法决定这个最后的版本是简单优美，还是对于真正的（可维护的）代码来说太过巧妙。

