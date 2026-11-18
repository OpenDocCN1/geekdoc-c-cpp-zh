
```
unordered_multimap(InputIterator f, InputIterator l, size_type n, const allocator_type& a)
: unordered_multimap(f, l, n, hasher(), key_equal(), a) { }
template <class InputIterator>
unordered_multimap(InputIterator f, InputIterator l, size_type n, const hasher& hf,
                   const key_equal& eql = key_equal(), const allocator_type& a = allocator_type())
: unordered_multimap(f, l, n, hf, key_equal(), a) { }
unordered_multimap(initializer_list<value_type> il, size_type n, const allocator_type& a)
: unordered_multimap(il, n, hasher(), key_equal(), a) { }
unordered_multimap(initializer_list<value_type> il, size_type n, const hasher& hf,
                   const key_equal& eql = key_equal(), const allocator_type& a = allocator_type())
: unordered_multimap(il, n, hf, key_equal(), a) { }
~unordered_multimap();
unordered_multimap& operator=(const unordered_multimap&);
unordered_multimap& operator=(unordered_multimap&&)
noexcept(allocator_traits<allocator_type>::is_always_equal::value &&
         is_nothrow_move_assignable<hasher>&&
         is_nothrow_move_assignable<key_equal>&&
         is_nothrow_move_assignable<allocator_type>&&
         is_nothrow_move_assignable<value_type>&&);
allocator_type get_allocator() const noexcept;

// iterators:
iterator begin() noexcept;
const_iterator begin() const noexcept;
iterator end() noexcept;
const_iterator end() const noexcept;
const_iterator cbegin() const noexcept;
const_iterator cend() const noexcept;

// capacity:
bool empty() const noexcept;
size_type size() const noexcept;
size_type max_size() const noexcept;

// 26.5.5.3 modifiers
template <class... Args> iterator emplace(Args&&... args);
template <class... Args> iterator emplace_hint(const_iterator position, Args&&... args);
iterator insert(const value_type& obj);
iterator insert(value_type&& obj);
template <class P2> iterator insert(P2&& obj);
iterator insert(const_iterator hint, const value_type& obj);
iterator insert(const_iterator hint, value_type&& obj);
template <class P2> iterator insert(const_iterator hint, P2&& obj);
template <class InputIterator> void insert(InputIterator first, InputIterator last);
void insert(initializer_list<value_type>);

node_type extract(const_iterator position);
node_type extract(const key_type& x);
iterator insert(node_type&& nh);
iterator insert(const_iterator hint, node_type&& nh);

iterator erase(iterator position);
iterator erase(const_iterator position);
size_type erase(const key_type k);
iterator erase(const_iterator first, const_iterator last);
void swap(unordered_multimap&) noexcept(allocator_traits<allocator_type>::is_always_equal::value &&
         is_nothrow_swappable_v<Hash>&&
         is_nothrow_swappable_v<Pred>);
void clear() noexcept;

template<class H2, class P2>
  void merge(unordered_multimap<Key, T, H2, P2, Allocator>& source);
template<class H2, class P2>
  void merge(unordered_multimap<Key, T, H2, P2, Allocator>&& source);
template<class H2, class P2>
  void merge(unordered_map<Key, T, H2, P2, Allocator>& source);
template<class H2, class P2>
  void merge(unordered_map<Key, T, H2, P2, Allocator>&& source);

// observers:
hasher hash_function() const;
key_equal key_eq() const;

// map operations:
iterator find(const key_type& k);
const_iterator find(const key_type& k) const;
size_type count(const key_type& k) const;
pair<iterator, iterator> equal_range(const key_type& k);
pair<const_iterator, const_iterator> equal_range(const key_type& k) const;

// bucket interface:
size_type bucket_count() const noexcept;
size_type max_bucket_count() const noexcept;
size_type bucket_size(size_type n) const;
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

template<class InputIterator,
         class Hash = hash<iterator_key_t<InputIterator>>,
         class Pred = equal_to<iterator_key_t<InputIterator>>,
         class Allocator = allocator<iterator_key_t<InputIterator>>>
unordered_multimap(InputIterator, InputIterator, Allocator = Allocator())
  -> unordered_multimap<iterator_key_t<InputIterator>, iterator_value_t<InputIterator>,
                        Hash, Pred,
                        Allocator>;
template<class Key, class T, class Hash = hash<Key>,
         class Pred = equal_to<Key>, class Allocator = allocator<pair<const Key, T>>>
unordered_multimap(initializer_list<pair<const Key, T>>,
                   typename see below::size_type = see below,
                   Hash = Hash(), Pred = Pred(), Allocator = Allocator())
  -> unordered_multimap<Key, T, Hash, Pred, Allocator>;
template<class InputIterator, class Allocator>
unordered_multimap(InputIterator, InputIterator, typename see below::size_type, Allocator)
  -> unordered_multimap<iterator_key_t<InputIterator>, iterator_value_t<InputIterator>,
                   hash<iterator_key_t<InputIterator>>,
                   equal_to<iterator_key_t<InputIterator>>, Allocator>;
template<class InputIterator, class Allocator>
unordered_multimap(InputIterator, InputIterator, Allocator)
  -> unordered_multimap<iterator_key_t<InputIterator>, iterator_value_t<InputIterator>,
                   hash<iterator_key_t<InputIterator>>,
                   equal_to<iterator_key_t<InputIterator>>, Allocator>;
template<class InputIterator, class Hash, class Allocator>
unordered_multimap(InputIterator, InputIterator, typename see below::size_type, Hash,
                   Allocator)
  -> unordered_multimap<iterator_key_t<InputIterator>, iterator_value_t<InputIterator>, Hash,
                   equal_to<iterator_key_t<InputIterator>>, Allocator>;
template<class Key, class T, typename Allocator>
unordered_multimap(initializer_list<pair<const Key, T>>, typename see below::size_type,
                   Allocator)
  -> unordered_multimap<Key, T, hash<Key>, equal_to<Key>, Allocator>;
template<class Key, class T, typename Allocator>
unordered_multimap(initializer_list<pair<const Key, T>>, Allocator)
  -> unordered_multimap<Key, T, hash<Key>, equal_to<Key>, Allocator>;
template<class Key, class T, class Hash, class Allocator>
unordered_multimap(initializer_list<pair<const Key, T>>, typename see below::size_type,
                   Hash, Allocator)
  -> unordered_multimap<Key, T, Hash, equal_to<Key>, Allocator>;
template <class Key, class T, class Hash, class Pred, class Alloc>
bool operator==(const unordered_multimap<Key, T, Hash, Pred, Alloc>& a,
                const unordered_multimap<Key, T, Hash, Pred, Alloc>& b);
template <class Key, class T, class Hash, class Pred, class Alloc>
bool operator!=(const unordered_multimap<Key, T, Hash, Pred, Alloc>& a,
                const unordered_multimap<Key, T, Hash, Pred, Alloc>& b);
// 26.5.5.4: swap
template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_multimap<Key, T, Hash, Pred, Alloc>& x,
          unordered_multimap<Key, T, Hash, Pred, Alloc>& y)
  noexcept(noexcept(x.swap(y)));
}

- 4 在 unordered_multimap 推导指南中，size_type 参数类型指的是由推导指南推导出的类型的 size_type 成员类型。

## 26.5.5.2 unordered_multimap 构造函数

```
unordered_multimap() : unordered_multimap(size_type(see below)) {}
explicit unordered_multimap(size_type n,
                           const hasher& hf = hasher(),
                           const key_equal& eql = key_equal(),
                           const allocator_type& a = allocator_type());
```

- 1 效果：使用指定的哈希函数、键相等谓词和分配器构造一个空的 unordered_multimap，并至少使用 n 个桶。对于默认构造函数，桶的数量由实现定义。max_load_factor() 返回 1.0。

- 2 复杂度：常数。

```
template <class InputIterator>
unordered_multimap(InputIterator f, InputIterator l,
                   size_type n = see below,
                   const hasher& hf = hasher(),
                   const key_equal& eql = key_equal(),
                   const allocator_type& a = allocator_type());
unordered_multimap(initializer_list<value_type> il,
                   size_type n = see below,
                   const hasher& hf = hasher(),
                   const key_equal& eql = key_equal(),
                   const allocator_type& a = allocator_type());
```

- 3 效果：使用指定的哈希函数、键相等谓词和分配器构造一个空的 unordered_multimap，并至少使用 n 个桶。如果未提供 n，则桶的数量由实现定义。然后对第一种形式插入范围 [f, l) 中的元素，或对第二种形式插入范围 [il.begin(), il.end()) 中的元素。max_load_factor() 返回 1.0。

- 4 复杂度：平均情况为线性，最坏情况为平方。

## 26.5.5.3 unordered_multimap 修改器

```
template <class P> iterator insert(P&& obj);
```

- 1 效果：等效于：return emplace(std::forward<P>(obj));

- 2 备注：除非 is_constructible_v<value_type, P&&> 为 true，否则此签名不参与重载决议。

```
template <class P> iterator insert(const_iterator hint, P&& obj);
```

- 3 效果：等效于：return emplace_hint(hint, std::forward<P>(obj));

- 4 备注：除非 is_constructible_v<value_type, P&&> 为 true，否则此签名不参与重载决议。

## 26.5.5.4 unordered_multimap 交换

```
template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_multimap<Key, T, Hash, Pred, Alloc>& x,
          unordered_multimap<Key, T, Hash, Pred, Alloc>& y)
    noexcept(see below);
```

- 1 效果：仿佛通过 x.swap(y)。

