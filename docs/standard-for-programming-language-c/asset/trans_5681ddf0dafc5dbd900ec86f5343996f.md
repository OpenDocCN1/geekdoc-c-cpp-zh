

```cpp
const reverse_iterator<Iterator2>& y) -> decltype(y.base() - x.base());
template <class Iterator>
constexpr reverse_iterator<Iterator> operator+(
    typename reverse_iterator<Iterator>::difference_type n,
    const reverse_iterator<Iterator>& x);

template <class Iterator>
constexpr reverse_iterator<Iterator> make_reverse_iterator(Iterator i);
}
```

## 24.5.1.2 reverse_iterator 要求 [reverse.iter.requirements]

- 1 模板参数 Iterator 应满足双向迭代器（24.2.6）的所有要求。

- 2 此外，如果以下任意成员 operator+ (24.5.1.3.8)、operator- (24.5.1.3.10)、operator+= (24.5.1.3.9)、operator-= (24.5.1.3.11)、operator[] (24.5.1.3.12)，或非成员运算符 operator+ (24.5.1.3.14)、operator- (24.5.1.3.16)、operator< (24.5.1.3.18)、operator> (24.5.1.3.17)、operator-= (24.5.1.3.19) 或 operator+ (24.5.1.3.20) 以需要实例化（14.7.1）的方式被引用，则 Iterator 还应满足随机访问迭代器（24.2.7）的要求。

## 24.5.1.3 reverse_iterator 操作 [reverse.iter.ops]

### 24.5.1.3.1 reverse_iterator 构造函数 [reverse.iter.cons]

```cpp
constexpr reverse_iterator();
```

- 1 效果：对 current 进行值初始化。如果且仅当类型 Iterator 的值初始化迭代器上定义了相应操作时，对所得迭代器应用的迭代器操作才具有定义的行为。

```cpp
constexpr explicit reverse_iterator(Iterator x);
```

- 2 效果：用 x 初始化 current。

```cpp
template <class U> constexpr reverse_iterator(const reverse_iterator<U>& u);
```

- 3 效果：用 u.current 初始化 current。

### 24.5.1.3.2 reverse_iterator::operator= [reverse.iter.op=]

```cpp
template <class U>
constexpr reverse_iterator& operator=(const reverse_iterator<U>& u);
```

- 1 效果：将 u.base() 赋值给 current。

- 2 返回：*this。

### 24.5.1.3.3 转换 [reverse.iter.conv]

```cpp
constexpr Iterator base() const; // explicit
```

- 1 返回：current。

### 24.5.1.3.4 operator* [reverse.iter.op.star]

```cpp
constexpr reference operator*() const;
```

- 1 效果：仿如：Iterator tmp = current; return *--tmp;

### 24.5.1.3.5 operator-> [reverse.iter.opref]

```cpp
constexpr pointer operator->() const;
```

- 返回：addressof(operator*())。

### 24.5.1.3.6 operator++ [reverse.iter.op++]

```cpp
constexpr reverse_iterator& operator++();
```

- 1 效果：仿如：--current;
- 2 返回：*this。

```cpp
constexpr reverse_iterator operator++(int);
```

- 3 效果：仿如：
   reverse_iterator tmp = *this;
   --current;
   return tmp;

### 24.5.1.3.7 operator-- [reverse.iter.op--]

```cpp
constexpr reverse_iterator& operator--();
```

- 1 效果：仿如 ++current。
- 2 返回：*this。

```cpp
constexpr reverse_iterator operator--(int);
```

- 3 效果：仿如：
   reverse_iterator tmp = *this;
   ++current;
   return tmp;

### 24.5.1.3.8 operator+ [reverse.iter.op+]

```cpp
constexpr reverse_iterator operator+(difference_type n) const;
```

- 1 返回：reverse_iterator(current-n)。

### 24.5.1.3.9 operator+= [reverse.iter.op+=]

```cpp
constexpr reverse_iterator& operator+=(difference_type n);
```

- 1 效果：仿如：current -= n;
- 2 返回：*this。

### 24.5.1.3.10 operator- [reverse.iter.op-]

```cpp
constexpr reverse_iterator operator-(difference_type n) const;
```

- 1 返回：reverse_iterator(current+n)。

### 24.5.1.3.11 operator-= [reverse.iter.op-=]

```cpp
constexpr reverse_iterator& operator-=(difference_type n);
```

- 1 效果：仿如：current += n;
- 2 返回：*this。

### 24.5.1.3.12 operator[] [reverse.iter.opindex]

```cpp
constexpr unspecified operator[](difference_type n) const;
```

- 1 返回：current[-n]。

### 24.5.1.3.13 operator== [reverse.iter.op==]

```cpp
template <class Iterator1, class Iterator2>
constexpr bool operator==(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current == y.current。

### 24.5.1.3.14 operator< [reverse.iter.op<]

```cpp
template <class Iterator1, class Iterator2>
constexpr bool operator<(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current > y.current。

### 24.5.1.3.15 operator!= [reverse.iter.op!=]

```cpp
template <class Iterator1, class Iterator2>
constexpr bool operator!=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current != y.current。

### 24.5.1.3.16 operator> [reverse.iter.op>]

```cpp
template <class Iterator1, class Iterator2>
constexpr bool operator>(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current < y.current。

### 24.5.1.3.17 operator>= [reverse.iter.op>=]

```cpp
template <class Iterator1, class Iterator2>
constexpr bool operator>=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current <= y.current。

### 24.5.1.3.18 operator<= [reverse.iter.op<=]

```cpp
template <class Iterator1, class Iterator2>
constexpr bool operator<=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current >= y.current。

### 24.5.1.3.19 operator-

```cpp
template <class Iterator1, class Iterator2>
constexpr auto operator-(
const reverse_iterator<Iterator1>& x,
const reverse_iterator<Iterator2>& y) -> decltype(y.base() - x.base());
```

- 返回：y.current - x.current。

### 24.5.1.3.20 operator+

```cpp
template <class Iterator>
constexpr reverse_iterator<Iterator> operator+(
typename reverse_iterator<Iterator>::difference_type n,
const reverse_iterator<Iterator>& x);
```

- 返回：reverse_iterator<Iterator> (x.current - n)。

### 24.5.1.3.21 非成员函数 make_reverse_iterator()

```cpp
template <class Iterator>
constexpr reverse_iterator<Iterator> make_reverse_iterator(Iterator i);
```

- 返回：reverse_iterator<Iterator>(i)。

## 24.5.2 插入迭代器

- 为了以与写入数组相同的方式处理插入，库中提供了一种特殊的迭代器适配器，称为插入迭代器。使用常规迭代器类，
  while (first != last) result++ = *first++;
  会将范围 [first, last) 复制到从 result 开始的范围中。当 result
  是插入迭代器时，相同的代码会将相应元素插入到容器中。这种机制允许库中的所有复制算法以插入模式而不是常规覆盖模式工作。

- 插入迭代器是从容器及其可能指向插入位置的迭代器构造的（如果该位置既不在容器开头也不在结尾）。插入迭代器
  满足输出迭代器的要求。operator* 返回插入迭代器本身。赋值运算符 operator=(const T& x) 在插入迭代器上定义，以允许向其中写入，它在插入迭代器
  指向的位置右前方插入 x。换句话说，插入迭代器就像一个指向容器中插入位置的光标。back_insert_iterator 在容器末尾插入元素，
  front_insert_iterator 在容器开头插入元素，insert_iterator 在容器中迭代器指向的位置插入元素。back_inserter、front_inserter 和 inserter 是
  三个从容器创建插入迭代器的函数。

### 24.5.2.1 类模板 back_insert_iterator

```cpp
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

using container_type = Container;

explicit back_insert_iterator(Container& x);
back_insert_iterator& operator=(const typename Container::value_type& value);
back_insert_iterator& operator=(typename Container::value_type&& value);

back_insert_iterator& operator*();
back_insert_iterator& operator++();
back_insert_iterator operator++(int);
back_insert_iterator operator++(int);
};

template <class Container>
back_insert_iterator<Container> back_inserter(Container& x);
}
```

### 24.5.2.2 back_insert_iterator 操作 [back.insert.iter.ops]

### 24.5.2.2.1 back_insert_iterator 构造函数 [back.insert.iter.cons]

```cpp
explicit back_insert_iterator(Container& x);
```

- 1 效果：用 addressof(x) 初始化 container。

### 24.5.2.2.2 back_insert_iterator::operator= [back.insert.iter.op=]

```cpp
back_insert_iterator& operator=(const typename Container::value_type& value);
```

- 1 效果：仿如：container->push_back(value);
- 2 返回：*this。

```cpp
back_insert_iterator& operator=(typename Container::value_type&& value);
```

- 3 效果：仿如：container->push_back(std::move(value));
- 4 返回：*this。

### 24.5.2.2.3 back_insert_iterator::operator* [back.insert.iter.op*]

```cpp
back_insert_iterator& operator*();
```

- 1 返回：*this。

### 24.5.2.2.4 back_insert_iterator::operator++ [back.insert.iter.op++]

```cpp
back_insert_iterator& operator++();
```

```cpp
back_insert_iterator operator++(int);
```

- 1 返回：*this。

### 24.5.2.2.5 back_inserter [back.inserter]

```cpp
template <class Container>
back_insert_iterator<Container> back_inserter(Container& x);
```

- 1 返回：back_insert_iterator<Container>(x)。

### 24.5.2.3 类模板 front_insert_iterator [front.insert.iterator]

```cpp
namespace std {

template <class Container>

class front_insert_iterator {

protected:

Container* container;
```

