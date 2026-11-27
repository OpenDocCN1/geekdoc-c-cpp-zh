
slice_array<T> operator[](slice slicearr);

3 返回：一个持有由 slicearr 选择的受控序列元素引用的对象。

[示例:
    valarray<char> v0("abcdefghijklmnop", 16);
    valarray<char> v1("ABCDEFG", 5);
    v0[slice(2, 5, 3)] = v1;
    // v0 == valarray<char>("abAdEeGhCjKlDmEnOp", 16);
— 示例结束]

valarray operator[](const gslice& gslicearr) const;

4 返回：一个包含由 gslicearr 指定的受控序列中那些元素的 valarray。

[示例:
    const valarray<char> v0("abcdefghijklmnop", 16);
    const size_t t_lv[] = { 2, 3 };
    const size_t t_dv[] = { 7, 2 };
    const valarray<size_t> len(t_lv, 2), str(t_dv, 2);
    // v0[gslice(3, len, str)] returns
    // valarray<char>("dfhkmo", 6)
— 示例结束]

gslice_array<T> operator[](const gslice& gslicearr);

5 返回：一个持有由 gslicearr 选择的受控序列元素引用的对象。

[示例:
    valarray<char> v0("abcdefghijklmnop", 16);
    valarray<char> v1("ABCDEFG", 6);
    const size_t t_lv[] = { 2, 3 };
    const size_t t_dv[] = { 7, 2 };
    const valarray<size_t> len(t_lv, 2), str(t_dv, 2);
    v0[gslice(3, len, str)] = v1;
    // v0 == valarray<char>("abcAeBgCjDlEnFOp", 16)
— 示例结束]

valarray operator[](const valarray<bool>& boolarr) const;

6 返回：一个包含由 boolarr 指定的受控序列中那些元素的 valarray。

[示例:
    const valarray<char> v0("abcdefghijklmnop", 16);
    const bool vb[] = { false, false, true, true, true, false };
    // v0[valarray<bool>(vb, 6)] returns
    // valarray<char>("cdef", 3)
— 示例结束]

mask_array<T> operator[](const valarray<bool>& boolarr);

7 返回：一个持有由 boolarr 选择的受控序列元素引用的对象。

[示例:
    valarray<char> v0("abcdefghijklmnop", 16);
    valarray<char> v1("ABC", 3);
    const bool vb[] = { false, false, true, true, true, false };
    v0[valarray<bool>(vb, 6)] = v1;
    // v0 = valarray<char>("abABeGhijXlmnop", 16);
— 示例结束]

valarray operator[](const valarray<size_t>& indarr) const;

8 返回：一个包含由 indarr 指定的受控序列中那些元素的 valarray。

[示例:
    const valarray<char> v0("abcdefghijklmnop", 16);
    const size_t vi[] = { 7, 5, 2, 3, 8 };
    // v0[valarray<size_t>(vi, 5)] returns
    // valarray<char>("HfcdI", 5)
— 示例结束]

indirect_array<T> operator[](const valarray<size_t>& indarr);

9 返回：一个持有由 indarr 选择的受控序列元素引用的对象。

[示例:
    valarray<char> v0("abcdefghijklmnop", 16);
    valarray<char> vi("ABCDE", 5);
    const size_t vt[] = { 7, 5, 2, 3, 8 };
    v0[valarray<size_t> t2(vi, 5)] = v1;
    // v0 == valarray<char>("aDcBeGhEjXlmnop", 16);
— 示例结束]

### 26.7.2.6 valarray 一元运算符 [valarray.unary]

```
valarray operator+() const;
valarray operator-() const;
valarray operator~() const;
valarray<bool> operator!() const;
```

1 要求：这些运算符中的每一个只能针对类型 T 实例化，该类型 T 可以对其应用指示的运算符，并且指示的运算符返回的值类型为 T（对于 operator!() 则为 bool），或者可以明确地隐式转换为类型 T（对于 operator!() 则为 bool）。

2 返回：一个长度为 size() 的 valarray。返回数组中的每个元素都用对数组中对应元素应用指示运算符的结果进行初始化。

### 26.7.2.7 valarray 复合赋值 [valarray.cassign]

```
valarray& operator*= (const valarray& v);
valarray& operator/= (const valarray& v);
valarray& operator%= (const valarray& v);
valarray& operator+= (const valarray& v);
valarray& operator-= (const valarray& v);
valarray& operator^= (const valarray& v);
valarray& operator&= (const valarray& v);
valarray& operator|= (const valarray& v);
valarray& operator<<=(const valarray& v);
valarray& operator>>=(const valarray& v);
```

1 要求：size() == v.size()。这些运算符中的每一个只能针对类型 T 实例化，前提是指示的运算符可以应用于两个类型 T 的操作数。valarray 复合赋值运算符左侧的一个元素的值不依赖于该左侧另一个元素的值。

Effects：这些运算符中的每一个都对 *this 的每个元素和 v 的对应元素执行指示的操作。
Returns：*this。
Remarks：复合赋值左侧出现数组不会使对数组元素的引用或指针失效。

```
valarray& operator*= (const T& v);
valarray& operator/= (const T& v);
valarray& operator%= (const T& v);
valarray& operator+= (const T& v);
valarray& operator-= (const T& v);
valarray& operator^= (const T& v);
valarray& operator&= (const T& v);
valarray& operator|= (const T& v);
valarray& operator<<= (const T& v);
valarray& operator>>= (const T& v);
```

要求：这些运算符中的每一个只能针对类型 T 实例化，前提是指示的运算符可以应用于两个类型 T 的操作数。
Effects：这些运算符中的每一个都将指示的操作应用于 *this 和 v 的每个元素。
Returns：*this。
Remarks：复合赋值左侧出现数组不会使对数组元素的引用或指针失效。

### 26.7.2.8 valarray 成员函数 [valarray.members]

```
void swap(valarray& v) noexcept;
```

Effects：*this 获得 v 的值。v 获得 *this 的值。
Complexity：常数时间。

```
size_t size() const;
```

返回：数组中的元素数量。
Complexity：常数时间。

```
T sum() const;
```

要求：size() > 0。此函数只能针对可以对其应用 operator+= 的类型 T 实例化。
返回：数组中所有元素的和。如果数组长度为 1，则返回元素 0 的值。否则，返回值是通过将 operator+= 应用于数组中某个元素的副本和数组中所有其他元素（顺序未指定）来计算的。

```
T min() const;
```

要求：size() > 0
返回：*this 中包含的最小值。对于长度为 1 的数组，返回元素 0 的值。对于所有其他数组长度，使用 operator< 进行判定。

```
T max() const;
```

要求：size() > 0。
返回：*this 中包含的最大值。对于长度为 1 的数组，返回元素 0 的值。对于所有其他数组长度，使用 operator< 进行判定。

```
valarray shift(int n) const;
```

返回：一个长度为 size() 的 valarray，其中每个元素 I 在 I + n 非负且小于 size() 时为 (*this)[I + n]，否则为 T()。[注：如果将元素零视为最左侧元素，则正值 n 将元素向左移动 n 位，并用零填充。— 注结束]

[示例：如果参数的值为 -2，则结果的前两个元素将被值初始化（8.6）；结果的第三个元素将被赋予参数的第一个元素的值，等等。— 示例结束]

```
valarray cshift(int n) const;
```

返回：一个长度为 size() 的 valarray，它是 *this 的循环移位。如果将元素零视为最左侧元素，则非负值 n 将元素循环左移 n 位，负值 n 将元素循环右移 -n 位。

```
valarray apply(T func(T)) const;
valarray apply(T func(const T&)) const;
```

返回：一个长度为 size() 的 valarray。返回数组中的每个元素都被赋予将参数函数应用于 *this 中对应元素所返回的值。

```
void resize(size_t sz, T c = T());
```

Effects：将 *this 数组的长度更改为 sz，然后将每个元素赋予第二个参数的值。调整大小会使数组中所有元素的指针和引用失效。

### 26.7.3 valarray 非成员操作

[valarray.nonmembers]

### 26.7.3.1 valarray 二元运算符

[valarray.binary]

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
template<class T> valarray<T> operator&&
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator||
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator==
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator!=
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator<
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator>
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator<=
(const valarray<T>&, const valarray<T>&);
template<class T> valarray<T> operator>=
(const valarray<T>&, const valarray<T>&);
```

要求：这些运算符中的每一个只能针对类型 T 实例化，该类型 T 可以对其应用指示的运算符，并且指示的运算符返回的值类型为 T 或可以明确地隐式转换为类型 T。参数数组长度相同。
返回：一个长度等于参数数组长度的 valarray。返回数组中的每个元素都用将指示的运算符应用于对应
