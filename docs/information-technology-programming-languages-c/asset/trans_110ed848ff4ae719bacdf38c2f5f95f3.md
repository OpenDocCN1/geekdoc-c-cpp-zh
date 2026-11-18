

using container_type = Container;

explicit back_insert_iterator(Container& x);
back_insert_iterator& operator=(const typename Container::value_type& value);
back_insert_iterator& operator=(typename Container::value_type&& value);

back_insert_iterator& operator*();
back_insert_iterator& operator++();
back_insert_iterator operator++(int);
};

## 27.5.2.2 back_insert_iterator 操作

### 27.5.2.2.1 back_insert_iterator 构造函数

```
explicit back_insert_iterator(Container& x);
```

- 1. 作用：用 addressof(x) 的地址初始化容器。

### 27.5.2.2.2 back_insert_iterator::operator=

```
back_insert_iterator& operator=(const typename Container::value_type& value);
```

- 1. 作用：等效于：container->push_back(value)；
- 2. 返回：*this。

```
back_insert_iterator& operator=(typename Container::value_type&& value);
```

- 3. 作用：等效于：container->push_back(std::move(value))；
- 4. 返回：*this。

### 27.5.2.2.3 back_insert_iterator::operator*

```
back_insert_iterator& operator*();
```

- 1. 返回：*this。

### 27.5.2.2.4 back_insert_iterator::operator++

```
back_insert_iterator& operator++();
back_insert_iterator operator++(int);
```

- 1. 返回：*this。

### 27.5.2.2.5 back_inserter

```
template <class Container>
back_insert_iterator<Container> back_inserter(Container& x);
```

- 1. 返回：back_insert_iterator<Container>(x)。

## 27.5.2.3 类模板 front_insert_iterator

```
namespace std {
template <class Container>
class front_insert_iterator {
protected:
Container* container;
public:
    using iterator_category = output_iterator_tag;
    using value_type        = void;
    using difference_type   = void;
    using pointer           = void;
    using reference         = void;
    using container_type    = Container;

    explicit front_insert_iterator(Container& x);
    front_insert_iterator& operator=(const typename Container::value_type& value);
    front_insert_iterator& operator=(typename Container::value_type&& value);

    front_insert_iterator& operator*();
    front_insert_iterator& operator++();
    front_insert_iterator  operator++(int);
};
template <class Container>
front_insert_iterator<Container> front_inserter(Container& x);
}
```

## 27.5.2.4 front_insert_iterator 操作 [front.insert.iter.ops]

### 27.5.2.4.1 front_insert_iterator 构造函数 [front.insert.iter.cons]

```
explicit front_insert_iterator(Container& x);
```

- 1. 作用：用 addressof(x) 的地址初始化容器。

### 27.5.2.4.2 front_insert_iterator::operator= [front.insert.iter.op=]

```
front_insert_iterator& operator=(const typename Container::value_type& value);
```

- 1. 作用：等效于：container->push_front(value)；
- 2. 返回：*this。

```
front_insert_iterator& operator=(typename Container::value_type&& value);
```

- 3. 作用：等效于：container->push_front(std::move(value))；
- 4. 返回：*this。

### 27.5.2.4.3 front_insert_iterator::operator* [front.insert.iter.op*]

```
front_insert_iterator& operator*();
```

- 1. 返回：*this。

### 27.5.2.4.4 front_insert_iterator::operator++ [front.insert.iter.op++]

```
front_insert_iterator& operator++();
front_insert_iterator  operator++(int);
```

- 1. 返回：*this。

### 27.5.2.4.5 front_inserter [front.inserter]

```
template <class Container>
front_insert_iterator<Container> front_inserter(Container& x);
```

- 1. 返回：front_insert_iterator<Container>(x)。

## 27.5.2.5 类模板 insert_iterator

```
namespace std {
template <class Container>
class insert_iterator {
protected:
    Container* container;
    typename Container::iterator iter;
public:
    using iterator_category = output_iterator_tag;
    using value_type = void;
    using difference_type = void;
    using pointer = void;
    using reference = void;
    using container_type = Container;

    insert_iterator(Container& x, typename Container::iterator i);
    insert_iterator& operator=(const typename Container::value_type& value);
    insert_iterator& operator=(typename Container::value_type&& value);

    insert_iterator& operator*();
    insert_iterator& operator++();
    insert_iterator& operator++(int);
};
template <class Container>
insert_iterator<Container> inserter(Container& x, typename Container::iterator i);
}
```

## 27.5.2.6 insert_iterator 操作

### 27.5.2.6.1 insert_iterator 构造函数

insert_iterator(Container& x, typename Container::iterator i);
- 1. 作用：用 addressof(x) 的地址初始化容器，并用 i 初始化 iter。

### 27.5.2.6.2 insert_iterator::operator=

insert_iterator& operator=(const typename Container::value_type& value);
- 1. 作用：等效于：
   iter = container->insert(iter, value);
   ++iter;
- 2. 返回：*this。

insert_iterator& operator=(typename Container::value_type&& value);
- 3. 作用：等效于：
   iter = container->insert(iter, std::move(value));
   ++iter;
- 4. 返回：*this。

### 27.5.2.6.3 insert_iterator::operator*

insert_iterator& operator*();
- 1. 返回：*this。

### 27.5.2.6.4 insert_iterator::operator++

```
insert_iterator& operator++();
insert_iterator operator++(int);
```

返回：*this。

### 27.5.2.6.5 inserter

```
template <class Container>
insert_iterator<Container> inserter(Container& x, typename Container::iterator i);
```

返回：insert_iterator<Container>(x, i)。

## 27.5.3 移动迭代器

类模板 move_iterator 是一个迭代器适配器，其行为与底层迭代器相同，只是其间接运算符会将底层迭代器的间接运算符返回的值隐式转换为右值。某些泛型算法可以使用移动迭代器调用，以用移动替代拷贝。

```
list<string> s;
// populate the list s
vector<string> v1(s.begin(), s.end()); // copies strings into v1
vector<string> v2(make_move_iterator(s.begin()),
make_move_iterator(s.end())); // moves strings into v2
```

### 27.5.3.1 类模板 move_iterator

```
namespace std {
template <class Iterator>
class move_iterator {
public:
using iterator_type = Iterator;
using iterator_category = typename iterator_traits<Iterator>::iterator_category;
using value_type = typename iterator_traits<Iterator>::value_type;
using difference_type = typename iterator_traits<Iterator>::difference_type;
using pointer = Iterator;
using reference = see below;

constexpr move_iterator();
constexpr explicit move_iterator(Iterator i);
template <class U> constexpr move_iterator(const move_iterator<U>& u);
template <class U> constexpr move_iterator& operator=(const move_iterator<U>& u);

constexpr iterator_type base() const;
constexpr reference operator*() const;
constexpr pointer operator->() const;

constexpr move_iterator& operator++();
constexpr move_iterator operator++(int);
constexpr move_iterator& operator--();
constexpr move_iterator operator--(int);

constexpr move_iterator operator+(difference_type n) const;
constexpr move_iterator& operator+=(difference_type n);
constexpr move_iterator operator-(difference_type n) const;
constexpr move_iterator& operator-=(difference_type n);
constexpr unspecified operator[](difference_type n) const;

private:
    Iterator current; // exposition only
};
```

```
template <class Iterator1, class Iterator2>
constexpr bool operator==(
    const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator!=(
    const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator<(
    const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator<=(
    const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator>(
    const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator>=(
    const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);

template <class Iterator1, class Iterator2>
constexpr auto operator-(
    const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y)
    -> decltype(x.base() - y.base());
template <class Iterator>
constexpr move_iterator<Iterator> operator+(
    typename move_iterator<Iterator>::difference_type n, const move_iterator<Iterator>& x);

template <class Iterator>
constexpr move_iterator<Iterator> make_move_iterator(Iterator i);
}
```

1 令 R 表示 iterator_traits<Iterator>::reference。如果 is_reference_v<R> 为 true，则模板特化 move_iterator<Iterator> 应定义名为 reference 的嵌套类型，作为 remove_reference_t<R>&& 的同义词，否则作为 R 的同义词。

### 27.5.3.2 move_iterator 要求 [move.iter.requirements]

1 模板参数 Iterator 应满足输入迭代器（27.2.3）的要求。此外，如果实例化了双向或随机访问遍历函数中的任何一个，则模板参数应分别满足双向迭代器（27.2.6）或随机访问迭代器（27.2.7）的要求。

### 27.5.3.3 move_iterator 操作 [move.iter.ops]

### 27.5.3.3.1 move_iterator 构造函数 [move.iter.op.const]

```
constexpr move_iterator();
```

1 作用：构造一个 move_iterator，对 current 进行值初始化。对所得迭代器应用的迭代器操作，当且仅当对类型 Iterator 的值初始化迭代器定义了相应操作时，其行为才有定义。

