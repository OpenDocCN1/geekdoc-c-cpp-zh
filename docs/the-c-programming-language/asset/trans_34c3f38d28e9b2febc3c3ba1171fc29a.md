

### 29.3.1 标量运算

标量算术运算只是把它的运算和右操作数应用到每个元素上。例如：

```cpp
template<typename T, size_t N>
Matrix<T,N>& Matrix<T,N>::operator+=(const T& val)
{
    return apply([&](T& a) { a+=val; });  // using a lambda (§11.4)
}
```

这个 apply() 把一个函数（或函数对象）应用到它的 Matrix 的每个元素上：

```cpp
template<typename T, size_t N>
    template<typename F>
Matrix<T,N>& Matrix<T,N>::apply(F f)
{
    for (auto& x : elems) f(x);    // this loop uses stride iterators
    return *this;
}
```

照例，返回 *this 使得可以链式调用。例如：

```cpp
m.apply(abs).apply(sqrt);    // m[i] = sqrt(abs(m[i])) for all i
```

照例（§3.2.1、§18.3），我们可以使用赋值运算符（如 +=）在类外定义“普通运算符”，例如 +。例如：

```cpp
template<typename T, size_t N>
Matrix<T,N> operator+(const Matrix<T,N>& m, const T& val)
{
    Matrix<T,N> res = m;
    res+=val;
    return res;
}
```

如果没有移动构造函数，这个返回类型将是一个严重的性能缺陷。

### 29.3.2 加法

两个 Matrix 的加法与标量版本非常相似：

```cpp
template<typename T, size_t N>
    template<typename M>
Enable_if_matrix<M>::type, Matrix<T,N>&> Matrix<T,N>::operator+=(const M& m)
{
    static_assert(m.order()==N,"+=: mismatched Matrix dimensions");
    assert(same_extents(desc,m.descriptor()));    // make sure sizes match

    return apply(m, [](T& a,Value_type<M>& b) { a+=b; });
}
```

Matrix::apply(m,f) 是 Matrix::apply(f) 的双参数版本。它把 f 应用到它的两个 Matrix（m 和 *this）上：

```cpp
template<typename T, size_t N>
template<typename M, typename F>
Enable_if<Matrix_type<M>::Matrix<T,N>&&>::Matrix<T,N>::apply(M& m, F f)
{
    assert(same_extents(desc, m.descriptor()));            // make sure sizes match
    for (auto i = begin(), j = m.begin(); i!=end(); ++i, ++j)
        f(*i,*j);
    return *this;
}
```

现在 `operator+()` 就很容易定义了：

```cpp
template<typename T, size_t N>
Matrix<T,N> operator+(const Matrix<T,N>& a, const Matrix<T,N>& b)
{
    Matrix<T,N> res = a;
    res+=b;
    return res;
}
```

这为同类型的两个 **Matrix** 定义了 +，并产生该类型的结果。我们可以把它泛化：

```cpp
template<typename T, typename T2, size_t N,
          typename RT = Matrix<Common_type<Value_type<T>,Value_type<T2>>,N>>
Matrix<RT,N> operator+(const Matrix<T,N>& a, const Matrix<T2,N>& b)
{
    Matrix<RT,N> res = a;
    res+=b;
    return res;
}
```

如果 `T` 和 `T2` 是同一种类型（这是常见情况），**Common_type** 就是该类型。**Common_type** 类型函数派生自 `std::common_type`（§35.4.2）。对于内置类型，它和 `?` 一样，给出一个最能保持算术运算值的类型。如果 **Common_type** 对我们想要组合使用的一对类型没有定义，我们可以自己定义它。例如：

```cpp
template<>
struct common_type<Quad,long double> {
    using type = Quad;
};
```

现在 **Common_type<Quad,long double>** 就是 **Quad**。

我们还需要涉及 `Matrix_ref` 的运算（§29.4.3）。例如：

```cpp
template<typename T, size_t N>
Matrix<T,N> operator+(const Matrix_ref<T,N>& x, const T& n)
{
    Matrix<T,N> res = x;
    res+=n;
    return res;
}
```

这样的运算看起来与它们的 **Matrix** 对应版本完全一样。**Matrix** 和 **Matrix_ref** 在元素访问上没有区别：**Matrix** 和 **Matrix_ref** 的区别在于元素的初始化和所有权。

减法、乘法等标量运算以及对 **Matrix_refs** 的处理，都只是重复用于加法的技术。

### 29.3.3 乘法

矩阵乘法不像加法那么简单：一个 N×M 矩阵与一个 M×P 矩阵的乘积是一个 N×P 矩阵。当 `M==1` 时，我们得到两个向量的乘积是一个矩阵；当 `P==1` 时，我们得到一个矩阵与一个向量的乘积是一个向量。我们可以把矩阵乘法推广到更高维度，但那样就必须引入张量 [Koelcki,2002]，而我不想把这场关于编程技术和如何使用语言特性的讨论，变成一堂物理与工程数学课。所以，我就只讨论一维和二维的情况。

把一个 `Matrix<T,1>` 视为 N×1 矩阵，把另一个视为 1×M 矩阵，我们得到：

```cpp
template<typename T>
Matrix<T,2> operator*(const Matrix<T,1>& u, const Matrix<T,1>& v)
{
    const size_t n = u.extent(0);
    const size_t m = v.extent(0);
    Matrix<T,2> res(n,m);                 // an n-by-m matrix
    for (size_t i = 0; i!=n; ++i)
        for (size_t j = 0; j!=m; ++j)
            res(i,j) = u[i]*v[j];
    return res;
}
```

这是最简单的情况：矩阵元素 `res(i,j)` 就是 `u[i]*v[j]`。我没有尝试泛化以处理向量元素类型不同的情况。如有必要，可以使用为加法讨论过的技术。

注意我对 `res` 的每个元素写了两次：一次初始化为 `T{}`，一次赋值为 `u[i]*v[j]`。这大致使乘法的开销翻倍。如果你介意这一点，就写一个没有这种额外开销的乘法，然后看看在你的程序中这个差异是否重要。

接下来，我们可以把一个 N×M 矩阵与一个被视为 M×1 矩阵的向量相乘。结果是一个 N×1 矩阵：

```cpp
template<typename T>
Matrix<T,1> operator*(const Matrix<T,2>& m, const Matrix<T,1>& v)
{
    assert(m.extent(1)==v.extent(0));

    const size_t n = m.extent(0);
    Matrix<T,1> res(n);
    for (size_t i = 0; i!=n; ++i)
        for (size_t j = 0; j!=m.extent(1); ++j)
            res(i) += m(i,j)*v(j);
    return res;
}
```

注意 `res` 的声明把它的元素初始化为 `T()`，对于数值类型这是零，因此 `+=` 从零开始累加。
N×M 矩阵乘以 M×P 矩阵的处理方式类似：

```cpp
template<typename T>
Matrix<T,2> operator*(const Matrix<T,2>& m1, const Matrix<T,2>& m2)
{
    const size_t n = m1.extent(0);
    const size_t m = m1.extent(1);
    assert(m==m2.extent(0));        // columns must match rows

    const size_t p = m2.extent(1);
    Matrix<T,2> res(n,p);
    for (size_t i = 0; i!=n; ++i)
        for (size_t j = 0; j!=p; ++j)
            for (size_t k = 0; k!=m; ++k)
                res(i,j) += m1(i,k)*m2(k,j);
    return res;
}
```

优化这个重要运算的方法有很多。
那个最内层循环可以更优雅地表示为：

```cpp
res(i,j) = dot_product(m1[i],m2.column(j));
```

这里，`dot_product()` 只是标准库 `inner_product()`（§40.6.2）的一个接口：

```cpp
template<typename T>
T dot_product(const Matrix_ref<T,1>& a, const Matrix_ref<T,1>& b)
{
    return inner_product(a.begin(),a.end(),b.begin(),0.0);
}
```

## 29.4 矩阵实现

到目前为止，我一直推迟介绍 `Matrix` 实现中最复杂的（对某些程序员来说也是最有趣的）“机械”部分。例如：`Matrix_ref` 是什么？`Matrix_slice` 是什么？如何从一个嵌套的 `initializer_lists` 初始化一个 `Matrix` 并确保维度合理？我们如何确保不会用不合适的元素类型实例化 `Matrix`？

呈现这些代码最简单的方式是把整个 `Matrix` 放在一个头文件中。在这种情况下，为每个非成员函数的定义加上 `inline`。

不属于 `Matrix`、`Matrix_ref`、`Matrix_slice` 成员的函数，以及不属于通用接口部分的函数定义，都放在命名空间 `Matrix_impl` 中。

### 29.4.1 slice()

用于切片下标的简单 slice 用三个值描述从整数（下标）到元素位置（索引）的映射：

```cpp
struct slice {
    slice():start(-1), length(-1), stride(1) { }
    explicit slice(size_t s) :start(s), length(-1), stride(1) { }
    slice(size_t s, size_t l, size_t n = 1) :start(s), length(l), stride(n) { }

    size_t operator()(size_t i) const { return start+i*stride; }

    static slice all;

    size_t start;    // first index
    size_t length;   // number of indices included (can be used for range checking)
    size_t stride;   // distance between elements in sequence
};
```

标准库中有一个 slice 版本；更详尽的讨论见 §40.5.4。这个版本提供了记法上的便利（例如构造函数提供的默认值）。

### 29.4.2 矩阵切片

Matrix_slice 是 Matrix 实现中把一组下标映射到元素位置的部分。它使用了广义切片的概念（§40.5.6）：

```cpp
template<size_t N>
struct Matrix_slice {
    Matrix_slice() = default;              // an empty matrix: no elements

    Matrix_slice(size_t s, initializer_list<size_t> exts); // extents
    Matrix_slice(size_t s, initializer_list<size_t> exts, initializer_list<size_t> strs);// extents and strides

    template<typename... Dims>
        Matrix_slice(Dims... dims);

    template<typename... Dims,
             typename = Enable_if<All(Convertible<Dims,size_t>()...)> >
        size_t operator()(Dims... dims) const;  // calculate index from a set of subscripts

    size_t size;                // total number of elements
    size_t start;               // starting offset
    array<size_t,N> extents;    // number of elements in each dimension
    array<size_t,N> strides;    // offsets between elements in each dimension
};
```

换句话说，Matrix_slice 描述了内存某个区域中什么被视为行、什么被视为列。在通常的 C/C++ 行主序矩阵布局中，一行的元素是连续的，而一列的元素之间相隔固定数量的元素（一个 stride）。Matrix_slice 是一个函数对象，它的 operator() 执行 stride 计算（§40.5.6）：

