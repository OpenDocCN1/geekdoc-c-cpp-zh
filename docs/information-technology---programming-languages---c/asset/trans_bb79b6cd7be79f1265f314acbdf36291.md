

```
size_type size() const noexcept;
size_type max_size() const noexcept;
```

```
// modifiers:
template <class... Args> iterator emplace(Args&&... args);
template <class... Args> iterator emplace_hint(const_iterator position, Args&&... args);
iterator insert(const value_type& x);
template <class P> iterator insert(P&& x);
iterator insert(const_iterator position, const value_type& x);
template <class P> iterator insert(const_iterator position, P&& x);
template <class InputIterator>
void insert(InputIterator first, InputIterator last);
void insert(initializer_list<value_type>);
```

```
iterator erase(const_iterator position);
size_type erase(const key_type& x);
iterator erase(const_iterator first, const_iterator last);
void swap(multimap<Key, T, Compare, Allocator>&);
void clear() noexcept;
```

```
// observers:
key_compare key_comp() const;
value_compare value_comp() const;
```

```
// map operations:
iterator find(const key_type& x);
const_iterator find(const key_type& x) const;
size_type count(const key_type& x) const;
size_type count(const key_type& x) const;
iterator lower_bound(const key_type& x);
const_iterator lower_bound(const key_type& x) const;
iterator upper_bound(const key_type& x);
const_iterator upper_bound(const key_type& x) const;
```

```
pair<iterator, iterator>
equal_range(const key_type& x);
pair<const_iterator, const_iterator>
equal_range(const key_type& x) const;
```

```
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
bool operator>=(const multimap<Key, T, Compare, Allocator>& x,
       const multimap<Key, T, Compare, Allocator>& y);
```

## § 23.4.5.1

```
template <class Key, class T, class Compare, class Allocator>
bool operator==(const multimap<Key, T, Compare, Allocator>& x,
const multimap<Key, T, Compare, Allocator>& y);

// specialized algorithms:
template <class Key, class T, class Compare, class Allocator>
void swap(multimap<Key, T, Compare, Allocator>& x,
multimap<Key, T, Compare, Allocator>& y);
}
```

## 23.4.5.2 multimap 构造函数

```
explicit multimap(const Compare& comp = Compare(),
const Allocator& = Allocator());
```

- 1 效果：使用指定的比较对象和分配器构造一个空 multimap。
- 2 复杂度：常数。

```
template <class InputIterator>
multimap(InputIterator first, InputIterator last,
const Compare& comp = Compare(),
const Allocator& = Allocator());
```

- 3 要求：如果迭代器的解引用运算符返回左值或 const 右值 pair<key_type, mapped_type>，则 key_type 和 mapped_type 均应为 CopyConstructible。
- 4 效果：使用指定的比较对象和分配器构造一个空 multimap，并插入范围 [first, last) 中的元素。
- 5 复杂度：如果范围 [first, last) 已使用 comp 排序，则为 N 的线性复杂度，否则为 N log N，其中 N 为 last - first。

## 23.4.5.3 multimap 修改器

```
template <class P> pair<iterator, bool> insert(P&& x);
template <class P> iterator insert(const_iterator position, P&& x);
```

- 1 要求：P 应可转换为 value_type。
如果 P 被实例化为引用类型，则从参数 x 拷贝。否则，x 被视为右值，在转换为 value_type 并插入到映射中。具体来说，在这种情况下，除非从 P 的转换特别要求（例如，如果 P 是 tuple<const key_type, mapped_type>，则 key_type 必须是 CopyConstructible），否则不要求 key_type 或 mapped_type 是 CopyConstructible。如果解引用的 InputIterator 需要非 const 右值 pair<key_type, mapped_type>，则接受 InputIterator 参数的签名不要求 key_type 或 mapped_type 是 CopyConstructible。否则，key_type 和 mapped_type 均要求是 CopyConstructible。

## 23.4.5.4 multimap 操作

```
iterator find(const key_type& x);
const_iterator find(const key_type& x) const;
```

```
iterator lower_bound(const key_type& x);
const_iterator lower_bound(const key_type& x) const;
```

## § 23.4.5.4

```
pair<iterator, iterator>
equal_range(const key_type& x);
pair<const_iterator, const_iterator>
equal_range(const key_type& x) const;
```

1 find、lower_bound、upper_bound 和 equal_range 成员函数各有两个版本，一个 const 版本和一个非 const 版本。在每种情况下，两个版本的行为相同，只是 const 版本返回 const_iterator，而非 const 版本返回 iterator（23.2.4）。

## 23.4.5.5 multimap 专用算法 [multimap.special]

```
template <class Key, class T, class Compare, class Allocator>
void swap(multimap<Key, T, Compare, Allocator>& x,
           multimap<Key, T, Compare, Allocator>& y);
```

- 1 效果：x.swap(y);

## 23.4.6 类模板 set [set]

### 23.4.6.1 类模板 set 概述 [set.overview]

1 set 是一种关联容器，支持唯一键（每个键值最多包含一个），并提供对键本身的快速检索。set 类支持双向迭代器。

2 set 满足容器、可逆容器（23.2）、关联容器（23.2.4）和分配器感知容器（表 99）的所有要求。set 还为唯一键提供了（23.2.4）中描述的大多数操作。这意味着 set 支持（23.2.4）中的 a_uniq 操作，但不支持 a_eq 操作。对于 set<Key>，key_type 和 value_type 均为 Key。此处仅对未在上述表格之一中描述的 set 操作以及具有额外语义信息的操作提供说明。

```
namespace std {
template <class Key, class Compare = less<Key>,
           class Allocator = allocator<Key> >
class set {
public:
  // types:
  typedef Key key_type;
  typedef Key value_type;
  typedef Compare key_compare;
  typedef Compare value_compare;
  typedef Allocator allocator_type;
  typedef value_type& reference;
  typedef const value_type& const_reference;
  typedef implementation-defined iterator; // See 23.2
  typedef implementation-defined const_iterator; // See 23.2
  typedef implementation-defined size_type; // See 23.2
  typedef implementation-defined difference_type; // See 23.2
  typedef typename allocator_traits<Allocator>::pointer pointer;
  typedef typename allocator_traits<Allocator>::const_pointer const_pointer;
  typedef std::reverse_iterator<iterator> reverse_iterator;
  typedef std::reverse_iterator<const_iterator> const_reverse_iterator;
};
```

### § 23.4.6.1

```
// 23.4.6.2, construct/copy/destroy:
explicit set(const Compare& comp = Compare(),
             const Allocator& = Allocator());
template <class InputIterator>
  set(InputIterator first, InputIterator last,
      const Compare& comp = Compare(), const Allocator& = Allocator());
set(const set<Key,Compare,Allocator>& x);
set(set<Key,Compare,Allocator>&& x);
set(const set&, const Allocator&);
set(set&&, const Allocator&);
set(initializer_list<value_type>,
    const Compare& = Compare(),
    const Allocator& = Allocator());
set& operator= (const set&);
set& operator= (set&&)
  noexcept(allocator_traits<Allocator>::is_always_equal::value &&
           is_nothrow_move_assignable<Allocator>::value);
set& operator=(initializer_list<value_type>);
allocator_type get_allocator() const noexcept;
```

```
// iterators:
iterator       begin() noexcept;
const_iterator begin() const noexcept;
iterator       end() noexcept;
const_iterator end() const noexcept;

reverse_iterator       rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
reverse_iterator       rend() noexcept;
const_reverse_iterator rend() const noexcept;

const_iterator       cbegin() const noexcept;
const_iterator       cend() const noexcept;
const_reverse_iterator crbegin() const noexcept;
const_reverse_iterator crend() const noexcept;
```

```
// capacity:
bool       empty() const noexcept;
size_type  size() const noexcept;
size_type  max_size() const noexcept;
```

```
// modifiers:
template <class... Args> pair<iterator, bool> emplace(Args&&... args);
template <class... Args> iterator emplace_hint(const_iterator position, Args&&... args);
pair<iterator,bool> insert(const value_type& x);
pair<iterator,bool> insert(value_type&& x);
iterator insert(const_iterator position, const value_type& x);
iterator insert(const_iterator position, value_type&& x);
template <class InputIterator>
  void insert(InputIterator first, InputIterator last);
void insert(initializer_list<value_type>);
```

## § 23.4.6.1

