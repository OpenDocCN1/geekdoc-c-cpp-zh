

返回：一个 vector<result_type>，其 size 成员返回 n，其 operator[] 成员在以参数 k 调用时返回 ρk，其中 k = 0, ..., n。

### 26.6.9 低质量随机数生成 [c.math.rand]

[注：头文件 <cstdlib>（18.22）声明了本小节中描述的函数。——注 结束]

```
int rand();
void srand(unsigned int seed);
```

- 2 效果：rand 和 srand 函数具有 C 标准库中指定的语义。

- 3 备注：实现可以指定特定库函数可能会调用 rand。rand 函数是否可能引入数据竞争（17.5.5.9）由实现定义。[注：本国际标准（26.6）中的其他随机数生成设施通常优于 rand，因为 rand 的底层算法未指定。因此使用 rand 继续是不可移植的，具有不可预测且存疑的质量和性能。——注 结束]

另请参见：ISO C 7.22.2

## 26.7 数值数组 [numarray]

### 26.7.1 头文件 <valarray> 概要 [valarray.syn]

```
#include <initializer_list>
```

```
namespace std {
template<class T> class valarray; // An array of type T
class slice; // a BLAS-like slice out of an array
template<class T> class slice_array;
class gslice; // a generalized slice out of an array
template<class T> class gslice_array;
template<class T> class mask_array; // a masked array
template<class T> class indirect_array; // an indirect array
template<class T> void swap(valarray<T>&, valarray<T>&) noexcept;
template<class T> valarray<T> operator+(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator+(const valarray<T>&, const T&);
template<class T> valarray<T> operator+(const T&, const valarray<T>&);
template<class T> valarray<T> operator-(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator-(const valarray<T>&, const T&);
template<class T> valarray<T> operator-(const T&, const valarray<T>&);
template<class T> valarray<T> operator*(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator*(const valarray<T>&, const T&);
template<class T> valarray<T> operator*(const T&, const valarray<T>&);
template<class T> valarray<T> operator/(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator/(const valarray<T>&, const T&);
template<class T> valarray<T> operator/(const T&, const valarray<T>&);
template<class T> valarray<T> operator%(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator%(const valarray<T>&, const T&);
template<class T> valarray<T> operator%(const T&, const valarray<T>&);
template<class T> valarray<T> operator^ (const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator^ (const valarray<T>&, const T&);
template<class T> valarray<T> operator^ (const T&, const valarray<T>&);
template<class T> valarray<T> operator&(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator&(const valarray<T>&, const T&);
template<class T> valarray<T> operator&(const T&, const valarray<T>&);
template<class T> valarray<T> operator|(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator|(const valarray<T>&, const T&);
template<class T> valarray<T> operator|(const T&, const valarray<T>&);
template<class T> valarray<T> operator<<(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator<<(const valarray<T>&, const T&);
template<class T> valarray<T> operator>>(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator>>(const valarray<T>&, const T&);
template<class T> valarray<T> operator&&(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator&&(const valarray<T>&, const T&);
template<class T> valarray<T> operator&&(const T&, const valarray<T>&);
template<class T> valarray<T> operator||(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator||(const valarray<T>&, const T&);
template<class T> valarray<T> operator||(const T&, const valarray<T>&);
template<class T> valarray<T> operator! (const valarray<T>&);
}
```

```
template<class T> valarray<T> operator~ (const valarray<T>&, const T&);
template<class T> valarray<T> operator* (const T&, const valarray<T>&);
template<class T> valarray<T> operator* (const valarray<T>&, const T&);
template<class T> valarray<T> operator/ (const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator/ (const T&, const valarray<T>&);
template<class T> valarray<T> operator/ (const valarray<T>&, const T&);
template<class T> valarray<T> operator% (const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator% (const T&, const valarray<T>&);
template<class T> valarray<T> operator% (const valarray<T>&, const T&);
template<class T> valarray<T> operator& (const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator& (const T&, const valarray<T>&);
template<class T> valarray<T> operator& (const valarray<T>&, const T&);
template<class T> valarray<T> operator| (const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator| (const T&, const valarray<T>&);
template<class T> valarray<T> operator| (const valarray<T>&, const T&);
```

```
template<class T> valarray<bool> operator&& (const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator&& (const valarray<T>&, const T&);
template<class T> valarray<bool> operator&& (const T&, const valarray<T>&);
template<class T> valarray<bool> operator|| (const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator|| (const valarray<T>&, const T&);
template<class T> valarray<bool> operator|| (const T&, const valarray<T>&);
```

```
template<class T>
valarray<bool> operator==(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator==(const valarray<T>&, const T&);
template<class T> valarray<bool> operator==(const T&, const valarray<T>&);
template<class T>
valarray<bool> operator!=(const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator!=(const valarray<T>&, const T&);
template<class T> valarray<bool> operator!=(const T&, const valarray<T>&);
```

```
template<class T>
valarray<bool> operator< (const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator< (const valarray<T>&, const T&);
template<class T> valarray<bool> operator< (const T&, const valarray<T>&);
template<class T>
valarray<bool> operator> (const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator> (const valarray<T>&, const T&);
template<class T> valarray<bool> operator> (const T&, const valarray<T>&);
template<class T>
valarray<bool> operator<= (const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator<= (const valarray<T>&, const T&);
template<class T> valarray<bool> operator<= (const T&, const valarray<T>&);
template<class T>
valarray<bool> operator>= (const valarray<T>&, const valarray<T>&);
template<class T> valarray<bool> operator>= (const valarray<T>&, const T&);
template<class T> valarray<bool> operator>= (const T&, const valarray<T>&);
```

```
template<class T> valarray<T> abs (const valarray<T>&);
template<class T> valarray<T> acos (const valarray<T>&);
```

```
template<class T> valarray<T> asin (const valarray<T>&);
template<class T> valarray<T> atan (const valarray<T>&);
template<class T> valarray<T> atan2(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> atan2(const valarray<T>&, const T&);
template<class T> valarray<T> atan2(const T&, const valarray<T>&);
template<class T> valarray<T> cos (const valarray<T>&);
template<class T> valarray<T> cosh (const valarray<T>&);
template<class T> valarray<T> exp (const valarray<T>&);
template<class T> valarray<T> log (const valarray<T>&);
template<class T> valarray<T> log10(const valarray<T>&);
template<class T> valarray<T> pow(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> pow(const valarray<T>&, const T&);
template<class T> valarray<T> pow(const T&, const valarray<T>&);
template<class T> valarray<T> sin (const valarray<T>&);
template<class T> valarray<T> sinh (const valarray<T>&);
template<class T> valarray<T> sqrt (const valarray<T>&);
template<class T> valarray<T> tan (const valarray<T>&);
template<class T> valarray<T> tanh (const valarray<T>&);
template <class T> unspecified begin(valarray<T>& v);
template <class T> unspecified begin(const valarray<T>& v);
template <class T> unspecified end(valarray<T>& v);
template <class T> unspecified end(const valarray<T>& v);
}
```

- 1 头文件 `<valarray>` 定义了五个类模板（valarray、`slice_array`、`gslice_array`、`mask_array` 和 `indirect_array`）、两个类（`slice` 和 `gslice`）以及一系列相关函数模板，用于表示和操作值数组。

- 2 `valarray` 数组类被定义为不存在某些形式的别名，从而允许对这些类的操作进行优化。

- 3 允许任何返回 `valarray<T>` 的函数返回另一种类型的对象，前提是 `valarray<T>` 的所有 const 成员函数也适用于该类型。此返回类型在最深层嵌套的参数类型之上不得增加超过两层的模板嵌套。275

- 4 引入此类替换类型的实现应按以下方式提供额外的函数和运算符：

- (4.1) — 对于除 `begin` 和 `end`（26.7.10）之外的每个接受 `const valarray<T>&` 的函数，应添加接受替换类型的相同函数；

- (4.2) — 对于每个接受两个 `const valarray<T>&` 参数的函数，应添加接受 `const valarray<T>&` 和替换类型的每种组合的相同函数。

- 5 特别是，实现应允许从此类替换类型构造 `valarray<T>`，并允许将此类类型赋值和复合赋值给 `valarray<T>`、`slice_array<T>`、`gslice_array<T>`、`mask_array<T>` 和 `indirect_array<T>` 对象。

- 6 如果没有足够的资源来执行操作，这些库函数可以抛出 `bad_alloc`（18.6.3.1）异常。请注意，并非强制抛出该异常。

275) 附录 B 建议递归嵌套模板实例化的最小数量。此要求因此间接暗示了 valarray 表达式的最小允许复杂度。

