

```
iterator end (valarray& va)
const_iterator end (const valarray& va)
```

- 两种形式都返回指向容器末尾（最后一个元素之后的位置）的随机访问迭代器。
- 迭代器类型的名称未定义。
- 如果容器为空，则这些调用等效于 `valarray::begin()`。
- 自 C++11 起可用。

## Valarray 运算符

一元 valarray 运算符的格式如下：

```
valarray valarray::unary-op () const
```

- 一元运算符返回一个新的 valarray，其中包含所有被 unary-op 修改的 *this 值。
- unary-op 可以是以下任意一个：
  - operator +
  - operator -
  - operator ~
  - operator !
- operator ! 的返回类型是 valarray<bool>。

二元 valarray 运算符（比较和赋值运算符除外）的格式如下：

```
valarray binary-op (const valarray& va1, const valarray& va2)
valarray binary-op (const valarray& va, const T& value)
valarray binary-op (const T& value, const valarray& va)
```

- 这些运算符返回一个与 va、va1 或 va2 具有相同元素数量的新 valarray。新 valarray 包含对每个值对计算 binary-op 的结果。
- 如果只有一个操作数作为单个值传递，则该操作数与 va 的每个元素结合。
- binary-op 可以是以下任意一个：
  - operator +
  - operator -
  - operator *
  - operator /
  - operator %
  - operator ^
  - operator &
  - operator |
  - operator <<
  - operator >>
- 如果 va1 和 va2 的元素数量不同，结果未定义。

逻辑和比较运算符遵循相同的架构。但是，它们的返回值是一个布尔值的 valarray：

```
valarray<bool> logical-op (const valarray& val1, const valarray& va2)
valarray<bool> logical-op (const valarray& va, const T& value)
valarray<bool> logical-op (const T& value, const valarray& va)
```

- 这些运算符返回一个与 va、va1 或 va2 具有相同元素数量的新 valarray。新 valarray 包含对每个值对计算 logical-op 的结果。
- 如果只有一个操作数作为单个值传递，则该操作数与 va 的每个元素结合。

logical-op 可以是以下任意一个：

- operator ==
- operator !=
- operator <
- operator <=
- operator >
- operator >=
- operator &&
- operator ||

- 如果 va1 和 va2 的元素数量不同，结果未定义。

同样，针对 valarray 定义了复合赋值运算符：

```
valarray& valarray::assign-op (const valarray& va)
valarray& valarray::assign-op (const T& value)
```

- 两种形式都对 *this 中的每个元素调用 assign-op，分别将 va 或 value 的相应元素作为第二个操作数。
- 它们返回对修改后的 valarray 的引用。

assign-op 可以是以下任意一个：

- operator +=
- operator -=
- operator *=
- operator /=
- operator %=
- operator &=
- operator |=
- operator ^=
- operator <<=
- operator >>=

- 如果 *this 和 va2 的元素数量不同，结果未定义。

- 只要 valarray 存在，且未调用修改 valarray 大小的函数，对修改元素的引用和指针保持有效。

## 超越函数

```
valarray abs (const valarray& va)
valarray pow (const valarray& va1, const valarray& va2)
valarray pow (const valarray& va, const T& value)
valarray pow (const T& value, const valarray& va)
valarray exp (const valarray& va)
valarray sqrt (const valarray& va)
valarray log (const valarray& va)
valarray log10 (const valarray& va)
valarray sin (const valarray& va)
valarray cos (const valarray& va)
valarray tan (const valarray& va)
valarray sinh (const valarray& va)
valarray cosh (const valarray& va)
valarray tanh (const valarray& va)
valarray asin (const valarray& va)
valarray acos (const valarray& va)
valarray atan (const valarray& va)
valarray atan2 (const valarray& va1, const valarray& va2)
valarray atan2 (const valarray& va, const T& value)
valarray atan2 (const T& value, const valarray& va)
```

- 所有这些函数都返回一个与 va、va1 或 va2 具有相同元素数量的新 valarray。新 valarray 包含对每个元素或元素对调用相应操作的结果。
- 如果 va1 和 va2 的元素数量不同，结果未定义。

## S.2.4 Valarray 子集类详解

本小节详细描述了 valarray 的子集类。但是，这些类非常简单，不提供许多操作。出于此原因，我仅提供它们的声明和少量说明。

## Class slice 和 Class slice_array

通过将 slice 用作非常量 valarray 的索引来创建 class slice_array 的对象：

```
namespace std {
  template <typename T>
  class valarray {
public:
    ...
    slice_array<T> operator[] (slice);
    ...
} };
```

class slice 的公共接口的精确定义如下：

```
namespace std {
class slice {
public:
    slice (); // empty subset
    slice (size_t start, size_t size, size_t stride);
    size_t start() const;
    size_t size() const;
    size_t stride() const;
};
}
```

默认构造函数创建一个空子集。使用 start()、size() 和 stride() 成员函数，可以查询 slice 的属性。

class slice_array 提供以下操作：

```
namespace std {
template <typename T>
class slice_array {
public:
    typedef T value_type;
    void operator= (const T&);
    void operator= (const valarray<T>&) const;
    void operator*= (const valarray<T>&) const;
    void operator/= (const valarray<T>&) const;
    void operator%= (const valarray<T>&) const;
    void operator+= (const valarray<T>&) const;
    void operator-= (const valarray<T>&) const;
    void operator&= (const valarray<T>&) const;
    void operator|= (const valarray<T>&) const;
    void operator^= (const valarray<T>&) const;
    void operator<<= (const valarray<T>&) const;
    void operator>>= (const valarray<T>&) const;
    slice_array ();
private:
    slice_array ();
};
```

```
slice_array(const slice_array&);
slice_array& operator=(const slice_array&);
...
};
}
```

请注意，class slice_array<> 纯粹旨在作为 slice 的内部辅助类，对用户应保持透明。因此，class slice_array<> 的所有构造函数和赋值运算符都是私有的。

## Class gslice 和 Class gslice_array

通过将 gslice 用作非常量 valarray 的索引来创建 class gslice_array 的对象：

```
namespace std {
    template <typename T>
    class valarray {
    public:
        ...
        gslice_array<T> operator[](const gslice&);
        ...
    };
};
```

gslice 的公共接口的精确定义如下：

```
namespace std {
    class gslice {
    public:
        gslice (); // empty subset
        gslice (size_t start,
                const valarray<size_t>& size,
                const valarray<size_t>& stride);
        size_t start() const;
        valarray<size_t> size() const;
        valarray<size_t> stride() const;
    };
};
```

默认构造函数创建一个空子集。使用 start()、size() 和 stride() 成员函数，可以查询 gslice 的属性。

class gslice_array 提供以下操作：

```
namespace std {
    template <typename T>
    class gslice_array {
```

```
public:
    typedef T value_type;

    void operator= (const T&);
    void operator= (const valarray<T>&) const;
    void operator*= (const valarray<T>&) const;
    void operator/= (const valarray<T>&) const;
    void operator%= (const valarray<T>&) const;
    void operator+= (const valarray<T>&) const;
    void operator-= (const valarray<T>&) const;
    void operator^= (const valarray<T>&) const;
    void operator&= (const valarray<T>&) const;
    void operator|= (const valarray<T>&) const;
    void operator<<= (const valarray<T>&) const;
    void operator>>= (const valarray<T>&) const;

    gslice_array();

private:
    gslice_array();
    gslice_array(const gslice_array<T>&);
    gslice_array& operator=(const gslice_array<T>&);
    ...
};

```

与 slice_array<> 类似，请注意 class gslice_array<> 纯粹旨在作为 gslice 的内部辅助类，对用户应保持透明。因此，class gslice_array<> 的所有构造函数和赋值运算符都是私有的。

## Class mask_array

通过将 valarray<bool> 用作非常量 valarray 的索引来创建 class mask_array 的对象：

```
namespace std {
    template <typename T>
    class valarray {
    public:
        ...
        mask_array<T> operator[] (const valarray<bool>&);
        ...
    };
};
```

class mask_array 提供以下操作：

```
namespace std {

```

