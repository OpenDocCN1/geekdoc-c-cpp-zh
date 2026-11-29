
Matrix_init<T,N> 简单地将 Matrix_init<T,N-1> 作为其成员类型：

```cpp
template<typename T, size_t N>
struct Matrix_init {
    using type = initializer_list<typename Matrix_init<T,N-1>::type>;
};
```

N==1 是特例。这就是我们到达（最深层嵌套）initializer_list<T> 的地方：

```cpp
template<typename T>
struct Matrix_init<T,1> {
    using type = initializer_list<T>;
};
```

为避免意外，我们将 N==0 定义为错误：

```cpp
template<typename T>
struct Matrix_init<T,0>; // undefined on purpose
```

现在我们可以完成接受 Matrix_initializer 的 Matrix 构造函数了：

```cpp
template<typename T, size_t N>
Matrix<T,N>::Matrix(Matrix_initializer<T,N> init)
{
    Matrix_impl::derive_extents(init,desc.extents); // deduce extents from initializer list (§29.4.4)
    elems.reserve(desc.size()); // make room for slices
    Matrix_impl::insert_flat(init,elems); // initialize from initializer list (§29.4.4)
    assert(elems.size()==desc.size());
}
```

为此，我们需要两个操作来递归遍历 Matrix<T,N> 的 initializer_list 树：

- derive_extents() 确定 Matrix 的形状：
  - 检查树确实是 N 层深
  - 检查每一行（子 initializer_list）具有相同数量的元素
  - 设置每一行的维度大小
- insert_flat() 将 initializer_list<T> 树的元素复制到 Matrix 的元素中。

从 Matrix 构造函数调用以初始化其 desc 的 derive_extents() 如下所示：

```cpp
template<size_t N, typename List>
array<size_t, N> derive_extents(const List& list)
{
    array<size_t, N> a;
    auto t = a.begin();
    add_extents<N>(list); // put extents from list into []
    return a;
}
```

你给它一个 initializer_list，它返回一个维度大小数组。

递归从 N 进行到最终的 1，此时 initializer_list 是 initializer_list<T>。

```cpp
template<class T, size_t N, typename I, typename List>
enable_if<(N>1), void> add_extents(I& first, const List& list)
{
    assert(check_non_jagged(list));
    first = list.size();
    add_extents<N-1>(++first, list.begin());
}
```

```cpp
template<class T, size_t N, typename I, typename List>
enable_if<(N==1), void> add_extents(I& first, const List& list)
{
    *first++ = list.size(); // We reached the deepest nesting
}
```

check_non_jagged() 函数检查所有行是否具有相同数量的元素：

```cpp
template<typename List>
bool check_non_jagged(const List& list)
{
    auto i = list.begin();
    for (auto j = i + 1; j != list.end(); ++j)
        if (i->size() != j->size())
            return false;
    return true;
}
```

我们需要 insert_flat() 接受一个可能嵌套的 initializer list，并将其元素作为 vector<T> 呈现给 Matrix<T>。它接受作为 Matrix_Initializer 传递给 Matrix 的 initializer_list，并将元素作为目标提供：

```cpp
template<typename T, typename Vec>
void insert_flat(initializer_list<T> list, Vec& vec)
{
    add_list(list.begin(), list.end(), vec);
}
```

不幸的是，我们无法依赖元素在内存中连续分配，因此需要通过一组递归调用来构建 vector。如果我们有一个 initializer_list 列表，我们递归遍历每一个：

```cpp
template<typename T, typename Vec> // nested initializer_lists
void add_list(const initializer_list<T>& first, const initializer_list<T>& last, Vec& vec)
{
    for (; first != last; ++first)
        add_list(first->begin(), first->end(), vec);
}
```

当我们到达一个具有非 initializer_list 元素的列表时，我们将这些元素插入到我们的 vector 中：

```cpp
template<typename T, typename Vec>
void add_list(const T& first, const T& last, Vec& vec)
{
    vec.insert(vec.end(), first, last);
}
```

我使用 vec.insert(vec.end(), first, last) 因为没有接受序列参数的 push_back()。

## 29.4.5 Matrix 访问

Matrix 提供按行、列、切片（§29.4.1）和元素（§29.4.3）的访问。row() 或 column() 操作返回 Matrix_ref<T,N-1>，带整数的 () 下标操作返回 T&，带切片的 () 下标操作返回 Matrix<T,N>。

只要 1<N，Matrix<T,N> 的行就是 Matrix_ref<T,N-1>：

```cpp
template<typename T, size_t N>
Matrix_ref<T,N-1> Matrix<T,N>::row(size_t n)
{
    assert(n < rows());
    Matrix_slice<N-1> row;
    Matrix_impl::slice_dim<0>(n, desc, row);
    return {row, data()};
}
```

我们需要针对 N==1 和 N==0 的特化：

```cpp
template<typename T>
T& Matrix<T,1>::row(size_t t)
{
    return elem[t];
}
```

```cpp
template<typename T>
T& Matrix<T,0>::row(size_t t) = delete;
```

选择 column() 本质上与选择 row() 相同。区别仅在于 Matrix_slice 的构造：

```cpp
template<typename T, size_t N>
Matrix_ref<T,N-1> Matrix<T,N>::column(size_t n)
{
    assert(n < cols());
    Matrix_slice<N-1> col;
    Matrix_impl::slice_dim<1>(n, desc, col);
    return {col, data()};
}
```

const 版本是等价的。

Requesting_element() 和 Requesting_slice() 是分别用于用一组整数进行下标订阅和用切片进行下标订阅的概念（§29.4.5）。它们检查一系列访问函数参数是否为适合用作下标的类型。

用整数进行下标订阅定义如下：

```cpp
template<typename T, size_t N>        // subscripting with integers
template<typename... Args>
    enable_if<Matrix_impl::Requesting_element<Args...>, T&>
    Matrix<T,N>::operator()(Args... args)
    {
        assert(Matrix_impl::check_bounds(desc, args...));
        return data() + desc(args...);
    }
```

check_bounds() 谓词检查下标数量是否等于维度数量，并且下标在范围内：

```cpp
template<size_t N, typename... Dims>
    bool check_bounds(const Matrix_slice<N>& slice, Dims... dims)
    {
        size_t indexes[N] {size_t(dims)...};
        return equal(indexes, indexes + N, slice.extents, less<size_t>{});
    }
```

Matrix 中元素的实际位置是通过调用 Matrix 的 Matrix_slice 的作为函数对象呈现的广义切片计算来计算的：desc(args...)。将其添加到数据的起始位置（data()），我们就得到了位置：

```cpp
return data() + desc(args...);
```

这将声明中最神秘的部分留到了最后。operator() 的返回类型规范如下所示：

```cpp
enable_if<Matrix_impl::Requesting_element<Args...>, T&>
```

因此，只要以下条件成立，返回类型就是 T&：

```cpp
Matrix_impl::Requesting_element<Args...>()
```

为真（§28.4）。这个谓词简单地检查每个下标是否可以转换为所需的 size_t，使用标准库谓词 is_convertible 的概念版本（§35.4.1）：

```cpp
template<typename... Args>
    constexpr bool Requesting_element()
    {
        return All(Convertible<Args, size_t>()...);
    }
```

All() 简单地将其谓词应用于可变模板的每个元素：

```cpp
constexpr bool All() { return true; }

template<typename... Args>
    constexpr bool All(bool b, Args... args)
    {
        return b && All(args...);
    }
```

使用谓词（Requesting_element）和 "隐藏" 在 Request 中的 enable_if() 的原因是为了在元素和切片下标运算符之间进行选择。切片下标运算符使用的谓词如下所示：

```cpp
template<typename... Args>
constexpr bool Requesting_slice()
{
    return All((Convertible<Args, size_t>() || Same<Args, slice>())...)
        && Some(Slice<Args>()...);
}
```

也就是说，如果至少有一个 slice 参数，并且所有参数要么可转换为 slice，要么可转换为 size_t，那么我们就有了可以用来描述 Matrix<T,N> 的东西：

```cpp
template<typename T, size_t N>    // subscribing with slices
template<typename... Args>
    enable_if<Matrix_impl::Requesting_slice<Args...>(), Matrix_ref<T,N>>
    Matrix<T,N>::operator()(const Args&... args)
{
    Matrix_slice<N> d;
    d.start = Matrix_impl::do_slice(desc, args...);
    return {d, data()};
}
```

Matrix_slice 中表示为 extents 和 strides 并用于切片下标订阅的切片的计算如下：

```cpp
template<size_t N, const Matrix_slice<N>& os, const Matrix_slice<N>& ns, const T& s, const Args&... args>
size_t do_slice(const Matrix_slice<N>& os, const Matrix_slice<N>& ns)
{
    size_t m = do_slice_dim<sizeof...(Args)+1>(os, ns);
    size_t n = do_slice(os, args...);
    return m * n;
}
```

与往常一样，递归由一个简单的函数终止：

```cpp
template<size_t N>
size_t do_slice(const Matrix_slice<N>& os, const Matrix_slice<N>& ns)
{
    return 0;
}
```

do_slice(dim) 是一段棘手的计算（为了正确获得切片值），但它不说明任何新的编程技术。

## 29.4.6 零维 Matrix

Matrix 代码中包含大量 N-1 的出现，其中 N 是维度数量。因此，N=0 很容易成为一个棘手的特例（无论是对编程还是对数学而言）。在这里，我们通过定义一个特化来解决这个问题：
