

### 17.8.1 Representation

在 §17.7 中，我们展示了一种简单、天真的改变大小的策略；即为新的元素数量分配空间，并将旧元素复制到新空间。但是，如果你经常调整大小，那效率低下。在实践中，如果我们改变一次大小，通常会多次这样做。特别是，我们很少只看到一次 push_back()。因此，我们可以通过预料到这种大小变化来优化程序。事实上，所有 vector 实现都会跟踪元素数量和为“未来扩展”保留的“空闲空间”数量。例如：

```cpp
class Vector {
  // ...
private:
  int sz;       // number of elements
  double* elem; // address of first element
  int space;    // number of elements plus “free space”/slots for new elements
};
```

我们可以这样图形化表示：

![](img/6af7720f6819df1efc73b9c641320024_517_0.png)

我们从 0 开始对元素编号，因此 sz（元素数量）指向最后一个元素之后的一个位置，而 space 指向最后一个已分配槽位之后的一个位置。所示的指针实际上是 elem+sz 和 elem+space。

当 Vector 首次构造时，space==sz；也就是说，没有“空闲空间”：

![](img/6af7720f6819df1efc73b9c641320024_517_1.png)

在开始改变元素数量之前，我们不会开始分配额外的槽位。通常，space==sz，因此除非使用 push_back()，否则没有内存开销。

Vector 的默认构造函数将其整数成员设置为 0，将其指针成员设置为 nullptr：

```cpp
Vector(): sz{0}, elem{nullptr}, space{0} {}
```

这给出了

![](img/6af7720f6819df1efc73b9c641320024_518_0.png)

那个超出末尾的元素完全是虚构的。默认构造函数不进行自由存储分配，且占用最小存储空间（但参见练习 16）。

请注意，我们的 Vector 说明了可用于实现标准 vector（和其他数据结构）的技术，但标准库实现被给予了相当大的自由度，因此你系统上的 std::vector 可能使用不同的技术。

### 17.8.2 reserve() 和 capacity()

当我们改变大小（即改变元素数量）时，最基本的操作是 Vector::reserve()。这是我们用来为新元素添加空间的操作：

```cpp
void Vector::reserve(int newalloc)
{
    if (newalloc <= space)        // never decrease allocation
        return;
    double * p = new double[newalloc]; // allocate new space
    for (int i = 0; i < sz; ++i)    // copy old elements
        p[i] = elem[i];
    delete[] elem;              // deallocate old space
    elem = p;
    space = newalloc;
}
```

请注意，我们不会初始化保留空间的元素。毕竟，我们只是在保留空间：使用该空间存放元素是 push_back() 和 resize() 的工作。

显然，Vector 中可用的空闲空间数量可能对用户有用，因此我们（像标准一样）提供一个成员函数来获取该信息：

```cpp
int Vector::capacity() const { return space; }
```

也就是说，对于名为 v 的 Vector，v.capacity()-v.size() 是我们可以 push_back() 到 v 而不导致重新分配的元素数量。

标准库 vector 永远不会隐式减少其分配。它假设如果我们曾经需要一定量的内存，那么我们很可能会再次需要。如果不需要，v.shrink_to_fit() 将把 capacity 减少到 size()。

### 17.8.3 resize()

有了 reserve()，为我们的 Vector 实现 resize() 就相当简单了。我们需要处理几种情况：

- 新大小大于旧分配。
- 新大小大于旧大小，但小于或等于旧分配。
- 新大小等于旧大小。
- 新大小小于旧大小。

让我们看看结果：

```cpp
void Vector::resize(int newsize)
// make the vector have newsize elements
// initialize each new element with the default value 0.0

{
    reserve(newsize);
    for (int i = sz; i < newsize; ++i)     // initialize new elements
        elem[i] = 0;
    sz = newsize;
}
```

我们让 reserve() 处理内存的艰苦工作。循环初始化新元素（如果有的话）。

我们在这里没有显式处理任何情况，但你仍然可以验证所有情况都被正确处理。

> TRY THIS
>
> 如果我们想让自己相信这个 resize() 是正确的，需要考虑（并测试）哪些情况？newsize == 0 呢？newsize == -77 呢？

### 17.8.4 push_back()

乍一看，push_back() 可能看起来实现起来很复杂，但有了 reserve() 它就很简单了：

```cpp
void Vector::push_back(double d)
// increase vector size by one; initialize the new element with d

{
    if (space == 0)             // start with space for 8 elements
        reserve(8);
    else if (sz == space)
        reserve(2 * space);     // get more space
    elem[sz] = d;             // add d at end
    ++sz;                     // increase the size (sz is the number of elements)
}
```

换句话说，如果没有备用空间，我们就将分配大小加倍。在实践中，这对绝大多数 vector 用途来说都是一个非常好的选择，也是大多数 std::vector 实现所采用的策略。

### 17.8.5 赋值

我们可以以几种不同的方式定义 vector 赋值。例如，我们本可以决定只有当涉及的两个向量具有相同数量的元素时，赋值才合法。

但是，在 §17.4 中我们决定 vector 赋值应具有一般且可以说是最明显的含义：赋值 v1=v2 之后，向量 v1 是 v2 的副本。考虑：

![](img/6af7720f6819df1efc73b9c641320024_520_0.png)

显然，我们需要像在 §17.4.2 中那样复制元素，但是 space 空间呢？我们会“复制”末尾的“空闲空间”吗？不会；新的 Vector 将获得元素的副本，但由于我们不知道新 Vector 将如何使用，因此不必在末尾添加额外空间：

![](img/6af7720f6819df1efc73b9c641320024_520_1.png)

最简单的实现如下：

- 为副本分配内存。
- 复制元素。
- 删除旧分配。
- 将 sz、elem 和 space 设置为新值。

像这样：

```cpp
Vector& Vector::operator=(const Vector& a)
// like copy constructor, but we must deal with old elements
{
    double* p = new double[a.sz];        // allocate new space
    for (int i = 0; i < a.sz; ++i)         // copy elements
        p[i] = a.elem[i];
    delete[] elem;                       // deallocate old space
    space = sz = a.sz;                   // set new size
    elem = p;                            // set new elements
    return *this;                        // return self-reference
}
```

按照惯例，赋值运算符返回对被赋值对象的引用。该表示法为 `this`，在 §15.8 中有说明。

这个实现是正确的，但仔细看看，我们会发现进行了大量冗余的分配和释放。如果我们赋值的目标 `Vector` 比被赋值的 `Vector` 拥有更多元素怎么办？如果我们赋值的目标 `Vector` 与被赋值的 `Vector` 拥有相同数量的元素怎么办？在许多应用中，后一种情况非常常见。在这两种情况下，我们都可以直接将元素复制到目标 `Vector` 已有的空间中：

```cpp
Vector& Vector::operator=(const Vector& a)
{
    if (this == &a)
        return *this;        // self-assignment, no work needed

    if (a.sz <= space) {       // enough space, no need for new allocation
        for (int i = 0; i < a.sz; ++i) // copy elements
            elem[i] = a.elem[i];
        sz = a.sz;
        return *this;
    }

    double* p = new double[a.sz];  // allocate new space
    for (int i = 0; i < a.sz; ++i)   // copy elements
        p[i] = a.elem[i];
    delete[] elem;                 // deallocate old space

    space = sz = a.sz;             // set new size
    elem = p;                      // set new elements
    return *this;                  // return a self-reference
}
```

在这里，我们首先测试自赋值（例如 `v=v`）；在这种情况下，我们什么都不做。该测试在逻辑上是冗余的，但有时是一个重要的优化。不过，它展示了 `this` 指针的一个常见用途：检查参数 `a` 是否与调用成员函数（这里是 `operator=()`）的对象是同一个对象。

请让自己相信，如果删除 `this==&a` 情况，这段代码实际上仍然有效。`a.sz<=space` 也只是一个优化。请让自己相信，如果删除 `a.sz<=space` 情况，这段代码实际上仍然有效。

## 17.9 目前为止的我们的 Vector

现在我们有了一个几乎真正的 `Vector` of `doubles`：

