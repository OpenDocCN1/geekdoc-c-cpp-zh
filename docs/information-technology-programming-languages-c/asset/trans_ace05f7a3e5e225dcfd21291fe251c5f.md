

```cpp
using value_type        = typename iterator_traits<Iterator>::value_type;
using difference_type   = typename iterator_traits<Iterator>::difference_type;
using pointer           = typename iterator_traits<Iterator>::pointer;
using reference         = typename iterator_traits<Iterator>::reference;

constexpr reverse_iterator();
constexpr explicit reverse_iterator(Iterator x);
template <class U> constexpr reverse_iterator(const reverse_iterator<U>& u);
template <class U> constexpr reverse_iterator& operator=(const reverse_iterator<U>& u);

constexpr Iterator base() const;                          // explicit
constexpr reference operator*() const;
constexpr pointer operator->() const;

constexpr reverse_iterator& operator++();
constexpr reverse_iterator operator++(int);
constexpr reverse_iterator& operator--();
constexpr reverse_iterator operator--(int);

constexpr reverse_iterator operator+(difference_type n) const;
constexpr reverse_iterator& operator+=(difference_type n);
constexpr reverse_iterator operator-(difference_type n) const;
constexpr reverse_iterator& operator-=(difference_type n);
constexpr unspecified operator[](difference_type n) const;

protected:
Iterator current;
};

template <class Iterator1, class Iterator2>
constexpr bool operator==(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator!=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator<(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator>(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator<=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator>=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr auto operator-(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y) -> decltype(y.base() - x.base());
template <class Iterator>
constexpr reverse_iterator<Iterator> operator+(
    typename reverse_iterator<Iterator>::difference_type n,
    const reverse_iterator<Iterator>& x);
template <class Iterator>
constexpr reverse_iterator<Iterator> make_reverse_iterator(Iterator i);
}
```

### 27.5.1.2 反向迭代器要求 [reverse.iter.requirements]

- 1 模板参数 Iterator 应满足双向迭代器 (27.2.6) 的所有要求。

- 2 此外，如果引用了成员 operator+ (27.5.1.3.8)、operator- (27.5.1.3.10)、operator+= (27.5.1.3.11)、operator-= (27.5.1.3.12)，或非成员运算符 operator+ (27.5.1.3.14)、operator- (27.5.1.3.16)、operator== (27.5.1.3.18)、operator!= (27.5.1.3.17)、operator- (27.5.1.3.19) 或 operator+ (27.5.1.3.20)，且该引用方式需要实例化 (17.7.1)，则 Iterator 还应满足随机访问迭代器 (27.2.7) 的要求。

### 27.5.1.3 反向迭代器操作 [reverse.iter.ops]

### 27.5.1.3.1 反向迭代器构造函数 [reverse.iter.cons]

```
constexpr reverse_iterator();
```

- 1 效果：对 current 进行值初始化。若且仅当类型 Iterator 的值初始化迭代器上定义了相应操作，则对所得迭代器应用的迭代器操作才具有定义的行为。

```
constexpr explicit reverse_iterator(Iterator x);
```

- 2 效果：用 x 初始化 current。

```
template <class U> constexpr reverse_iterator(const reverse_iterator<U>& u);
```

- 3 效果：用 u.current 初始化 current。

### 27.5.1.3.2 reverse_iterator::operator= [reverse.iter.op=]

```
template <class U>
constexpr reverse_iterator&
operator=(const reverse_iterator<U>& u);
```

- 1 效果：将 u.base() 赋值给 current。

- 2 返回：*this。

### 27.5.1.3.3 转换 [reverse.iter.conv]

```
constexpr Iterator base() const; // explicit
```

- 1 返回：current。

### 27.5.1.3.4 operator* [reverse.iter.op.star]

```
constexpr reference operator*() const;
```

- 1 效果：仿如执行：Iterator tmp = current; return *--tmp；

### 27.5.1.3.5 operator->

```
constexpr pointer operator->() const;
```

- 1 返回：addressof(operator*())。

### 27.5.1.3.6 operator++

```
constexpr reverse_iterator& operator++();
```

- 1 效果：仿如执行：--current；

- 2 返回：*this。

```
constexpr reverse_iterator operator++(int);
```

- 3 效果：仿如执行：
  reverse_iterator tmp = *this;
  --current;
  return tmp；

### 27.5.1.3.7 operator--

```
constexpr reverse_iterator& operator--();
```

- 1 效果：仿如执行 ++current。

- 2 返回：*this。

```
constexpr reverse_iterator operator--(int);
```

- 3 效果：仿如执行：
  reverse_iterator tmp = *this;
  ++current;
  return tmp；

### 27.5.1.3.8 operator+

```
constexpr reverse_iterator operator+(difference_type n) const;
```

- 1 返回：reverse_iterator(current-n)。

### 27.5.1.3.9 operator+=

```
constexpr reverse_iterator& operator+=(difference_type n);
```

- 1 效果：仿如执行：current -= n；

- 2 返回：*this。

### 27.5.1.3.10 operator-

```
constexpr reverse_iterator operator-(difference_type n) const;
```

- 1 返回：reverse_iterator(current+n)。

### 27.5.1.3.11 operator-=

```
constexpr reverse_iterator& operator-=(difference_type n);
```

- 1 效果：仿如执行：current += n；

- 2 返回：*this。

### 27.5.1.3.12 operator[] [reverse.iter.opindex]

```
constexpr unspecified operator[](difference_type n) const;
```

- 1 返回：current[-n-1]。

### 27.5.1.3.13 operator== [reverse.iter.op==]

```
template <class Iterator1, class Iterator2>
constexpr bool operator==(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current == y.current。

### 27.5.1.3.14 operator< [reverse.iter.op<]

```
template <class Iterator1, class Iterator2>
constexpr bool operator<(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current > y.current。

### 27.5.1.3.15 operator!= [reverse.iter.op!=]

```
template <class Iterator1, class Iterator2>
constexpr bool operator!=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current != y.current。

### 27.5.1.3.16 operator> [reverse.iter.op>]

```
template <class Iterator1, class Iterator2>
constexpr bool operator>(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current < y.current。

### 27.5.1.3.17 operator>= [reverse.iter.op>=]

```
template <class Iterator1, class Iterator2>
constexpr bool operator>=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current <= y.current。

### 27.5.1.3.18 operator<= [reverse.iter.op<=]

```
template <class Iterator1, class Iterator2>
constexpr bool operator<=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current >= y.current。

### 27.5.1.3.19 operator-

```
template <class Iterator1, class Iterator2>
constexpr auto operator-(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y) -> decltype(y.base() - x.base());
```

- 1 返回：y.current - x.current。

### 27.5.1.3.20 operator+

```
template <class Iterator>
constexpr reverse_iterator<Iterator> operator+(
typename reverse_iterator<Iterator>::difference_type n,
const reverse_iterator<Iterator>& x);
```

- 1 返回：reverse_iterator<Iterator>(x.current - n)。

### 27.5.1.3.21 非成员函数 make_reverse_iterator()

```
template <class Iterator>
constexpr reverse_iterator<Iterator> make_reverse_iterator(Iterator i);
```

- 1 返回：reverse_iterator<Iterator>(i)。

### 27.5.2 插入迭代器

- 1 为了以与向数组写入相同的方式处理插入，库中提供了一种特殊的迭代器适配器，称为插入迭代器。使用常规迭代器类时，
  while (first != last) result++ = *first++;

  会将范围 [first, last) 复制到从 result 开始的范围中。当 result 为插入迭代器时，相同的代码会将相应元素插入容器。这种机制使库中的所有复制算法都能以插入模式而非常规覆盖模式工作。

- 2 插入迭代器由一个容器以及（如果插入位置既不在容器开头也不在结尾）指向插入位置的迭代器构造。插入迭代器满足输出迭代器的要求。operator* 返回插入迭代器本身。赋值运算符 operator=(const T& x) 在插入迭代器上定义，以允许向其中写入，它会在插入迭代器所指位置之前插入 x。换句话说，插入迭代器就像一个指向容器中插入位置的光标。back_insert_iterator 在容器末尾插入元素，front_insert_iterator 在容器开头插入元素，insert_iterator 在容器中迭代器所指位置插入元素。back_inserter、front_inserter 和 inserter 是三个用于从容器创建插入迭代器的函数。

### 27.5.2.1 类模板 back_insert_iterator

```
namespace std {
template <class Container>
class back_insert_iterator {
protected:
Container* container;
public:
using iterator_category = output_iterator_tag;
using value_type = void;
using difference_type = void;
using pointer = void;
using reference = void;
};
```

