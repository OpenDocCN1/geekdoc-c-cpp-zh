

```cpp
mapped_type& at(const key_type& k);
const mapped_type& at(const key_type& k) const;
```

3 返回：对 x.second 的引用，其中 x 是键与 k 等价的（唯一）元素。

4 抛出：如果不存在这样的元素，则抛出类型为 out_of_range 的异常。

### 26.5.4.4 unordered_map 修改器 [unord.map.modifiers]

```cpp
template <class P>
pair<iterator, bool> insert(P&& obj);
```

1 效果：等效于 return emplace(std::forward<P>(obj))；

2 备注：除非 is_constructible<value_type, P&&> 为 true，否则此签名不参与重载决议。

```cpp
template <class P>
iterator insert(const_iterator hint, P&& obj);
```

3 效果：等效于 return emplace_hint(hint, std::forward<P>(obj))；

4 备注：除非 is_constructible<value_type, P&&> 为 true，否则此签名不参与重载决议。

```cpp
template <class... Args>
pair<iterator, bool> try_emplace(const key_type& k, Args&&... args);
template <class... Args>
iterator try_emplace(const_iterator hint, const key_type& k, Args&&... args);
```

5 要求：value_type 必须能够从 piecewise_construct, forward_as_tuple(k), forward_as_tuple(std::forward<Args>(args)...) 就地构造到 unordered_map 中。

6 效果：如果映射中已包含键与 k 等价的元素，则无效果。否则插入一个使用 piecewise_construct, forward_as_tuple(k), forward_as_tuple(std::forward<Args>(args)...) 构造的 value_type 类型对象。

7 返回：在第一个重载中，返回的 pair 的 bool 分量当且仅当插入发生时为 true。返回的迭代器指向键与 k 等价的映射元素。

8 复杂度：分别与 emplace 和 emplace_hint 相同。

```cpp
template <class... Args>
pair<iterator, bool> try_emplace(key_type&& k, Args&&... args);
template <class... Args>
iterator try_emplace(const_iterator hint, key_type&& k, Args&&... args);
```

9 要求：value_type 必须能够从 piecewise_construct, forward_as_tuple(std::move(k)), forward_as_tuple(std::forward<Args>(args)...) 就地构造到 unordered_map 中。

10 效果：如果映射中已包含键与 k 等价的元素，则无效果。否则插入一个使用 piecewise_construct, forward_as_tuple(std::move(k)), forward_as_tuple(std::forward<Args>(args)...) 构造的 value_type 类型对象。

11 返回：在第一个重载中，返回的 pair 的 bool 分量当且仅当插入发生时为 true。返回的迭代器指向键与 k 等价的映射元素。

12 复杂度：分别与 emplace 和 emplace_hint 相同。

```cpp
template <class M>
pair<iterator, bool> insert_or_assign(const key_type& k, M&& obj);
template <class M>
iterator insert_or_assign(const_iterator hint, const key_type& k, M&& obj);
```

要求：is_assignable<mapped_type&, M&&> 必须为 true。value_type 必须能够从 k, std::forward<M>(obj) 就地构造到 unordered_map 中。

效果：如果映射中已包含键与 k 等价的元素 e，则将 std::forward<M>(obj) 赋值给 e.second。否则插入一个使用 k, std::forward<M>(obj) 构造的 value_type 类型对象。

返回：在第一个重载中，返回的 pair 的 bool 分量当且仅当插入发生时为 true。返回的迭代器指向键与 k 等价的映射元素。

复杂度：分别与 emplace 和 emplace_hint 相同。

```cpp
template <class M>
pair<iterator, bool> insert_or_assign(key_type&& k, M&& obj);
template <class M>
iterator insert_or_assign(const_iterator hint, key_type&& k, M&& obj);
```

要求：is_assignable<mapped_type&, M&&> 必须为 true。value_type 必须能够从 k, std::move(k), std::forward<M>(obj) 就地构造到 unordered_map 中。

效果：如果映射中已包含键与 k 等价的元素 e，则将 std::forward<M>(obj) 赋值给 e.second。否则插入一个使用 std::move(k), std::forward<M>(obj) 构造的 value_type 类型对象。

返回：在第一个重载中，返回的 pair 的 bool 分量当且仅当插入发生时为 true。返回的迭代器指向键与 k 等价的映射元素。

复杂度：分别与 emplace 和 emplace_hint 相同。

### 26.5.4.5 unordered_map 交换 [unord.map.swap]

```cpp
template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_map<Key, T, Hash, Pred, Alloc>& x,
          unordered_map<Key, T, Hash, Pred, Alloc>& y)
    noexcept(noexcept(x.swap(y)));
```

效果：仿佛通过 x.swap(y) 调用。

## 26.5.5 类模板 unordered_multimap [unord.multimap]

### 26.5.5.1 类模板 unordered_multimap 概述 [unord.multimap.overview]

unordered_multimap 是一种无序关联容器，支持等价键（unordered_multimap 的实例可能包含每个键值的多个副本），并将另一种类型 mapped_type 的值与键关联。unordered_multimap 类支持前向迭代器。

unordered_multimap 满足容器、无序关联容器和分配器感知容器（表 86）的所有要求。它为等价键提供前面要求表中描述的操作；也就是说，unordered_multimap 支持该表中的 a_eq 操作，而不支持 a_uniq 操作。对于 unordered_multimap<Key, T>，键类型是 Key，映射类型是 T，值类型是 pair<const Key, T>。

本节仅描述未在要求表之一中描述的 unordered_multimap 操作，或具有额外语义信息的操作。

```cpp
namespace std {
template <class Key,
         class T,
         class Hash = hash<Key>,
         class Pred = equal_to<Key>,
         class Allocator = allocator<pair<const Key, T>>>
class unordered_multimap
{
public:
// types:
using key_type        = Key;
using mapped_type     = T;
using value_type      = pair<const Key, T>;
using hasher          = Hash;
using key_equal       = Pred;
using allocator_type  = Allocator;
using pointer         = typename allocator_traits<Allocator>::pointer;
using const_pointer   = typename allocator_traits<Allocator>::const_pointer;
using reference       = value_type&;
using const_reference = const value_type&;
using size_type       = implementation-defined; // see 26.2
using difference_type = implementation-defined; // see 26.2

using iterator        = implementation-defined; // see 26.2
using const_iterator  = implementation-defined; // see 26.2
using local_iterator  = implementation-defined; // see 26.2
using const_local_iterator = implementation-defined; // see 26.2
using node_type       = unspecified;

// 26.5.5.2, construct/copy/destroy
unordered_multimap();
explicit unordered_multimap(size_type n,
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
unordered_multimap(initializer_list<value_type> il,
                   size_type n = see below,
                   const hasher& hf = hasher(),
                   const key_equal& eql = key_equal(),
                   const allocator_type& a = allocator_type());
unordered_multimap(size_type n, const allocator_type& a)
  : unordered_multimap(n, hasher(), key_equal(), a) { }
unordered_multimap(size_type n, const hasher& hf, const allocator_type& a)
  : unordered_multimap(n, hf, key_equal(), a) { }
template <class InputIterator>
```

