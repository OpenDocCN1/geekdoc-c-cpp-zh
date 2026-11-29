

我在单位中使用下划线 `_s` 和 `_m`，以免妨碍标准库提供更短、更好的 `s` 和 `m` 后缀。

### 28.7.4 实用函数

为了完成工作（如初始示例所定义），我们需要实用函数 `square()`、相等运算符和输出运算符。定义 `square()` 非常简单：

```
template<typename U>
Quantity<Unit_plus<U,U>> square(Quantity<U> x)
{
    return Quantity<Unit_plus<U,U>>(x.val*x.val);
}
```

这基本上展示了如何编写任意计算函数。我本可以在返回值定义中直接构造 `Unit`，但使用现有的类型函数更简单。或者，我们也可以轻松定义一个类型函数 `Unit_double`。

`==` 大体上与所有 `==` 类似。它仅针对相同单位的值定义：

```
template<typename U>
bool operator==(Quantity<U> x, Quantity<U> y)
{
    return x.val==y.val;
}
```

请注意，我按值传递 `Quantities`。在运行时，它们表示为 `doubles`。

输出函数只是执行常规字符操作：

```
string suffix(int u, const char* x) // helper function
{
    string suf;
    if (u) {
        suf += x;
        if (-1<u) suf += '0'+u;
    }
    if (u<0) {
        suf += '-';
        suf += '0'-u;
    }
    return suf;
}
```

```
template<typename U>
ostream& operator<<(ostream& os, Quantity<U> v)
{
    return os << v.val << suffix(U::m,"m") << suffix(U::kg,"kg") << suffix(U::s,"s");
}
```

最后，我们可以编写：

```
auto distance = 10_m;        // 10 meters
auto time = 20_s;            // 20 seconds
auto speed = distance/time;  // 5 m/s (meters per second)

if (speed == 20)             // error: 20 is dimensionless
if (speed == distance)       // error: can't compare m to m/s
if (...)                     // ...
if (speed == 10_m/20_s)      // OK: the units match
if (...)                     // ...

Quantity<MpS2> acceleration = distance/square(time); // MpS2 means m/(s*s)

cout << "speed=" << speed << " acceleration=" << acceleration << "\n";
```

在编译器合理的情况下，此类代码将生成与直接使用 `doubles` 完全相同的代码。但是，它会根据物理单位规则在编译时进行“类型检查”。这是一个示例，说明如何向 C++ 程序添加一整套具有自身检查规则的应用程序特定类型。

## 28.8 建议

- [1] 使用元编程来提高类型安全；§28.1。
- [2] 使用元编程通过将计算移至编译时间来提高性能；§28.1。
- [3] 避免使用元编程到显著减慢编译速度的程度；§28.1。
- [4] 从编译时求值和类型函数的角度思考；§28.2。
- [5] 使用模板别名作为返回类型的类型函数的接口；§28.2.1。
- [6] 使用 `constexpr` 函数作为返回（非类型）值的类型函数的接口；§28.2.2。
- [7] 使用 traits 以非侵入方式将属性与类型关联；§28.2.4。
- [8] 使用 `Conditional` 在两种类型之间进行选择；§28.3.1.1。
- [9] 使用 `Select` 在多种备选类型之间进行选择；§28.3.1.3。
- [10] 使用递归来表达编译时迭代；§28.3.2。
- [11] 对于无法在运行时很好完成的任务，使用元编程；§28.3.3。
- [12] 使用 `Enable_if` 有选择地声明函数模板；§28.4。
- [13] Concepts 是与 `Enable_if` 一起使用的最有用的谓词之一；§28.4.3。
- [14] 当需要一个接受不同类型的可变数量参数的函数时，使用可变参数模板；§28.6。
- [15] 不要对同质参数列表使用可变参数模板（为此优先使用初始化列表）；§28.6。
- [16] 在需要转发的地方，使用可变参数模板和 `std::move()`；§28.6.3。
- [17] 使用简单的元编程来实现高效且优雅的单位系统（用于细粒度类型检查）；§28.7。
- [18] 使用用户定义字面量来简化单位的使用；§28.7。

*本页故意留空*

## 矩阵设计

> 不要表达得比你所能思考的更清晰。– 尼尔斯·玻尔

- 简介
  - 基本 **矩阵** 用法；**矩阵** 要求
- **矩阵** 模板
  - 构造和赋值；下标和切片
- **矩阵** 算术运算
  - 标量运算；加法；乘法
- **矩阵** 实现
  - **切片**；**矩阵** 切片；**矩阵**_ref；**矩阵** 列表初始化；**矩阵** 访问；零维 **矩阵**
- 求解线性方程
  - 经典高斯消元；主元；测试；建议

## 29.1 简介

孤立的语言特性既乏味又无用。本章演示了如何将特性组合使用，以应对一项具有挑战性的设计任务：一个通用的 N 维矩阵。

我从未见过一个完美的矩阵类。事实上，考虑到矩阵的广泛用途，怀疑这样一个类是否可能存在。这里，我介绍编写简单 N 维稠密矩阵所需的编程和设计技术。除此之外，这个 **矩阵** 比程序员有时间直接使用 **向量** 或内置数组编写的任何东西都更易于使用，并且同样紧凑和快速。用于 **矩阵** 的设计和编程技术具有广泛的适用性。

### 29.1.1 基本矩阵用法

`Matrix<T,N>` 是某种值类型 T 的 N 维矩阵。它可以这样使用：

```
Matrix<double,0> m0 (1);      // zero dimensions: a scalar
Matrix<double,1> m1 (1,2,3,4); // one dimension: a vector (4 elements)
Matrix<double,2> m2 {
    {00,01,02,03},      // row 0
    {10,11,12,13},      // row 1
    {20,21,22,23}       // row 2
};
Matrix<double,3> m3 (4,7,9); // three dimensions (4*7*9 elements), all 0-initialized
Matrix<complex<double>,17> m17; // 17 dimensions (no elements so far)
```

元素类型必须是我们可以存储的东西。我们不要求每种元素类型都具备我们对浮点数的所有属性。例如：

```
Matrix<double,2> md;       // OK
Matrix<string,2> ms;       // OK: just don't try arithmetic operations

Matrix<Matrix<int,2>,2> mm ; // 3-by-2 matrix of 2-by-2 matrices
// if row 0
//   Matrix is a plausible "number"
{
    { {1,2}, {3,4} }, // col 0
    {4,5}, {6,7} },   // col 1
}, // if row 1
{
    { {8,9}, {0, 1} }, // col 0
    { (2,3), {4, 5} }, // col 1
}, // if row 2
{
    { {1,2}, {3,4} }, // col 0
    {4, 5}, {6, 7} }, // col 1
} ;
```

矩阵算术不具有与整数或浮点算术完全相同的数学属性（例如，矩阵乘法不满足交换律），因此我们必须小心如何使用此类矩阵。

与向量一样，我们使用 () 指定大小，使用 {} 指定元素值（§17.3.2.1，§17.3.4.1）。行数必须与指定的维度数匹配，每个维度（每个列）中的元素数也必须匹配。例如：

```
Matrix<char,2> mc1(2,3,4);   // error: too many dimension sizes
Matrix<char,2> mc2 {
{'1','2','3'},           // error: initializer missing for second dimension
};
Matrix<char,2> mc2 {
{'1','2','3'},
{'4','5'}               // error: element missing for third column
};
```

`Matrix<T,N>` 的维度数（其 `order()`）作为模板参数（此处为 N）指定。每个维度都有一个元素数（其 `extent()`），从初始化列表推导或使用 () 表示法作为 Matrix 构造函数参数指定。元素总数称为其 `size()`。

```
Matrix<double,1> m1(100); // one dimension: a vector (100 elements)
Matrix<double,2> m2(50,6000); // two dimensions: 50*6000 elements

auto d1 = m1.order(); // 1
auto d2 = m2.order(); // 2

auto e1 = m1.extent(0); // 100
auto e1 = m1.extent(1); // error: m1 is one-dimensional

auto e2 = m2.extent(0); // 50
auto e2 = m2.extent(1); // 6000

auto s1 = m1.size(); // 100
auto s2 = m2.size(); // 50'6000
```

我们可以通过多种下标形式访问 Matrix 元素。例如：

```
Matrix<double,2> m { // two dimensions (4*3 elements)
{00,01,02,03}, // row 0
{10,11,12,13}, // row 1
{20,21,22,23} // row 2
};

double d1 = m(1,2); // d==12
double d2 = m[1][2]; // d==12
Matrix<double,1> m1 = m[1]; // row 1: {10,11,12,13}
double d3 = m1[2]; // d==12
```

我们可以这样定义一个用于调试的输出函数：

```
template<typename M>
Enable_if<Matrix_type<M>(),ostream&>
operator<<(ostream& os, const M& m)
{
os << "{";
for (size_t i = 0; i<rows(m); ++i) {
os << m[i];
if (i+1<rows(m)) os << ",";
}
return os << "}";
}
```

这里，`Matrix_type` 是一个概念（§24.3）。`Enable_if` 是 `enable_if` 类型的别名（§28.4），因此此 `operator<<()` 返回一个 `ostream&`。

因此，`cout<<m` 打印：{(0,1,2,3),(10,11,12,13),(20,21,22,23)}。

