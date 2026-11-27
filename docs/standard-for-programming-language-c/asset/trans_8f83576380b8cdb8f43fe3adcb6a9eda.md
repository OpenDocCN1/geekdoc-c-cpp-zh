
参数数组的元素。

```
template<class T> valarray<T> operator* (const valarray<T>&, const T&);
template<class T> valarray<T> operator* (const T&, const valarray<T>&);
template<class T> valarray<T> operator/ (const valarray<T>&, const T&);
template<class T> valarray<T> operator/ (const T&, const valarray<T>&);
template<class T> valarray<T> operator% (const valarray<T>&, const T&);
template<class T> valarray<T> operator% (const T&, const valarray<T>&);
template<class T> valarray<T> operator+ (const valarray<T>&, const T&);
template<class T> valarray<T> operator+ (const T&, const valarray<T>&);
template<class T> valarray<T> operator- (const valarray<T>&, const T&);
template<class T> valarray<T> operator- (const T&, const valarray<T>&);
template<class T> valarray<T> operator^ (const valarray<T>&, const T&);
template<class T> valarray<T> operator^ (const T&, const valarray<T>&);
template<class T> valarray<T> operator& (const valarray<T>&, const T&);
template<class T> valarray<T> operator& (const T&, const valarray<T>&);
template<class T> valarray<T> operator| (const valarray<T>&, const T&);
template<class T> valarray<T> operator| (const T&, const valarray<T>&);
template<class T> valarray<T> operator<<(const valarray<T>&, const T&);
template<class T> valarray<T> operator<<(const T&, const valarray<T>&);
template<class T> valarray<T> operator>>(const valarray<T>&, const T&);
template<class T> valarray<T> operator>>(const T&, const valarray<T>&);
```

3 要求：这些运算符仅可针对类型 T 实例化，其中指示的运算符可应用于 T，且该运算符返回的值类型为 T 或可明确地隐式转换为类型 T。

4 返回：一个 valarray，其长度等于数组参数的长度。返回数组中的每个元素都用将指示的运算符应用于数组参数的对应元素和非数组参数的结果进行初始化。

### 26.7.3.2 valarray 逻辑运算符 [valarray.comparison]

```
template<class T> valarray<bool> operator==
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator!= 
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator<
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator>
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator<=
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator>=
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator&&
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator||
(const valarray<T>&, const valarray<T>&);
```

1 要求：这些运算符仅可针对类型 T 实例化，其中指示的运算符可应用于 T，且该运算符返回的值类型为 bool 或可明确地隐式转换为类型 bool。两个数组参数的长度相同。

2 返回：一个 valarray<bool>，其长度等于数组参数的长度。返回数组中的每个元素都用将指示的运算符应用于参数数组的对应元素的结果进行初始化。

```
template<class T> valarray<bool> operator==(const valarray<T>&, const T&);
template<class T> valarray<bool> operator==(const T&, const valarray<T>&);
template<class T> valarray<bool> operator!=(const valarray<T>&, const T&);
template<class T> valarray<bool> operator!=(const T&, const valarray<T>&);
template<class T> valarray<bool> operator<(const valarray<T>&, const T&);
template<class T> valarray<bool> operator<(const T&, const valarray<T>&);
template<class T> valarray<bool> operator>(const valarray<T>&, const T&);
template<class T> valarray<bool> operator>(const T&, const valarray<T>&);
template<class T> valarray<bool> operator<=(const valarray<T>&, const T&);
template<class T> valarray<bool> operator<=(const T&, const valarray<T>&);
template<class T> valarray<bool> operator>=(const valarray<T>&, const T&);
template<class T> valarray<bool> operator>=(const T&, const valarray<T>&);
template<class T> valarray<bool> operator&&(const valarray<T>&, const T&);
template<class T> valarray<bool> operator&&(const T&, const valarray<T>&);
template<class T> valarray<bool> operator||(const valarray<T>&, const T&);
template<class T> valarray<bool> operator||(const T&, const valarray<T>&);
```

要求：这些运算符仅可针对类型 T 实例化，其中指示的运算符可应用于 T，且该运算符返回的值类型为 bool 或可明确地隐式转换为类型 bool。

返回：一个 valarray<bool>，其长度等于数组参数的长度。返回数组中的每个元素都用将指示的运算符应用于数组的对应元素和非数组参数的结果进行初始化。

### 26.7.3.3 valarray 超越函数

```
template<class T> valarray<T> abs (const valarray<T>&);
template<class T> valarray<T> acos (const valarray<T>&);
template<class T> valarray<T> asin (const valarray<T>&);
template<class T> valarray<T> atan (const valarray<T>&);
template<class T> valarray<T> atan2
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> atan2(const T&, const valarray<T>&);
template<class T> valarray<T> atan2(const valarray<T>&, const T&);
template<class T> valarray<T> cos (const valarray<T>&);
template<class T> valarray<T> cosh (const valarray<T>&);
template<class T> valarray<T> exp (const valarray<T>&);
template<class T> valarray<T> log (const valarray<T>&);
template<class T> valarray<T> log10(const valarray<T>&);
template<class T> valarray<T> pow
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> pow (const valarray<T>&, const T&);
template<class T> valarray<T> pow (const T&, const valarray<T>&);
template<class T> valarray<T> sin (const valarray<T>&);
template<class T> valarray<T> sinh (const valarray<T>&);
template<class T> valarray<T> sqrt (const valarray<T>&);
template<class T> valarray<T> tan (const valarray<T>&);
template<class T> valarray<T> tanh (const valarray<T>&);
```

要求：这些函数仅可针对类型 T 实例化，其中带有指示名称的（未限定）唯一函数可应用于 T。该函数应返回类型为 T 的值或可明确地隐式转换为类型 T 的值。

### 26.7.3.4 valarray 专用算法

```
template<class T> void swap(valarray<T>& x, valarray<T>& y) noexcept;
```

1 作用：等效于 x.swap(y)。

### 26.7.4 类 slice

### 26.7.4.1 类 slice 概述

```
namespace std {
class slice {
public:
  slice();
  slice(size_t, size_t, size_t);

  size_t start() const;
  size_t size() const;
  size_t stride() const;
};
}
```

slice 类表示从数组中提取的类 BLAS 切片。此类切片由起始索引、长度和步长指定。280)

### 26.7.4.2 slice 构造函数

```
slice();
slice(size_t start, size_t length, size_t stride);
slice(const slice&);
```

默认构造函数等效于 slice(0, 0, 0)。仅提供默认构造函数以允许声明切片数组。带参数的 slice 构造函数接受起始索引、长度和步长参数。

[示例：slice(3, 8, 2) 构造一个切片，从数组中选取元素 3、5、7、... 17。—示例结束]

### 26.7.4.3 slice 访问函数

```
size_t start() const;
size_t size() const;
size_t stride() const;
```

返回：由 slice 对象指定的起始索引、长度或步长。

复杂度：常数时间。

### 26.7.5 类模板 slice_array

### 26.7.5.1 类模板 slice_array 概述

```
namespace std {
template <class T> class slice_array {
public:
  using value_type = T;
  void operator= (const valarray<T>&) const;
  void operator*= (const valarray<T>&) const;
  void operator/= (const valarray<T>&) const;
  void operator%= (const valarray<T>&) const;
  void operator+= (const valarray<T>&) const;
};
}
```

280) BLAS 是基本线性代数子程序（Basic Linear Algebra Subprograms）的缩写。C++ 程序可实例化此类。参见，例如，Dongarra、Du Croz、Duff 和 Hammarling 的《一组 3 级基本线性代数子程序》；技术报告 MCS-P1-0888，美国阿贡国家实验室，数学与计算机科学部，1988 年 8 月。
