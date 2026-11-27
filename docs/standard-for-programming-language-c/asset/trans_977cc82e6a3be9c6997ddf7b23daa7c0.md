

## 26.7.2 类模板 valarray [template.valarray]

### 26.7.2.1 类模板 valarray 概述 [template.valarray.overview]

```
namespace std {
template<class T> class valarray {
public:
using value_type = T;
```

```
// 26.7.2.2, construct/destroy
valarray();
explicit valarray(size_t);
valarray(const T&, size_t);
valarray(const T*, size_t);
valarray(const valarray&);
valarray(valarray&&) noexcept;
valarray(const slice_array<T>&);
valarray(const gslice_array<T>&);
valarray(const mask_array<T>&);
valarray(const indirect_array<T>&);
valarray(initializer_list<T>);
~valarray();
```

```
// 26.7.2.3, assignment
valarray& operator=(const valarray&);
valarray& operator=(valarray&&) noexcept;
valarray& operator=(initializer_list<T>);
valarray& operator=(const T&);
valarray& operator=(const slice_array<T>&);
valarray& operator=(const gslice_array<T>&);
valarray& operator=(const mask_array<T>&);
valarray& operator=(const indirect_array<T>&);
```

```
// 26.7.2.4, element access
const T& operator[](size_t) const;
T& operator[](size_t);
```

```
// 26.7.2.5, subset operations
valarray operator[](slice) const;
slice_array<T> operator[](slice);
valarray operator[](const gslice&) const;
gslice_array<T> operator[](const gslice&);
valarray operator[](const valarray<bool>&) const;
mask_array<T> operator[](const valarray<bool>&);
valarray operator[](const valarray<size_t>&) const;
indirect_array<T> operator[](const valarray<size_t>&);
```

```
// 26.7.2.6, unary operators
valarray operator+() const;
valarray operator-() const;
valarray operator~() const;
valarray<bool> operator!() const;
```

```
// 26.7.2.7, compound assignment
valarray& operator*=(const T&);
valarray& operator/=(const T&);
```

```
valarray& operator/=(const T&);
valarray& operator+=(const T&);
valarray& operator-=(const T&);
valarray& operator*=(const T&);
valarray& operator/=(const T&);
valarray& operator%=(const T&);
valarray& operator&=(const T&);
valarray& operator|=(const T&);
valarray& operator^=(const T&);
valarray& operator<<=(const T&);
valarray& operator>>=(const T&);

valarray operator*(const valarray&);
valarray operator/(const valarray&);
valarray operator%(const valarray&);
valarray operator+(const valarray&);
valarray operator-(const valarray&);
valarray operator^(const valarray&);
valarray operator&(const valarray&);
valarray operator|(const valarray&);
valarray operator<<(const valarray&);
valarray operator>>(const valarray&);

// 26.7.2.8, member functions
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

1 类模板 valarray<T> 是一个一维智能数组，其元素从零开始依次编号。它是数学中有序值集合概念的一种表示。为方便起见，在 26.7 的其余部分中，类型为 valarray<T> 的对象被称为“数组”。通过计算索引的常见惯用法，结合广义下标运算符提供的强大子集功能，可以产生更高维度的错觉。276

2 实现可以将 <valarray> 中声明的任何函数指定为内联。

### 26.7.2.2 valarray 构造函数 [valarray.cons]

```
valarray();
```

1 效果：构造一个长度为零的 valarray。277

```
explicit valarray(size_t n);
```

276) 意图是指定一个数组模板，该模板具有解决别名歧义和临时对象激增所需的最小功能。因此，valarray 模板既不是矩阵类也不是字段类。然而，它是设计此类类的非常有用的构建块。277) 此定义本质上与 valarray 的数组相同，可能很有用。初始化后，可以使用 resize 成员函数增加空数组的长度。

Effects: 构造一个长度为 n 的 valarray。数组中的每个元素都进行值初始化（8.6）。

```
valarray(const T& v, size_t n);
```

Effects: 构造一个长度为 n 的 valarray。数组中的每个元素都使用 v 进行初始化。

```
valarray(const T* p, size_t n);
```

Requires: p 指向至少包含 n 个元素的数组（8.3.4）。
Effects: 构造一个长度为 n 的 valarray。数组元素的值使用第一个参数指向的前 n 个值进行初始化。

```
valarray(const valarray& v);
```

Effects: 构造一个与 v 具有相同长度的 valarray。元素使用 v 中对应元素的值进行初始化。

```
valarray(valarray&& v) noexcept;
```

Effects: 构造一个与 v 具有相同长度的 valarray。元素使用 v 中对应元素的值进行初始化。

Complexity: 常数。

```
valarray(initializer_list<T> il);
```

Effects: 等效于 valarray(il.begin(), il.size())。

```
valarray(const slice_array<T>&);
valarray(const gslice_array<T>&);
valarray(const mask_array<T>&);
valarray(const indirect_array<T>&);
```

这些转换构造函数将四个引用模板中的一个转换为 valarray。

```
~valarray();
```

Effects: 析构函数应用于 *this 的每个元素；实现可以释放所有已分配的内存。

### 26.7.2.3 valarray 赋值 [valarray.assign]

```
valarray& operator=(const valarray& v);
```

Effects: *this 数组的每个元素都被赋予 v 中对应元素的值。如果 v 的长度不等于 *this 的长度，则在执行赋值之前，调整 *this 的大小以使两个数组长度相同，仿佛调用了 resize(v.size())。

Postconditions: size() == v.size()。

Returns: *this。

```
valarray& operator=(valarray&& v) noexcept;
```

Effects: *this 获得 v 的值。赋值后 v 的值未指定。

Returns: *this。

Complexity: 线性。

278) 此构造函数是将 C 数组转换为 valarray 对象的首选方法。

279) 此拷贝构造函数构造一个独立的数组而非别名。允许数组共享存储的实现，但它们应实现按引用复写机制，以确保数组在概念上是不同的。

```
valarray& operator=(initializer_list<T> il);
```

7 Effects: 等效于：return *this = valarray(il);

```
valarray& operator=(const T& v);
```

8 Effects: 将 v 赋给 *this 的每个元素。

9 Returns: *this。

```
valarray& operator=(const slice_array<T>&);
valarray& operator=(const gslice_array<T>&);
valarray& operator=(const mask_array<T>&);
valarray& operator=(const indirect_array<T>&);
```

10 Requires: 参数所引用的数组的长度等于 size()。valarray 赋值运算符左侧的一个元素的值不依赖于该左侧的另一个元素的值。

11 这些运算符允许将广义下标操作的结果直接赋给 valarray。

### 26.7.2.4 valarray 元素访问 [valarray.access]

```
const T& operator[](size_t n) const;
T& operator[](size_t n);
```

- 1. Requires: n < size()。
- 2. Returns: 对数组中对应元素的引用。[注：对于任何非常量 valarray<T> a、任何 T q 以及任何使得 i 的值小于 a 长度的 size_t i，表达式 (a[i] = q, a[i]) == q 的求值结果为 true。——注结束]
- 3. Remarks: 对于所有使得 i+j < a.size() 的 size_t i 和 size_t j，表达式 a[i+j] == a[i] + j 的求值结果为 true。
- 4. 对于任何两个数组 a 和 b 以及任何使得 i < a.size() 且 j < b.size() 的 size_t i 和 size_t j，表达式 &a[i] != &b[j] 的求值结果为 true。[注：此属性表明不存在别名，优化编译器可以利用此属性。编译器可以利用内联、常量传播、循环融合、跟踪从 operator new 获得的指针以及其他技术来生成高效的 valarray。——注结束]
- 5. 下标运算符返回的引用在对该数组调用成员函数 resize(size_t, T)（26.7.2.8）之前或该数组的生命周期结束之前（以先发生者为准）始终有效。

### 26.7.2.5 valarray 子集操作 [valarray.sub]

- 1. 成员 operator[] 被重载，以提供从 *this 控制的元素中选择元素序列的多种方式。这些操作中的每一个都返回数组的一个子集。const 限定版本将此子集作为一个新的 valarray 对象返回。非 const 版本返回一个类模板对象，该对象对原始数组具有引用语义，并与 operator= 和其他赋值运算符的各种重载配合工作，以允许对受控序列进行选择性替换（切片）。在每种情况下，所选元素必须存在。

```
valarray operator[](slice slicearr) const;
```

- 2. Returns: 一个 valarray，包含由 slicearr 指定的受控序列中的那些元素。[示例：const valarray<char> v0("abcdefghijklmnop", 16); //v0[slice(2, 5, 3)] 返回 valarray<char>("cfilo", 5)

