

以需要实例化的方式引用 (14.7.1)。

## 24.5.1.3 reverse_iterator 操作 [reverse.iter.ops]

### 24.5.1.3.1 reverse_iterator 构造函数 [reverse.iter.cons]

```cpp
reverse_iterator();
```

- 1 效果：对 current 进行值初始化。对所得迭代器应用的迭代器操作当且仅当类型 Iterator 的值初始化迭代器上定义了相应操作时，才具有定义的行为。

```cpp
explicit reverse_iterator(Iterator x);
```

- 2 效果：用 x 初始化 current。

```cpp
template <class U> reverse_iterator(const reverse_iterator<U>& u);
```

- 3 效果：用 u.current 初始化 current。

### 24.5.1.3.2 reverse_iterator::operator= [reverse.iter.op=]

```cpp
template <class U>
reverse_iterator&
operator=(const reverse_iterator<U>& u);
```

- 1 效果：将 u.base() 赋值给 current。
- 2 返回：*this.

### 24.5.1.3.3 转换 [reverse.iter.conv]

```cpp
Iterator base() const; // explicit
```

- 1 返回：current.

### 24.5.1.3.4 operator* [reverse.iter.op.star]

```cpp
reference operator*() const;
```

- 1 效果：
  - deref_tmp = current;
  - --deref_tmp;
  - return *deref_tmp;

- 2 [注意：此操作必须使用辅助成员变量而非临时变量，以避免返回一个超出其关联迭代器生命周期的引用。（参见 21.2。）—end note]

### 24.5.1.3.5 operator-> [reverse.iter.opref]

```cpp
pointer operator->() const;
```

- 1 返回：k<operator*()>.

### 24.5.1.3.6 operator++ [reverse.iter.op++]

```cpp
reverse_iterator& operator++();
```

- 1. 效果：--current;
- 2. 返回：*this.

```cpp
reverse_iterator operator++(int);
```

- 3. 效果：reverse_iterator tmp = *this;
  --current;
  return tmp;

### 24.5.1.3.7 operator-- [reverse.iter.op--]

```cpp
reverse_iterator& operator--();
```

- 1. 效果：++current
- 2. 返回：*this.

```cpp
reverse_iterator operator--(int);
```

- 3. 效果：reverse_iterator tmp = *this;
  ++current;
  return tmp;

### 24.5.1.3.8 operator+ [reverse.iter.op+]

```cpp
reverse_iterator operator+(typename reverse_iterator<Iterator>::difference_type n) const;
```

- 1. 返回：reverse_iterator(current-n).

### 24.5.1.3.9 operator+= [reverse.iter.op+=]

```cpp
reverse_iterator& operator+=(typename reverse_iterator<Iterator>::difference_type n);
```

- 1. 效果：current -= n;
- 2. 返回：*this.

### 24.5.1.3.10 operator- [reverse.iter.op-]

```cpp
reverse_iterator operator-(typename reverse_iterator<Iterator>::difference_type n) const;
```

- 1. 返回：reverse_iterator(current+n).

### 24.5.1.3.11 operator-= [reverse.iter.op-=]

```cpp
reverse_iterator&
operator-=(typename reverse_iterator<Iterator>::difference_type n);
```

- 1. 效果：current += n;
- 2. 返回：*this.

### 24.5.1.3.12 operator[] [reverse.iter.opindex]

```cpp
unspecified operator[](
  typename reverse_iterator<Iterator>::difference_type n) const;
```

- 1. 返回：current [-n-1].

### 24.5.1.3.13 operator== [reverse.iter.op==]

```cpp
template <class Iterator1, class Iterator2>
bool operator==(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1. 返回：x.current == y.current.

### 24.5.1.3.14 operator< [reverse.iter.op<]

```cpp
template <class Iterator1, class Iterator2>
bool operator<(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1. 返回：x.current > y.current.

### 24.5.1.3.15 operator!= [reverse.iter.op!=]

```cpp
template <class Iterator1, class Iterator2>
bool operator!=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1. 返回：x.current != y.current.

### 24.5.1.3.16 operator> [reverse.iter.op>]

```cpp
template <class Iterator1, class Iterator2>
bool operator>(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1. 返回：x.current < y.current.

### 24.5.1.3.17 operator>=

```cpp
template <class Iterator1, class Iterator2>
bool operator>=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current <= y.current.

### 24.5.1.3.18 operator<=

```cpp
template <class Iterator1, class Iterator2>
bool operator<=(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

- 1 返回：x.current >= y.current.

### 24.5.1.3.19 operator-

```cpp
template <class Iterator1, class Iterator2>
auto operator-(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y) -> decltype(y.current - x.current);
```

- 1 返回：y.current - x.current.

### 24.5.1.3.20 operator+

```cpp
template <class Iterator>
reverse_iterator<Iterator> operator+(
  typename reverse_iterator<Iterator>::difference_type n,
  const reverse_iterator<Iterator>& x);
```

- 1 返回：reverse_iterator<Iterator> (x.current - n).

## 24.5.2 插入迭代器

- 1 为了以与写入数组相同的方式处理插入，库中提供了一种特殊的迭代器适配器，称为插入迭代器。使用常规迭代器类，
  while (first != last) *result++ = *first++;

会将范围 [first,last) 复制到从 result 开始的范围中。当 result 为插入迭代器时，相同的代码会将相应元素插入容器。此机制允许库中的所有复制算法以插入模式而而非常规覆盖模式工作。

- 2 插入迭代器是从容器及其可能指向插入位置的迭代器构造的（如果该位置既不在容器开头也不在结尾）。插入迭代器满足输出迭代器的要求。operator* 返回插入迭代器本身。赋值运算符 operator=(const T& x) 在插入迭代器上定义，以允许向其中写入，它会将 x 插入到插入迭代器当前指向位置的正前方。换句话说，插入迭代器就像一个指向容器中插入位置的光标。back_insert_iterator 在容器末尾插入元素，front_insert_iterator 在容器开头插入元素，insert_iterator 在迭代器指向的容器位置插入元素。back_inserter、front_inserter 和 inserter 是三个用于从容器创建插入迭代器的函数。

### 24.5.2.1 类模板 back_insert_iterator [back.insert.iterator]

```cpp
namespace std {
  template <class Container>
  class back_insert_iterator :
    public iterator<output_iterator_tag,void,void,void> {
  protected:
    Container* container;

  public:
    typedef Container container_type;
    explicit back_insert_iterator(Container& x);
    back_insert_iterator<Container>&
      operator=(const typename Container::value_type& value);
    back_insert_iterator<Container>&
      operator=(typename Container::value_type&& value);
    back_insert_iterator<Container>& operator*();
    back_insert_iterator<Container>& operator++();
    back_insert_iterator<Container> operator++(int);
  }

  template <class Container>
  back_insert_iterator<Container> back_inserter(Container& x);
}
```

### 24.5.2.2 back_insert_iterator 操作 [back.insert.iter.ops]

### 24.5.2.2.1 back_insert_iterator 构造函数 [back.insert.iter.cons]

```cpp
explicit back_insert_iterator(Container& x);
```

- 1 效果：用 x 初始化 container。

### 24.5.2.2.2 back_insert_iterator::operator= [back.insert.iter.op=]

```cpp
back_insert_iterator<Container>&
operator=(const typename Container::value_type& value);
```

- 1 效果：container->push_back(value);
- 2 返回：*this.

```cpp
back_insert_iterator<Container>&
operator=(typename Container::value_type&& value);
```

- 3 效果：container->push_back(std::move(value));
- 4 返回：*this.

### 24.5.2.2.3 back_insert_iterator::operator* [back.insert.iter.op*]

```cpp
back_insert_iterator<Container>& operator*();
```

