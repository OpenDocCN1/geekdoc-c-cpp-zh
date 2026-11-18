

这个成员函数将 *this 数组的长度更改为 sz，然后为每个元素赋予第二个参数的值。调整大小会使数组中所有元素的指针和引用失效。

## 26.6.3 valarray 非成员操作

### 26.6.3.1 valarray 二元运算符

```
template<class T> valarray<T> operator*
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator/
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator%
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator+
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator-
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator&
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator|
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator^
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator<<
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator>>
(const valarray<T>&, const valarray<T>&);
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
template<class T> valarray<T> operator&&
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator||
(const valarray<T>&, const valarray<T>&);
```

- 1 这些运算符中的每一个只能针对类型 T 实例化，其中指示的运算符可以应用于 T，并且该运算符返回的值类型为 T 或可以无歧义地隐式转换为类型 T。

- 2 这些运算符中的每一个都返回一个数组，其长度等于参数数组的长度。返回数组中的每个元素都用将指示的运算符应用于参数数组中对应元素的结果进行初始化。

- 3 如果参数数组长度不相同，则行为未定义。

```
template<class T2> valarray<T2> operator* (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator* (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator/ (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator/ (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator% (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator% (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator+ (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator+ (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator- (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator- (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator& (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator& (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator| (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator| (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator^ (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator^ (const T2&, const valarray<T>&);
template<class T2> valarray<T2> operator<< (const valarray<T>&, const T2&);
template<class T2> valarray<T2> operator>> (const valarray<T>&, const T2&);
template<class T> valarray<T> operator& (const T&, const valarray<T>&);
template<class T> valarray<T> operator| (const T&, const valarray<T>&);
```

```
template<class T> valarray<T> operator<<(const valarray<T>&, const T&);
template<class T> valarray<T> operator<<(const T&, const valarray<T>&);
template<class T> valarray<T> operator>>(const valarray<T>&, const T&);
template<class T> valarray<T> operator>>(const T&, const valarray<T>&);
```

- 4 这些运算符中的每一个只能针对类型 T 实例化，其中指示的运算符可以应用于 T，并且该运算符返回的值类型为 T 或可以无歧义地隐式转换为类型 T。

- 5 这些运算符中的每一个都返回一个数组，其长度等于数组参数的长度。返回数组中的每个元素都用将指示的运算符应用于数组参数中对应元素和非数组参数的结果进行初始化。

### 26.6.3.2 valarray 逻辑运算符

[valarray.comparison]

```
template<class T> valarray<bool> operator==(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator!=(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator<(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator>(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator<=(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator>=(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator&&(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator||(const valarray<T>&, const valarray<T>&);
```

- 1 这些运算符中的每一个只能针对类型 T 实例化，其中指示的运算符可以应用于 T，并且该运算符返回的值类型为 bool 或可以无歧义地隐式转换为类型 bool。

- 2 这些运算符中的每一个都返回一个布尔数组，其长度等于数组参数的长度。返回数组中的每个元素都用将指示的运算符应用于参数数组中对应元素的结果进行初始化。

- 3 如果两个数组参数长度不相同，则行为未定义。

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

这些运算符中的每一个只能针对类型 T 实例化，其中指示的运算符可以应用于 T，并且该运算符返回的值类型为 bool 或可以无歧义地隐式转换为类型 bool。

这些运算符中的每一个都返回一个布尔数组，其长度等于数组参数的长度。返回数组中的每个元素都用将指示的运算符应用于数组参数中对应元素和非数组参数的结果进行初始化。

### 26.6.3.3 valarray 超越函数

```
template<class T> valarray<T> abs (const valarray<T>&b);
template<class T> valarray<T> acos (const valarray<T>&b);
template<class T> valarray<T> asin (const valarray<T>&b);
template<class T> valarray<T> atan (const valarray<T>&b);
template<class T> valarray<T> atan2(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> atan2(const valarray<T>&b, const T&);
template<class T> valarray<T> atan2(const T&, const valarray<T>&b);
template<class T> valarray<T> cos (const valarray<T>&b);
template<class T> valarray<T> cosh (const valarray<T>&b);
template<class T> valarray<T> exp (const valarray<T>&b);
template<class T> valarray<T> log (const valarray<T>&b);
template<class T> valarray<T> log10(const valarray<T>&b);
template<class T> valarray<T> pow(const valarray<T>&b, const valarray<T>&b);
template<class T> valarray<T> pow (const valarray<T>&b, const T&);
template<class T> valarray<T> pow (const T&, const valarray<T>&b);
template<class T> valarray<T> sin (const valarray<T>&b);
template<class T> valarray<T> sinh (const valarray<T>&b);
template<class T> valarray<T> sqrt (const valarray<T>&b);
template<class T> valarray<T> tan (const valarray<T>&b);
template<class T> valarray<T> tanh (const valarray<T>&b);
```

这些函数中的每一个只能针对类型 T 实例化，其中带有指示名称的（未限定）唯一函数可以应用于 T。该函数应返回类型为 T 的值或可以无歧义地隐式转换为类型 T 的值。

### 26.6.3.4 valarray 专用算法

```
template<class T> void swap(valarray<T>& x, valarray<T>& y) noexcept;
```

效果：x.swap(y)。

## 26.6.4 类 slice

### 26.6.4.1 类 slice 概述

```
namespace std {
class slice {
public:
slice();
slice(size_t, size_t, size_t);
};
```

