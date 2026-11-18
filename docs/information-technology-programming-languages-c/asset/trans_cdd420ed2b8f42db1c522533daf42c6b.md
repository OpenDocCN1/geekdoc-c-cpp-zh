
iterator erase(const_iterator position);
iterator erase(const_iterator first, const_iterator last);
void pop_back();
```

- 3 效果：使 erase 位置或之后的迭代器和引用失效。

- 4 复杂度：T 的析构函数被调用的次数等于被擦除的元素个数，但 T 的赋值运算符被调用的次数等于被擦除元素之后 vector 中的元素个数。

- 5 抛出：除非 T 的赋值运算符或移动赋值运算符抛出异常，否则不抛出任何异常。

## 26.3.11.6 vector 专用算法

```
template <class T, class Allocator>
void swap(vector<T, Allocator>& x, vector<T, Allocator>& y)
    noexcept(see below);
```

- 1 效果：仿佛调用了 x.swap(y)。

## 26.3.12 类 vector<bool>

1 为优化空间分配，提供了针对 bool 元素的 vector 特化版本：

```cpp
namespace std {
template <class Allocator>
class vector<bool, Allocator> {
public:
    // types:
    using value_type = bool;
    using allocator_type = Allocator;
    using pointer = implementation-defined;
    using const_pointer = implementation-defined;
    using const_reference = bool;
    using size_type = implementation-defined; // see 26.2
    using difference_type = implementation-defined; // see 26.2
    using iterator = implementation-defined; // see 26.2
    using const_iterator = implementation-defined; // see 26.2
    using reverse_iterator = std::reverse_iterator<iterator>;
    using const_reverse_iterator = std::reverse_iterator<const_iterator>;
    // bit reference:
    class reference {
    friend class vector;
    reference() noexcept;
    public:
    reference();
    reference(bool) const noexcept;
    reference& operator=(const bool x) noexcept;
    reference& operator=(const reference& x) noexcept;
    void flip() noexcept; // flips the bit
    };
    // construct/copy/destroy:
    vector() : vector(Allocator()) { }
    explicit vector(const Allocator&);
    explicit vector(size_type n, const Allocator& = Allocator());
    vector(size_type n, const bool value,
        const Allocator& = Allocator());
    template <class InputIterator>
    vector(InputIterator first, InputIterator last,
        const Allocator& = Allocator());
    vector(const vector<bool, Allocator>& x);
    vector(vector<bool, Allocator>&& x);
    vector(const vector&, const Allocator&);
    vector(vector&&, const Allocator&);
    vector(initializer_list<bool>, const Allocator& = Allocator());
    ~vector();
    vector<bool, Allocator>& operator=(const vector<bool, Allocator>& x);
    vector<bool, Allocator>& operator=(vector<bool, Allocator>&& x);
    vector& operator=(initializer_list<bool>);
    template <class InputIterator>
        void assign(InputIterator first, InputIterator last);
    void assign(size_type n, const bool& t);
    void assign(initializer_list<bool>);
    allocator_type get_allocator() const noexcept;

    // iterators:
    iterator begin() noexcept;
    const_iterator begin() const noexcept;
    iterator end() noexcept;
    const_iterator end() const noexcept;
    reverse_iterator rbegin() noexcept;
    const_reverse_iterator rbegin() const noexcept;
    reverse_iterator rend() noexcept;
    const_reverse_iterator rend() const noexcept;

    const_iterator cbegin() const noexcept;
    const_iterator cend() const noexcept;
    const_reverse_iterator crbegin() const noexcept;
    const_reverse_iterator crend() const noexcept;

    // capacity:
    bool empty() const noexcept;
    size_type size() const noexcept;
    size_type max_size() const noexcept;
    size_type capacity() const noexcept;
    void resize(size_type sz, bool c = false);
    void reserve(size_type n);
    void shrink_to_fit();

    // element access:
    reference operator[](size_type n);
    const_reference operator[](size_type n) const;
    const_reference at(size_type n) const;
    reference at(size_type n);
    reference front();
    const_reference front() const;
    reference back();
    const_reference back() const;

    // modifiers:
    template <class... Args> reference emplace_back(Args&&... args);
    void push_back(const bool& x);
    void pop_back();
    template <class... Args> iterator emplace(const_iterator position, Args&&... args);
    iterator insert(const_iterator position, const bool& x);
    iterator insert(const_iterator position, size_type n, const bool& x);
    template <class InputIterator>
    iterator insert(const_iterator position,
        InputIterator first, InputIterator last);
    iterator insert(const_iterator position, initializer_list<bool> il);
    iterator erase(const_iterator position);
    iterator erase(const_iterator first, const_iterator last);
    void swap(vector<bool, Allocator>&);
    static void swap(reference x, reference y) noexcept;
    void flip() noexcept; // flips all bits
    void clear() noexcept;
};
```

除非下文另有说明，所有操作都与主 vector 模板具有相同的要求和语义，但处理 bool 值类型的操作将映射到容器存储中的位值，并且不使用 allocator_traits::construct (23.10.8.2) 来构造这些值。

没有要求数据作为连续的 bool 值分配存储。相反，推荐使用位的空间优化表示。

reference 是一个类，模拟 vector<bool> 中单个位的引用行为。当位被置位时，转换函数返回 true，否则返回 false。当参数为（可转换为）true 时，赋值运算符设置该位，否则清除该位。

```
void flip() noexcept;
```

效果：用容器中每个元素的补码替换该元素。

```
static void swap(reference x, reference y) noexcept;
```

效果：仿佛通过以下方式交换 x 和 y 的内容：

```
bool b = x;
x = y;
y = b;
```

```
template <class Allocator> struct hash<vector<bool, Allocator>>;
```

该特化版本已启用 (23.14.15)。

## 26.4 关联容器 [associative]

### 26.4.1 总则 [associative.general]

头文件 <map> 定义了类模板 map 和 multimap；头文件 <set> 定义了类模板 set 和 multiset。

以下仅用于说明的别名模板可能出现在关联容器的推导指南中：

```
template<class InputIterator>
using iter_key_t = remove_const_t<
    typename iterator_traits<InputIterator>::value_type::first_type>; // exposition only
template<class InputIterator>
using iter_val_t =
    typename iterator_traits<InputIterator>::value_type::second_type; // exposition only
template<class InputIterator>
using iter_to_alloc_t =
    pair<add_const_t<typename iterator_traits<InputIterator>::value_type::first_type>,
         typename iterator_traits<InputIterator>::value_type::second_type>; // exposition only
```

### 26.4.2 头文件 <map> 概要

```
#include <initializer_list>
namespace std {
 // 26.4.4, class template map
 template <class Key, class T, class Compare = less<Key>,
            class Allocator = allocator<pair<const Key, T>>> class map;
 template <class Key, class T, class Compare, class Allocator>
 bool operator==(const map<Key, T, Compare, Allocator>& x,
                 const map<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator!=(const map<Key, T, Compare, Allocator>& x,
                 const map<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator<(const map<Key, T, Compare, Allocator>& x,
                const map<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator>(const map<Key, T, Compare, Allocator>& x,
                const map<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator<=(const map<Key, T, Compare, Allocator>& x,
                 const map<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator>=(const map<Key, T, Compare, Allocator>& x,
                 const map<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 void swap(map<Key, T, Compare, Allocator>& x,
           map<Key, T, Compare, Allocator>& y)
     noexcept(noexcept(x.swap(y)));
 // 26.4.5, class template multimap
 template <class Key, class T, class Compare = less<Key>,
           class Allocator = allocator<pair<const Key, T>>> class multimap;
 template <class Key, class T, class Compare, class Allocator>
 bool operator==(const multimap<Key, T, Compare, Allocator>& x,
                 const multimap<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator!=(const multimap<Key, T, Compare, Allocator>& x,
                 const multimap<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator<(const multimap<Key, T, Compare, Allocator>& x,
                const multimap<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator>(const multimap<Key, T, Compare, Allocator>& x,
                const multimap<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator<=(const multimap<Key, T, Compare, Allocator>& x,
                 const multimap<Key, T, Compare, Allocator>& y);
 template <class Key, class T, class Compare, class Allocator>
 bool operator>=(const multimap<Key, T, Compare, Allocator>& x,
                 const multimap<Key, T, Compare, Allocator>& y);
```
