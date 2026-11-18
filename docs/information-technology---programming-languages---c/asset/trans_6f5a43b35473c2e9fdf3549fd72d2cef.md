

```cpp
void insert(initializer_list<value_type>);

iterator erase(const_iterator position);
size_type erase(const key_type& k);
iterator erase(const_iterator first, const_iterator last);
void clear() noexcept;

void swap(unordered_map&);

// observers
hasher hash_function() const;
key_equal key_eq() const;

// lookup
iterator find(const key_type& k);
const_iterator find(const key_type& k) const;
size_type count(const key_type& k) const;
std::pair<iterator, iterator> equal_range(const key_type& k);
std::pair<const_iterator, const_iterator> equal_range(const key_type& k) const;

mapped_type& operator[](const key_type& k);
mapped_type& operator[](key_type&& k);
mapped_type& at(const key_type& k);
const mapped_type& at(const key_type& k) const;

// bucket interface
size_type bucket_count() const noexcept;
size_type max_bucket_count() const noexcept;
size_type bucket(size_type n) const;
size_type bucket(const key_type& k) const;
local_iterator begin(size_type n);
const_local_iterator begin(size_type n) const;
local_iterator end(size_type n);
const_local_iterator end(size_type n) const;
const_local_iterator cbegin(size_type n) const;
const_local_iterator cend(size_type n) const;

// hash policy
float load_factor() const noexcept;
float max_load_factor() const noexcept;
void max_load_factor(float z);
void rehash(size_type n);
void reserve(size_type n);
};

template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_map<Key, T, Hash, Pred, Alloc>& x,
          unordered_map<Key, T, Hash, Pred, Alloc>& y);

template <class Key, class T, class Hash, class Pred, class Alloc>
bool operator==(const unordered_map<Key, T, Hash, Pred, Alloc>& a,
                const unordered_map<Key, T, Hash, Pred, Alloc>& b);

template <class Key, class T, class Hash, class Pred, class Alloc>
bool operator!=(const unordered_map<Key, T, Hash, Pred, Alloc>& a,
                const unordered_map<Key, T, Hash, Pred, Alloc>& b);
```

## 23.5.4.2 unordered_map 构造函数

```cpp
explicit unordered_map(size_type n = see below,
 const hasher& hf = hasher(),
 const key_equal& eql = key_equal(),
 const allocator_type& a = allocator_type());
```

- 效果：使用指定的哈希函数、键相等函数和分配器构造一个空的 unordered_map，并至少使用 n 个桶。如果未提供 n，桶的数量由实现定义。max_load_factor() 返回 1.0。
- 复杂度：常数时间。

```cpp
template <class InputIterator>
unordered_map(InputIterator f, InputIterator l,
 size_type n = see below,
 const hasher& hf = hasher(),
 const key_equal& eql = key_equal(),
 const allocator_type& a = allocator_type());
```

- 效果：使用指定的哈希函数、键相等函数和分配器构造一个空的 unordered_map，并至少使用 n 个桶。如果未提供 n，桶的数量由实现定义。然后插入范围 [f, l) 中的元素。max_load_factor() 返回 1.0。
- 复杂度：平均情况为线性时间，最坏情况为平方时间。

## 23.5.4.3 unordered_map 元素访问

```cpp
mapped_type& operator[](const key_type& k);
mapped_type& operator[](key_type&& k);
```

- 要求：mapped_type 必须是可默认构造的。对于第一个运算符，key_type 必须是可拷贝构造的。对于第二个运算符，key_type 必须是可移动构造的。
- 效果：如果 unordered_map 中不存在键等价于 k 的元素，则第一个运算符插入值 value_type(k, mapped_type())，第二个运算符插入值 value_type(std::move(k), mapped_type())。
- 返回：对 x.second 的引用，其中 x 是键等价于 k 的（唯一）元素。
- 复杂度：平均情况 O(1)，最坏情况 O(size())。

```cpp
mapped_type& at(const key_type& k);
const mapped_type& at(const key_type& k) const;
```

- 返回：对 x.second 的引用，其中 x 是键等价于 k 的（唯一）元素。
- 抛出：如果不存在这样的元素，则抛出类型为 out_of_range 的异常对象。

## 23.5.4.4 unordered_map 修改器

```cpp
template <class P>
pair<iterator, bool> insert(P&& obj);
```

- 要求：value_type 可从 std::forward<P>(obj) 构造。
- 效果：仅当容器中不存在键等价于 value_type(obj) 的键的元素时，才将 obj 转换为 value_type 并插入。
- 返回：返回的 pair 对象的 bool 分量指示插入是否发生，迭代器分量指向键等价于 value_type(obj) 的键的元素。
- 复杂度：平均情况 O(1)，最坏情况 O(size())。
- 备注：除非 P 可隐式转换为 value_type，否则此签名不参与重载决议。

```cpp
template <class P>
iterator insert(const_iterator hint, P&& obj);
```

- 要求：value_type 可从 std::forward<P>(obj) 构造。
- 效果：仅当容器中不存在键等价于 value_type(obj) 的键的元素时，才将 obj 转换为 value_type 并插入。迭代器 hint 是指示搜索应从何处开始的提示。
- 返回：指向键等价于 value_type(obj) 的键的元素的迭代器。
- 复杂度：平均情况 O(1)，最坏情况 O(size())。
- 备注：除非 P 可隐式转换为 value_type，否则此签名不参与重载决议。

## 23.5.4.5 unordered_map 交换

```cpp
template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_map<Key, T, Hash, Pred, Alloc>& x,
          unordered_map<Key, T, Hash, Pred, Alloc>& y);
```

- 效果：x.swap(y)。

## 23.5.5 类模板 unordered_multimap

## 23.5.5.1 类模板 unordered_multimap 概述

unordered_multimap 是一种无序关联容器，支持等价键（unordered_multimap 的实例可能包含每个键值的多个副本），并将另一种类型 mapped_type 的值与键关联。unordered_multimap 类支持前向迭代器。

unordered_multimap 满足容器、无序关联容器和分配器感知容器的所有要求（表 99）。它提供前面要求表中针对等价键描述的操作；也就是说，unordered_multimap 支持该表中的 a_eq 操作，而不支持 a_uniq 操作。对于 unordered_multimap<Key, T>，键类型是 Key，映射类型是 T，值类型是 std::pair<const Key, T>。

本节仅描述未在某个要求表中描述的 unordered_multimap 操作，或具有额外语义信息的操作。

```cpp
namespace std {
template <class Key,
          class T,
          class Hash = hash<Key>,
          class Pred = std::equal_to<Key>,
          class Allocator = std::allocator<std::pair<const Key, T> > >
class unordered_multimap
{
public:
    // typedefs
    typedef Key key_type;
    typedef std::pair<const Key, T> value_type;
    typedef T mapped_type;
    typedef Hash hasher;
    typedef Pred key_equal;
    typedef Allocator allocator_type;
    typedef typename allocator_type::pointer pointer;
    typedef typename allocator_type::const_pointer const_pointer;
    typedef typename allocator_type::reference reference;
    typedef typename allocator_type::const_reference const_reference;
    typedef implementation-defined size_type;
    typedef implementation-defined difference_type;
    typedef implementation-defined iterator;
    typedef implementation-defined const_iterator;
    typedef implementation-defined local_iterator;
    typedef implementation-defined const_local_iterator;
    // construct/destroy/copy
    explicit unordered_multimap(size_type n = see below,
        const hasher& hf = hasher(),
        const key_equal& eql = key_equal(),
        const allocator_type& a = allocator_type());
    template <class InputIterator>
    unordered_multimap(InputIterator f, InputIterator l,
        size_type n = see below,
        const hasher& hf = hasher(),
        const key_equal& eql = key_equal(),
        const allocator_type& a = allocator_type());
    unordered_multimap(const unordered_multimap&);
    unordered_multimap(unordered_multimap&&);
    explicit unordered_multimap(const Allocator&);
    unordered_multimap(const unordered_multimap&, const Allocator&);
    unordered_multimap(unordered_multimap&&, const Allocator&);
    unordered_multimap(initializer_list<value_type>,
        size_type = see below,
        const hasher& hf = hasher(),
        const key_equal& eql = key_equal(),
        const allocator_type& a = allocator_type());
    ~unordered_multimap();
    unordered_multimap& operator=(const unordered_multimap&);
    unordered_multimap& operator=(unordered_multimap&&);
    unordered_multimap& operator=(initializer_list<value_type>);
    allocator_type get_allocator() const noexcept;
    // size and capacity
    bool empty() const noexcept;
    size_type size() const noexcept;
    size_type max_size() const noexcept;
```
