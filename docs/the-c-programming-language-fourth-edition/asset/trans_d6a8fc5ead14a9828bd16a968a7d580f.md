
## 矩阵设计
## 第 29 章

```cpp
array<size_t, N> derive_extents(const List& list)
{
    array<size_t, N> a;
    auto f = a.begin();
    add_extents<N>(f, list); // put extents from list into f[]
    return a;
}
```

你给它一个 initializer_list，它会返回一个 extent 数组。

递归从 N 进行到最终的 1，此时 initializer_list 是 initializer_list<T>。

### 第 29.4.4 节
### 矩阵列表初始化

```cpp
template<size_t N, typename I, typename List>
Enable_if<(N>1), void> add_extents(I& first, const List& list)
{
    assert(check_non_jagged(list));
    *first = list.size();
    add_extents<N-1>(++first, *list.begin());
}

template<size_t N, typename I, typename List>
Enable_if<(N==1), void> add_extents(I& first, const List& list)
{
    *first++ = list.size();
    // we reached the deepest nesting
}
```

check_non_jagged() 函数检查所有行是否具有相同数量的元素：template<typename List>

```cpp
template<typename List>
bool check_non_jagged(const List& list)
{
    auto i = list.begin();
    for (auto j = i+1; j!=list.end(); ++j)
        if (i->size()!=j->size())
            return false;
    return true;
}
```

我们需要 insert_flat() 接受一个可能嵌套的 initializer list，并将其元素以 vector<T> 的形式呈现给 Matrix<T>。它将传递给 Matrix 的 initializer_list 作为 Matrix_initializer，并将这些元素作为目标提供：

```cpp
template<typename T, typename Vec>
void insert_flat(initializer_list<T> list, Vec& vec)
{
    add_list(list.begin(), list.end(), vec);
}
```

遗憾的是，我们不能依赖元素在内存中连续分配，因此需要通过一组递归调用来构建该 vector。如果我们有一个 initializer_list 的列表，我们就逐个递归处理：

```cpp
template<typename T, typename Vec> // nested initializer_lists
void add_list(const initializer_list<T>* first, const initializer_list<T>* last, Vec& vec)
{
    for (; first!=last; ++first)
        add_list(first->begin(), first->end(), vec);
}
```

当我们到达一个包含非 initializer_list 元素的列表时，我们把这些元素插入到我们的 vector 中：

```cpp
template<typename T, typename Vec>
void add_list(const T* first, const T* last, Vec& vec)
{
    vec.insert(vec.end(), first, last);
}
```

我使用 vec.insert(vec.end(),first,last)，因为不存在接受序列参数的 push_back()。

### 29.4.5 矩阵访问

Matrix 提供按行、列、切片（§29.4.1）和元素（§29.4.3）的访问。row() 或 column() 操作返回 Matrix_ref<T,N-1>，使用整数的 () 下标操作返回 T&，使用切片的 () 下标操作返回 Matrix<T,N>。

只要 1<N，Matrix<T,N> 的行就是 Matrix_ref<T,N-1>：

```cpp
template<typename T, size_t N>
Matrix_ref<T,N-1> Matrix<T,N>::row(size_t n)
{
    assert(n<rows());
    Matrix_slice<N-1> row;
    Matrix_impl::slice_dim<0>(n, desc, row);
    return {row, data()};
}
```

我们需要针对 N==1 和 N==0 的特化：

```cpp
template<typename T>
T& Matrix<T,1>::row(size_t i)
{
    return &elems[i];
}

template<typename T>
T& Matrix<T,0>::row(size_t n) = delete;
```

选择 column() 本质上与选择 row() 相同。区别仅在于 Matrix_slice 的构造：

```cpp
template<typename T, size_t N>
Matrix_ref<T,N-1> Matrix<T,N>::column(size_t n)
{
    assert(n<cols());
    Matrix_slice<N-1> col;
    Matrix_impl::slice_dim<1>(n, desc, col);
    return {col, data()};
}
```

const 版本是等价的。

Requesting_element() 和 Requesting_slice() 是用于一组整数的概念，分别用于使用一组整数进行下标和使用切片进行下标（§29.4.5）。它们检查访问函数参数序列的类型是否适合用作下标。

### 第 29.4.5 节

使用整数进行下标定义如下：

```cpp
template<typename T, size_t N> // subscripting with integers
template<typename... Args>
Enable_if<Matrix_impl::Requesting_element<Args...>(), T&>
Matrix<T,N>::operator()(Args... args)
{
    assert(Matrix_impl::check_bounds(desc, args...));
    return *(data() + desc(args...));
}
```

check_bounds() 谓词检查下标数量是否等于维度数量，并且下标是否在边界内：

```cpp
template<size_t N, typename... Dims>
bool check_bounds(const Matrix_slice<N>& slice, Dims... dims)
{
    size_t indexes[N] {size_t(dims)...};
    return equal(indexes, indexes+N, slice.extents, less<size_t> {});
}
```

Matrix 中元素的实际位置是通过调用 Matrix 的 Matrix_slice 的广义切片计算来计算的，该计算以函数对象的形式呈现：desc(args...)。将其加到数据的起始位置（data()）上，我们就得到了位置：

```cpp
return *(data() + desc(args...));
```

这就把声明中最神秘的部分留到了最后。operator() 返回类型的规范如下所示：

Enable_if<Matrix_impl::Requesting_element<Args...>() ,T&> 因此，只要下面这个条件成立，返回类型就是 T&：

```cpp
Matrix_impl::Requesting_element<Args...>()
```

为真（§28.4）。该谓词只是检查每个下标是否都能通过使用标准库谓词 is_convertible 的概念版本（§35.4.1）转换为所需的 size_t：template<typename... Args>

```cpp
template<typename... Args>
constexpr bool Requesting_element()
{
    return All(Convertible<Args,size_t>());
}
```

All() 只是将其谓词应用于可变参数模板的每个元素：

```cpp
constexpr bool All() { return true; }
template<typename... Args>
constexpr bool All(bool b, Args... args)
{
    return b && All(args...);
}
```

使用谓词（**Requesting_element**）和 **Request** 内部的 **Enable_if()**（“隐藏的”）的原因，是在元素下标运算符和切片下标运算符之间进行选择。切片下标运算符使用的谓词如下所示：

```cpp
template<typename... Args>
constexpr bool Requesting_slice()
{
    return All((Convertible<Args,size_t>() || Same<Args,slice>())...) &&
           Some(Same<Args,slice>()...);
}
```

也就是说，如果至少有一个 **slice** 参数，并且所有参数要么可转换为 **slice**，要么可转换为 **size_t**，我们就有了可用于描述 **Matrix<T,N>** 的东西：template<typename T, size_t N> // subscripting with slices

```cpp
template<typename T, size_t N> // subscripting with slices
template<typename... Args>
Enable_if<Matrix_impl::Requesting_slice<Args...>(),
          Matrix_ref<T,N>> Matrix<T,N>::operator()(const Args&... args)
{
    Matrix_slice<N> d;
    d.start = Matrix_impl::do_slice(desc, d, args...);
    return {d, data()};
}
```

Matrix_slice 中表示 extent 和 stride 并用于切片下标的切片按如下方式计算：

```cpp
template<size_t N, typename T, typename ... Args>
size_t do_slice(const Matrix_slice<N>& os, Matrix_slice<N>& ns, const T& s, const Args&... args)
{
    size_t m = do_slice_dim<sizeof...(Args)+1>(os, ns, s);
    size_t n = do_slice(os, ns, args...);
    return m+n;
}
```

像往常一样，递归由一个简单函数终止：

```cpp
template<size_t N>
size_t do_slice(const Matrix_slice<N>& os, Matrix_slice<N>& ns)
{
    return 0;
}
```

`do_slice_dim()` 是一段棘手的计算（为了正确得到切片值），但它没有展示任何新的编程技术。

### 29.4.6 零维矩阵

Matrix 代码中包含大量 N–1 的出现，其中 N 是维度数量。因此，N==0 很容易成为一个讨厌的特殊情况（无论对编程还是对数学而言）。这里，我们通过定义一个特化来解决这个问题：

### 第 29.4.6 节
### 零维矩阵

```cpp
template<typename T>
class Matrix<T,0> {
public:
    static constexpr size_t order = 0;
    using value_type = T;
    Matrix(const T& x) : elem(x) { }
    Matrix& operator=(const T& value) { elem = value; return *this; }
    T& operator()() { return elem; }
    const T& operator()() const { return elem; }
    operator T&() { return elem; }
    operator const T&() { return elem; }
private:
    T elem;
};
```

Matrix<T,0> 实际上并不是一个矩阵。它存储一个类型为 T 的单个元素，并且只能转换为对该类型的引用。
