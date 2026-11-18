

## 29.7.2 类模板 valarray
[template.valarray]

### 29.7.2.1 类模板 valarray 概述
[template.valarray.overview]

```
namespace std {
template<class T> class valarray {
public:
using value_type = T;

// 29.7.2.2, construct/destroy
valarray();
explicit valarray(const T&);
valarray(const T*, size_t);
valarray(const valarray&);
valarray(valarray&&) noexcept;
valarray(initializer_list<T>);
valarray(const slice_array<T>&);
valarray(const gslice_array<T>&);
valarray(const mask_array<T>&);
valarray(const indirect_array<T>&);
~valarray();

// 29.7.2.3, assignment
valarray& operator=(const valarray&);
valarray& operator=(valarray&&) noexcept;
valarray& operator=(initializer_list<T>);
valarray& operator=(const T&);
valarray& operator=(const slice_array<T>&);
valarray& operator=(const gslice_array<T>&);
valarray& operator=(const mask_array<T>&);
valarray& operator=(const indirect_array<T>&);

// 29.7.2.4, element access
const T& operator[](size_t) const;
T& operator[](size_t);

// 29.7.2.5, subset operations
valarray operator[](slice) const;
slice_array<T> operator[](slice);
valarray operator[](const gslice&) const;
gslice_array<T> operator[](const gslice&);
valarray operator[](const valarray<bool>) const;
mask_array<T> operator[](const valarray<bool>&);
valarray operator[](const valarray<size_t>) const;
indirect_array<T> operator[](const valarray<size_t>&);

// 29.7.2.6, unary operators
valarray operator+() const;
valarray operator-() const;
valarray<bool> operator!() const;

// 29.7.2.7, compound assignment
valarray& operator*=(const T&);
valarray& operator/=(const T&);
valarray& operator%=(const T&);
valarray& operator+=(const T&);
valarray& operator-=(const T&);
valarray& operator*=(const T&);
valarray& operator/=(const T&);
valarray& operator%=(const T&);
valarray& operator<<=(const T&);
valarray& operator>>=(const T&);

valarray& operator*=(const valarray&);
valarray& operator/=(const valarray&);
valarray& operator%=(const valarray&);
valarray& operator+=(const valarray&);
valarray& operator-=(const valarray&);
valarray& operator^=(const valarray&);
valarray& operator&=(const valarray&);
valarray& operator|=(const valarray&);
valarray& operator<<=(const valarray&);
valarray& operator>>=(const valarray&);

// 29.7.2.8, member functions
void swap(valarray&) noexcept;
size_t size() const;

T sum() const;
T min() const;
T max() const;

valarray shift(int) const;
valarray cshift(int) const;
valarray apply(T func(T)) const;
valarray apply(T func(const T&)) const;
void resize(size_t sz, T c = T());
};
```

```
template<class T, size_t cnt> valarray(const T(&)[cnt], size_t) -> valarray<T>;
}
```

类模板 valarray<T> 是一个一维智能数组；其元素从零开始依次编号。它是数学中有序值集合概念的一种表示。为方便起见，在 29.7 的其余部分中，类型为 valarray<T> 的对象被称为“数组”。通过熟悉的计算索引惯用法，结合广义下标运算符提供的强大子集功能，可以产生更高维度的错觉。276

实现允许将 <valarray> 中声明的任何函数限定为内联。

### 29.7.2.2 valarray 构造函数

```
valarray();
```

Effects: 构造一个长度为零的 valarray。277

(276) 意图是指定一个具有解决别名歧义和临时对象增多所需最小功能的数组模板。因此，valarray 模板既不是矩阵类也不是字段类。然而，它是设计此类类的非常有用的构建块。

(277) 此默认构造函数是必需的，因为 valarray 数组可能很有用。初始化后，可以使用 resize 成员函数增加空数组的长度。

explicit valarray(size_t n);

Effects: 构造一个长度为 n 的 valarray。数组的每个元素都进行值初始化（11.6）。

valarray(const T& v, size_t n);

Effects: 构造一个长度为 n 的 valarray。数组的每个元素都用 v 初始化。

valarray(const T* p, size_t n);

Requires: p 指向至少包含 n 个元素的数组（11.3.4）。

Effects: 构造一个长度为 n 的 valarray。数组元素的值用第一个参数指向的前 n 个值初始化。278

valarray(const valarray& v);

Effects: 构造一个与 v 具有相同长度的 valarray。元素用 v 中对应元素的值初始化。279

valarray(valarray&& v) noexcept;

Effects: 构造一个与 v 具有相同长度的 valarray。元素用 v 中对应元素的值初始化。

Complexity: 常数。

valarray(initializer_list<T> il);

Effects: 等价于 valarray(il.begin(), il.size())。

valarray(const slice_array<T>&);
valarray(const gslice_array<T>&);
valarray(const mask_array<T>&);
valarray(const indirect_array<T>&);

这些转换构造函数将四个引用模板之一转换为 valarray。

~valarray();

Effects: 析构函数应用于 *this 的每个元素；实现可以返回所有已分配的内存。

### 29.7.2.3 valarray 赋值

valarray& operator=(const valarray& v);

Effects: 将 *this 数组的每个元素赋为 v 中对应元素的值。如果 v 的长度不等于 *this 的长度，则在执行赋值之前，调整 *this 的大小以使两个数组长度相同，仿佛调用了 resize(v.size())。

Postconditions: size() == v.size()。

Returns: *this。

valarray& operator=(valarray&& v) noexcept;

Effects: *this 获得 v 的值。赋值后 v 的值未指定。

Returns: *this。

Complexity: 线性。

278) 此构造函数是将 C 数组转换为 valarray 对象的首选方法。
279) 此拷贝构造函数创建一个不同的数组而不是别名。允许数组共享存储的实现，但它们应实现按引用复制机制，以确保数组在概念上是不同的。

valarray& operator=(initializer_list<T> il);

7 Effects: 等价于：return *this = valarray(il)；

valarray& operator=(const T& v);

8 Effects: 将 v 赋给 *this 的每个元素。

9 Returns: *this。

valarray& operator=(const slice_array<T>&);
valarray& operator=(const gslice_array<T>&);
valarray& operator=(const mask_array<T>&);
valarray& operator=(const indirect_array<T>&);

10 Requires: 参数所引用的数组长度等于 size()。valarray 赋值运算符左侧的一个元素的值不依赖于该左侧的另一个元素的值。

11 这些运算符允许将广义下标操作的结果直接赋给 valarray。

### 29.7.2.4 valarray 元素访问 [valarray.access]

const T& operator[](size_t n) const;
T& operator[](size_t n);

Requires: n < size()。

Returns: 对数组中对应元素的引用。[注意：对于任何非 const valarray<T> a、任何 T q 以及任何使得 i 的值小于 a 长度的 size_t i，表达式 (a[i] = q, a[i]) == q 的值为 true。——结束注意]

Remarks: 对于所有使得 i+j < a.size() 的 size_t i 和 size_t j，表达式 &a[i+j] == &a[i] + j 的值为 true。

对于任何两个数组 a 和 b 以及任何使得 i < a.size() 和 j < b.size() 的 size_t i 和 size_t j，表达式 &a[i] == &b[j] 的值为 true。[注意：此属性表示没有别名，可被优化编译器利用。编译器可以利用内联、常量传播、循环融合、跟踪从 operator new 获得的指针以及其他技术来生成高效的 valarray。——结束注意]

由下标运算符为数组返回的引用在该数组上调用成员函数 resize(size_t, T)（29.7.2.8）之前或该数组的生命周期结束之前（以先发生者为准）保持有效。

### 29.7.2.5 valarray 子集操作 [valarray.sub]

成员 operator[] 被重载以提供从 *this 控制的元素中选择元素序列的几种方式。这些操作中的每一个都返回数组的一个子集。const 限定版本将此子集作为新的 valarray 对象返回。非 const 版本返回一个对原始数组具有引用语义的类模板对象，它与 operator= 和其他赋值运算符的各种重载协同工作，以允许对受控序列进行选择性替换（切片）。在每种情况下，所选元素必须存在。

valarray operator[](slice slicearr) const;

Returns: 一个包含由 slicearr 指定的受控序列中那些元素的 valarray。[示例：
const valarray<char> v0("abcdefghijklmop", 16);
// v0[valarray<2, 5, 3]> returns valarray<char>("filo", 5)

