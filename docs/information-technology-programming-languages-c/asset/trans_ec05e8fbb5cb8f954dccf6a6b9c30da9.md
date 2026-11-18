
);
}

- 此模板是掩码下标运算符使用的辅助模板：
  mask_array<T> valarray<T>::operator[] (const valarray<bool>&).

- 它对由布尔掩码指定的数组子集具有引用语义。因此，表达式 a[mask] = b; 的效果是将 b 的元素赋值给 a 中的掩码元素（即掩码中对应元素为真的那些元素。）

## 29.7.8.2 mask_array 赋值 [mask.array.assign]

```
void operator=(const valarray<T>&) const;
const mask_array& operator=(const mask_array&) const;
```

- 这些赋值运算符具有引用语义，将参数数组元素的值赋给其所引用的 valarray<T> 对象的选定元素。

## 29.7.8.3 mask_array 复合赋值 [mask.array.comp.assign]

```
void operator*=(const valarray<T>&) const;
void operator/=(const valarray<T>&) const;
void operator%=(const valarray<T>&) const;
void operator+=(const valarray<T>&) const;
void operator-=(const valarray<T>&) const;
void operator&=(const valarray<T>&) const;
void operator|=(const valarray<T>&) const;
void operator^=(const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;
```

- 这些复合赋值运算符具有引用语义，将指示的运算应用于参数数组的元素以及掩码对象所引用的 valarray<T> 对象的选定元素。

## 29.7.8.4 mask_array 填充函数 [mask.array.fill]

```
void operator=(const T&) const;
```

- 此函数具有引用语义，将其参数的值赋给 mask_array 对象所引用的 valarray<T> 对象的元素。

## 29.7.9 类模板 indirect_array [template.indirect.array]

### 29.7.9.1 类模板 indirect_array 概述 [template.indirect.array.overview]

```
namespace std {
template <class T> class indirect_array {
public:
using value_type = T;

void operator=(const valarray<T>&) const;
void operator*=(const valarray<T>&) const;
void operator/=(const valarray<T>&) const;
void operator%=(const valarray<T>&) const;
void operator+=(const valarray<T>&) const;
void operator-=(const valarray<T>&) const;
void operator&=(const valarray<T>&) const;
void operator|=(const valarray<T>&) const;
void operator^=(const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;

indirect_array(const indirect_array&);
~indirect_array();
const indirect_array& operator=(const indirect_array&) const;
void operator=(const T&) const;

indirect_array() = delete;        // as implied by declaring copy constructor above
};
```

- 此模板是间接下标运算符使用的辅助模板

```
indirect_array<T> valarray<T>::operator[] (const valarray<size_t>&).
```

- 它对由 indirect_array 指定的数组子集具有引用语义。因此，表达式 a[indirect] = b; 的效果是将 b 的元素赋值给 a 中索引出现在 indirect 中的元素。

### 29.7.9.2 indirect_array 赋值

```
void operator=(const valarray<T>&) const;
const indirect_array& operator=(const indirect_array&) const;
```

- 这些赋值运算符具有引用语义，将参数数组元素的值赋给其所引用的 valarray<T> 对象的选定元素。

- 如果 indirect_array 在其所引用的 valarray<T> 对象中多次指定同一元素，则行为未定义。

```
[Example:
int addr[] = {2, 3, 1, 4, 4};
valarray<size_t> indirect(addr, 5);
valarray<double> a(0., 10), b(1., 5);
a[indirect] = b;
results in undefined behavior since element 4 is specified twice in the indirection. — end example]
```

### 29.7.9.3 indirect_array 复合赋值

```
void operator*=(const valarray<T>&) const;
void operator/=(const valarray<T>&) const;
void operator%=(const valarray<T>&) const;
void operator+=(const valarray<T>&) const;
void operator-=(const valarray<T>&) const;
void operator&=(const valarray<T>&) const;
void operator|=(const valarray<T>&) const;
void operator^= (const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;
```

- 这些复合赋值运算符具有引用语义，将指示的运算应用于参数数组的元素以及 indirect_array 对象所引用的 valarray<T> 对象的选定元素。

- 如果 indirect_array 在其所引用的 valarray<T> 对象中多次指定同一元素，则行为未定义。

### 29.7.9.4 indirect_array 填充函数

```
void operator=(const T&) const;
```

此函数具有引用语义，将其参数的值赋给 indirect_array 对象所引用的 valarray<T> 对象的元素。

## 29.7.10 valarray 范围访问

在以下 begin 和 end 函数模板中，unspecified1 是满足可变随机访问迭代器（27.2.7）和连续迭代器（27.2.1）要求的类型，其 value_type 为模板参数 T，其引用类型为 T&。unspecified2 是满足常量随机访问迭代器（27.2.7）和连续迭代器（27.2.1）要求的类型，其 value_type 为模板参数 T，其引用类型为 const T&。

为数组返回的 begin 和 end 迭代器保证在对该数组调用成员函数 resize(size_t, T)（29.7.2.8）之前或该数组的生命周期结束之前（以先发生者为准）保持有效。

```
template <class T> unspecified1 begin(valarray<T>& v);
template <class T> unspecified2 begin(const valarray<T>& v);
```

返回：引用数组中第一个值的迭代器。

```
template <class T> unspecified1 end(valarray<T>& v);
template <class T> unspecified2 end(const valarray<T>& v);
```

返回：引用数组中最后一个值之后位置的迭代器。

## 29.8 泛化数值运算

### 29.8.1 头文件 <numeric> 概要

```
namespace std {
// 29.8.2, accumulate
template<class InputIterator, class T>
T accumulate(InputIterator first, InputIterator last, T init);
template<class InputIterator, class T, class BinaryOperation>
T accumulate(InputIterator first, InputIterator last, T init,
BinaryOperation binary_op);
// 29.8.3, reduce
template<class InputIterator>
typename iterator_traits<InputIterator>::value_type
reduce(InputIterator first, InputIterator last);
template<class InputIterator, class T>
T reduce(InputIterator first, InputIterator last, T init);
template<class InputIterator, class T, class BinaryOperation>
T reduce(InputIterator first, InputIterator last, T init,
BinaryOperation binary_op);
template<class ExecutionPolicy, class ForwardIterator>
typename iterator_traits<ForwardIterator>::value_type
reduce(ExecutionPolicy&& exec, // see §28.4.5
ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator, class T>
T reduce(ExecutionPolicy&& exec, // see §28.4.5
ForwardIterator first, ForwardIterator last, T init);
template<class ExecutionPolicy, class ForwardIterator, class T,
class BinaryOperation>
T reduce(ExecutionPolicy&& exec, // see §28.4.5
ForwardIterator first, ForwardIterator last, T init,
BinaryOperation binary_op);
```

```cpp
// 29.8.4, inner product
template <class InputIterator1, class InputIterator2, class T>
  T inner_product(InputIterator1 first1, InputIterator1 last1,
                  InputIterator2 first2, T init);

template <class InputIterator1, class InputIterator2, class T,
            class BinaryOperation1, class BinaryOperation2>
  T inner_product(InputIterator1 first1, InputIterator1 last1,
                  InputIterator2 first2, T init,
                  BinaryOperation1 binary_op1,
                  BinaryOperation2 binary_op2);
```

```cpp
// 29.8.5, transform reduce
template <class InputIterator1, class InputIterator2, class T>
  T transform_reduce(InputIterator1 first1, InputIterator1 last1,
                     InputIterator2 first2,
                     T init);

template <class InputIterator1, class InputIterator2, class T,
          class BinaryOperation1, class BinaryOperation2>
  T transform_reduce(InputIterator1 first1, InputIterator1 last1,
                     InputIterator2 first2, T init,
                     BinaryOperation1 binary_op1,
                     BinaryOperation2 binary_op2);

template <class InputIterator1, class InputIterator2, class T,
          class BinaryOperation, class UnaryOperation>
  T transform_reduce(InputIterator1 first, InputIterator1 last,
                     T init,
                     BinaryOperation binary_op, UnaryOperation unary_op);

template <class ExecutionPolicy, class ForwardIterator1, class ForwardIterator2, class T>
  T transform_reduce(ExecutionPolicy&& exec, // see 28.4.5
                     ForwardIterator1 first1, ForwardIterator1 last1,
                     ForwardIterator2 first2,
                     T init);

template <class ExecutionPolicy,
          class ForwardIterator1, class ForwardIterator2, class T,
          class BinaryOperation1, class BinaryOperation2>
  T transform_reduce(ExecutionPolicy&& exec, // see 28.4.5
                     ForwardIterator1 first1, ForwardIterator1 last1,
                     ForwardIterator2 first2, T init,
                     BinaryOperation1 binary_op1,
                     BinaryOperation2 binary_op2);

template <class ExecutionPolicy, class ForwardIterator, class T,
          class BinaryOperation, class UnaryOperation>
  T transform_reduce(ExecutionPolicy&& exec, // see 28.4.5
                     ForwardIterator first, ForwardIterator last,
                     T init,
                     BinaryOperation binary_op, UnaryOperation unary_op);
```

```cpp
// 29.8.6, partial sum
template <class InputIterator, class OutputIterator>
  OutputIterator partial_sum(InputIterator first,
                             InputIterator last,
```
