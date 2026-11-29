

## 矩阵设计

## 第 29 章

```
}
```

注意，**res** 的声明将其元素初始化为 **T{}**，对于数值类型而言这就是零，因此 **+=** 从零开始累加。

N×M 矩阵乘以 M×P 矩阵的处理方式类似：

```cpp
template<typename T>
Matrix<T,2> operator*(const Matrix<T,2>& m1, const Matrix<T,2>& m2)
{
    const size_t n = m1.extent(0);
    const size_t m = m1.extent(1);
    assert(m==m2.extent(0)); // columns must match rows
    const size_t p = m2.extent(1);
    Matrix<T,2> res(n,p);

    for (size_t i = 0; i!=n; ++i)
        for (size_t j = 0; j!=m; ++j)
            for (size_t k = 0; k!=p; ++k)
                res(i,j) = m1(i,k)*m2(k,j);

    return res;
}
```

有多种方法可以优化这一重要操作。

最内层循环可以更优雅地表示为：

```cpp
res(i,j) = dot_product(m1[i|j], m2.column(j));
```

这里，`dot_product()` 只是标准库 `inner_product()`（§40.6.2）的一个接口：

```cpp
template<typename T>
T dot_product(const Matrix_ref<T,1>& a, const Matrix_ref<T,1>& b)
{
    return inner_product(a.begin(),a.end(),b.begin(),0,0);
}
```

### 29.4 矩阵实现

到目前为止，我一直推迟介绍 Matrix 实现中最复杂的（对某些程序员来说也是最有趣的）“机械性”部分。例如：Matrix_ref 是什么？Matrix_slice 是什么？如何从嵌套的 initializer_list 初始化一个 Matrix，并确保维度是合理的？我们如何确保不会用不合适的元素类型实例化 Matrix？

展示这些代码最简单的方式是把整个 Matrix 放在一个头文件中。在这种情况下，为每个非成员函数的定义加上 inline。

不属于 Matrix、Matrix_ref、Matrix_slice 的成员，也不属于通用接口部分的函数定义，都放在命名空间 Matrix_impl 中。

### 29.4.1 slice()

用于切片下标的简单 slice 用三个值描述从整数（下标）到元素位置（索引）的映射：

```cpp
struct slice {
    slice() :start(-1), length(-1), stride(1) { }

    explicit slice(size_t s) :start(s), length(-1), stride(1) { }

    slice(size_t s, size_t l, size_t n = 1) :start(s), length(l), stride(n) { }

    size_t operator()(size_t i) const { return start+i*stride; }

    static slice all;

    size_t start;   // first index
    size_t length;  // number of indices included (can be used for range checking)
    size_t stride;  // distance between elements in sequence
};
```

标准库中也有 slice 的版本；更详尽的讨论见 §40.5.4。这个版本提供了记法上的便利（例如构造函数提供的默认值）。

### 29.4.2 矩阵切片

Matrix_slice 是 Matrix 实现中把一组下标映射到元素位置的部分。它使用了广义切片的概念（§40.5.6）：

```cpp
template<size_t N>
struct Matrix_slice {
    Matrix_slice() = default;  // an empty matrix: no elements

    Matrix_slice(size_t s, initializer_list<size_t> exts);  // extents

    Matrix_slice(size_t s, initializer_list<size_t> exts, initializer_list<size_t> strs);  // extents and strides

    template<typename... Dim,  // N extents
             typename = Enable_if<All(Convertible<Dims,size_t>())...>>
    Matrix_slice(Dims... dims);

    template<typename... Dim,
             typename = Enable_if<All(Convertible<Dims,size_t>())...>>
    size_t operator()(Dims... dims) const;  // calculate index from a set of subscripts

    size_t size;  // total number of elements
    size_t start; // starting offset

    array<size_t,N> extents;  // number of elements in each dimension
    array<size_t,N> strides;  // offsets between elements in each dimension
};
```

换句话说，Matrix_slice 描述了内存区域中什么被视为行、什么被视为列。在通常的 C/C++ 矩阵行主序布局中，一行的元素是连续的，而一列的元素之间相隔固定数量的元素（步长）。Matrix_slice 是一个函数对象，其 operator() 执行步长计算（§40.5.6）：

```cpp
template<size_t N>
template<typename... Dims>
size_t Matrix_slice<N>::operator()(Dims... dims) const
{
    static_assert(sizeof...(Dims) == N, "");
    size_t args[N] { size_t(dims)... };  // Copy arguments into an array
    return inner_product(args,args+N,strides.begin(),size_t(0));
}
```

下标操作必须高效。这是一个需要优化的简化算法。至少，可以使用特化来消除把下标从可变参数模板的参数包中简化复制出来的做法。例如：

```cpp
template<>
struct Matrix_slice<1> {
    // ...
    size_t operator()(size_t i) const
    {
        return i;
    }
};
```

```cpp
template<>
struct Matrix_slice<2> {
    // ...
    size_t operator()(size_t i, size_t j) const
    {
        return i*strides[0]+j;
    }
};
```

Matrix_slice 对于定义 Matrix 的形状（其范围）以及实现 N 维下标操作是根本性的。不过，它对于定义子矩阵也很有用。

### 29.4.3 Matrix_ref

Matrix_ref 基本上是 Matrix 类的一个克隆，用于表示子矩阵。然而，Matrix_ref 并不拥有其元素。它由 Matrix_slice 和一个指向元素的指针构造而成：

```cpp
template<typename T, size_t N>
class Matrix_ref {
public:
    Matrix_ref(const Matrix_slice<N>& s, T* p) :desc{s}, ptr{p} {}

    // ... mostly like Matrix ...

private:
    Matrix_slice<N> desc;  // the shape of the matrix
    T* ptr;                // the first element in the matrix
};
```

Matrix_ref 只是指向“它的” Matrix 的元素。显然，Matrix_ref 的生命周期不应超过其 Matrix。例如：

```cpp
Matrix_ref<double,1> user()
{
    Matrix<double,2> m = {{1,2}, {3,4}, {5,6}};
    return m.row(1);
}

auto mr = user();  // trouble
```

Matrix 与 Matrix_ref 之间极大的相似性导致了重复。如果这造成了困扰，我们可以让两者都派生自一个公共基类：

```cpp
template<typename T, size_t N>
class Matrix_base {
    // ... common stuff ...
};

template<typename T, size_t N>
class Matrix : public Matrix_base<T,N> {
    // ... special to Matrix ...

private:
    Matrix_slice<N> desc;  // the shape of the matrix
    vector<T> elements;
};

template<typename T, size_t N>
class Matrix_ref : public Matrix_base<T,N> {
    // ... special to Matrix_ref ...

private:
    Matrix_slice<N> desc;  // the shape of the matrix
    T* ptr;
};
```

### 29.4.4 矩阵列表初始化

从 initializer_list 构造的 Matrix 构造函数，其参数类型使用别名 Matrix_initializer：

```cpp
template<typename T, size_t N>
using Matrix_initializer = typename Matrix_impl<Matrix_init<T,N>::type>::type;
```

Matrix_init 描述了嵌套 initializer_list 的结构。

Matrix_init<T,N> 只是把 Matrix_init<T,N-1> 作为其成员类型：

```cpp
template<typename T, size_t N>
struct Matrix_init {
    using type = initializer_list<typename Matrix_init<T,N-1>::type>;
};
```

N==1 是特殊情况。此时我们到达（嵌套最深的）initializer_list<T>：

```cpp
template<typename T>
struct Matrix_init<T,1> {
    using type = initializer_list<T>;
};
```

为了避免意外，我们把 N=0 定义为错误：

```cpp
template<typename T>
struct Matrix_init<T,0>;  // undefined on purpose
```

现在我们可以完成接受 Matrix_initializer 的 Matrix 构造函数：

```cpp
template<typename T, size_t N>
Matrix<T, N>::Matrix(Matrix_initializer<T,N> init)
{
    Matrix_impl::derive_extents(init,desc.extents);  // deduce extents from initializer list (§29.4.4)
    elems.reserve(desc.size);                        // make room for slices
    Matrix_impl::insert_flat(init,elems);            // initialize from initializer list (§29.4.4)
    assert(elems.size() == desc.size());
}
```

为此，我们需要两个操作，它们递归遍历 Matrix<T,N> 的 initializer_list 树：

-   derive_extents() 确定 Matrix 的形状：
    -   检查这棵树确实深 N 层
    -   检查每一行（子 initializer_list）具有相同数量的元素
    -   设置每一行的范围
-   insert_flat() 把 initializer_list<T> 树的元素复制到 Matrix 的 elems 中。

从 Matrix 构造函数调用、用于初始化其 desc 的 derive_extents() 如下所示：

```cpp
template<size_t N, typename List>
```

