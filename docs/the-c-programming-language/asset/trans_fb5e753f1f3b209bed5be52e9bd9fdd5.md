
- [14] 当你需要一个接受各种类型、数量可变参数的函数时，使用可变参数模板；§28.6。
- [15] 不要对同质参数列表使用可变参数模板（那种情况优先使用初始化列表）；§28.6。
- [16] 在需要转发时使用可变参数模板和 `std::move()`；§28.6.3。
- [17] 使用简单的元编程来实现高效而优雅的单位系统（用于细粒度类型检查）；§28.7。
- [18] 使用用户定义字面量来简化单位的使用；§28.7。

本页有意留空

## 29 矩阵设计

> 不要表达得比你能思考的
> 更清楚。
> — 尼尔斯·玻尔

- 引言
  - 矩阵基本用途；矩阵需求
- 矩阵模板
  - 构造与赋值；下标与切片
- 矩阵算术运算
  - 标量运算；加法；乘法
- 矩阵实现
  - slice；矩阵切片；Matrix ref；矩阵列表初始化；矩阵访问；零维矩阵
- 求解线性方程
  - 经典高斯消元法；选主元；测试；建议

### 29.1 引言

孤立地看，一种语言特性是无聊且无用的。本章演示如何将多种特性组合起来，以应对一项具有挑战性的设计任务：通用的 N 维矩阵。

我从未见过完美的矩阵类。事实上，鉴于矩阵的用途极为广泛，是否存在这样的类是值得怀疑的。这里，我介绍编写简单 N 维稠密矩阵所需的编程与设计技术。至少可以说，这个 Matrix 比程序员有时间直接用 vector 或内置数组编写的任何东西都更易用，而且同样紧凑、同样快。用于 Matrix 的设计与编程技术具有广泛适用性。

### 29.1.1 矩阵基本用途

Matrix<T,N> 是某种值类型 **T** 的 N 维矩阵。可以这样使用：

```cpp
Matrix<double,0> m0 {1}; // zero dimensions: a scalar
Matrix<double,1> m1 {1,2,3,4}; // one dimension: a vector (4 elements)
Matrix<double,2> m2 { // two dimensions (4*3 elements)
    {0,1,2,3}, // row 0
    {10,11,12,13}, // row 1
    {20,21,22,23} // row 2
};
Matrix<double,3> m3{4,7,9}; // three dimensions (4*7*9 elements), all 0-initialized
Matrix<complex<double>,17> m17; // 17 dimensions (no elements so far)
```

元素类型必须是我们能够存储的东西。我们并不要求每种元素类型都具备浮点数所具有的每一项性质。例如：

```cpp
Matrix<double,2> md; // OK
Matrix<cstring,2> ms; // OK: just don't try arithmetic operations
```

```cpp
Matrix<Matrix<cint,2>,2> mm { // 3-by-2 matrix of 2-by-2 matrices
    // a matrix is a plausible "number"
    { // row 0
        {{1, 2}, {3, 4},}, // col 0
        {{4, 5}, {6, 7},}, // col 1
    },
    { // row 1
        {{8, 9}, {0, 1},}, // col 0
        {{2, 3}, {4, 5},}, // col 1
    },
    // row 2
    { // col 0
        {{1, 2}, {3, 4}},
        // col 1
        {{4, 5}, {6, 7}},
    }
};
```

矩阵算术并不具有与整数或浮点算术完全相同的数学性质（例如，矩阵乘法不可交换），因此我们必须小心使用这样的矩阵。

至于 **vector**，我们使用 () 指定大小，使用 {} 指定元素值（§17.3.2.1，§17.3.4.1）。行数必须与指定的维数匹配，并且每一维（每一列）中的元素数也必须匹配。例如：

```cpp
Matrix<char,2> mc1{2,3,4}; // error: too many dimension sizes
Matrix<char,2> mc2 {
    {'1','2','3'} // error: initializer missing for second dimension
};
Matrix<char,2> mc3 {
    {'1','2','3'},
    {'4','5'} // error: element missing for third column
};
```

**Matrix<T,N>** 的维数（其 *阶*）作为模板参数指定（这里是 *N*）。每一维都有一个元素数量（其 *范围*），它从初始化列表推导得出，或使用 `()` 记法作为 *Matrix* 构造函数参数指定。元素总数称为其 *size()*。例如：

```cpp
Matrix<double,1> m1(100); // one dimension: a vector (100 elements)
Matrix<double,2> m2(50,6000); // two dimensions: 50*6000 elements

auto d1 = m1.order(); // 1
auto d2 = m2.order(); // 2

auto e1 = m1.extent(0); // 100
auto e1 = m1.extent(1); // error: m1 is one-dimensional

auto e2 = m2.extent(0); // 50
auto e2 = m2.extent(1); // 6000

auto s1 = m1.size(); // 100
auto s2 = m2.size(); // 50*6000
```

我们可以通过几种下标形式访问 *Matrix* 元素。例如：

```cpp
Matrix<double,2> m {
    {0,1,2,3}, // row 0
    {10,11,12,13}, // row 1
    {20,21,22,23} // row 2
};

double d1 = m[1,2]; // d1==12
double d2 = m[1][2]; // d2==12
Matrix<double,1> m1 = m[1]; // row 1: {10,11,12,13}
double d3 = m1[2]; // d3==12
```

我们可以这样定义一个用于调试的输出函数：

```cpp
template<typename M>
Enable_if<Matrix_type<M>, ostream&>
operator<<(ostream& os, const M& m)
{
    os << "[";
    for (size_t i = 0; i < rows(m); ++i) {
        os << m[i];
        if (i+1 < rows(m)) os << ",";
    }
    return os << "]";
}
```

这里，*Matrix_type* 是一个概念（§24.3）。*Enable_if* 是 *enable_if* 类型的别名（§28.4），因此这个 *operator<<()* 返回一个 *ostream&*。

既然如此，`cout << m` 会打印：`{[0,1,2,3],[10,11,12,13],[20,21,22,23]}`。

### 29.1.2 矩阵需求

在着手实现之前，先考虑我们希望具备哪些性质：

- N 个维度，其中 N 是一个可以从 0 到很多变化的参数，并且不需要为每个维度编写专门代码。
- N 维存储通常很有用，因此元素类型可以是我们能存储的任何东西（就像 vector 元素一样）。
- 数学运算应适用于任何可以合理描述为数的类型，包括 Matrix。
- Fortran 风格的下标，每一维使用一个索引，例如对于三维 Matrix 使用 m[1,2,3]，产生一个元素。
- C 风格的下标，例如 m[7]，产生一行（一行是 N 维 Matrix 的 N-1 维子 Matrix）。
- 下标操作应可能快速，并且可能进行范围检查。
- 一些数学矩阵运算，例如 + 和 ==。
- 一种读取、写入和传递子矩阵引用的方式，即 Matrix_refs，用于读取和写入元素。
- 以基本保证的形式确保不存在资源泄漏（§13.2）。
- 融合的关键操作，例如将 m+=v*v2 作为单次函数调用。

这是一个相对较长且雄心勃勃的列表，但它并不等于“为所有人提供一切”。例如，我没有列出：

- 更多数学矩阵运算
- 专用矩阵（例如对角矩阵和三角矩阵）
- 稀疏 Matrix 支持
- 对 Matrix 运算并行执行的支持

无论这些性质多么有价值，它们都超出了介绍基本编程技术所需的范围。

为了提供这些，我组合使用了几种语言特性和编程技术：

- 类（当然）
- 使用数字和类型进行参数化
- 移动构造和移动赋值（以最小化复制）
- RAII（依赖构造函数和析构函数）
- 可变参数模板（用于指定范围和索引）
- 初始化列表
- 运算符重载（以获得常规记法）
- 函数对象（用于携带下标信息）
- 一些简单的模板元编程（例如，用于检查初始化列表，以及区分 Matrix_refs 的读取和写入）
- 实现继承，以最小化代码复制。

显然，这样的 Matrix 可以是内置类型（在许多语言中就是如此），但这里的要点恰恰是：在 C++ 中它不是内置的。相反，这里提供了设施，让用户可以自己创建。

### 29.2 矩阵模板

为了给出概览，下面是 Matrix 的声明及其最有趣的操作：

```cpp
template<typename T, size_t N>
class Matrix {
 public:

    static constexpr size_t order = N;
    using value_type = T;
    using iterator = typename std::vector<T>::iterator;
    using const_iterator = typename std::vector<T>::const_iterator;

    Matrix() = default;
    Matrix(Matrix&&) = default;                        // move
    Matrix& operator=(Matrix&&) = default;             // move
    Matrix(Matrix const&) = default;                   // copy
    Matrix& operator=(Matrix const&) = default;        // copy

    template<typename U>
        Matrix(const Matrix_ref<U,N>&);                  // construct from Matrix_ref
    template<typename U>
        Matrix& operator=(const Matrix_ref<U,N>&);        // assign from Matrix_ref

    template<typename... Exts>                            // specify the extents
      explicit Matrix(Exts... exts);

    Matrix(Matrix_initializer<T,N>);                       // initialize from list
    Matrix& operator=(Matrix_initializer<T,N>);            // assign from list

    template<typename U>
      Matrix(initializer_list<U>) = delete;
    template<typename U>
      Matrix& operator=(initializer_list<U>) = delete;     // don't use {} except for elements

    static constexpr size_t order() { return N; }          // number of dimensions
    size_t extent(size_t n) const { return desc.extents[n]; } // elements in the nth dimension
    size_t size() const { return elems.size(); }           // total number of elements
    const Matrix_slice<N>& descriptor() const { return desc; } // the slice defining subscripting

    T& data() { return elems.data(); }                    // "flat" element access
    const T& data() const { return elems.data(); }

    // ...

  private:
    Matrix_slice<N> desc;             // slice defining extents in the N dimensions
    vector<T> elems;                  // the elements
};
```
