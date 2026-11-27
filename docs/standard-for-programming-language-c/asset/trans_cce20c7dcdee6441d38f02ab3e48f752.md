

等价键的要求表；也就是说，unordered_multimap 支持该表中的 a_eq 操作，而不支持 a_uniq 操作。对于 unordered_multimap<Key, T>，键类型是 Key，映射类型是 T，值类型是 pair<const Key, T>。

3 本节仅描述未在要求表之一中说明的 unordered_multimap 操作，或具有额外语义信息的操作。

```cpp
namespace std {
template <class Key,
    class T,
    class Hash = hash<Key>,
    class Pred = equal_to<Key>,
    class Allocator = allocator<pair<const Key, T>>>
class unordered_multimap {
public:
    // types:
    using key_type      = Key;
    using mapped_type   = T;
    using value_type    = pair<const Key, T>;
    using hasher        = Hash;
    using key_equal     = Pred;
    using allocator_type = Allocator;
    using pointer       = typename allocator_traits<Allocator>::pointer;
    using const_pointer = typename allocator_traits<Allocator>::const_pointer;
    using reference     = value_type&;
    using const_reference = const value_type&;
    using size_type     = implementation-defined; // see 23.2
    using difference_type = implementation-defined; // see 23.2

    using iterator      = implementation-defined; // see 23.2
    using const_iterator = implementation-defined; // see 23.2
    using local_iterator = implementation-defined; // see 23.2
    using const_local_iterator = implementation-defined; // see 23.2
    using node_type     = unspecified;

    // 23.5.5.2, construct/copy/destroy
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
        : unordered_multimap(n, hasher(), key_equal(), a) {}
    unordered_multimap(size_type n, const hasher& hf, const allocator_type& a)
        : unordered_multimap(n, hf, key_equal(), a) {}
    template <class InputIterator>
        unordered_multimap(InputIterator f, InputIterator l, size_type n, const allocator_type& a)
            : unordered_multimap(f, l, n, hasher(), key_equal(), a) {}
    template <class InputIterator>
        unordered_multimap(InputIterator f, InputIterator l, size_type n, const hasher& hf,
            const key_equal& eql, const allocator_type& a)
            : unordered_multimap(f, l, n, hf, eql, a) {}
    unordered_multimap(initializer_list<value_type> il, size_type n, const allocator_type& a)
        : unordered_multimap(il, n, hasher(), key_equal(), a) {}
    unordered_multimap(initializer_list<value_type> il, size_type n, const hasher& hf,
        const key_equal& eql, const allocator_type& a)
        : unordered_multimap(il, n, hf, eql, a) {}
    ~unordered_multimap();
    unordered_multimap& operator=(const unordered_multimap&);
    unordered_multimap& operator=(unordered_multimap&&)
        noexcept(allocator_traits<Allocator>::is_always_equal::value &&
            is_nothrow_move_assignable_v<Hash>&&
            is_nothrow_move_assignable_v<Pred>);
    unordered_multimap& operator=(initializer_list<value_type>);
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

    // 23.5.5.3 modifiers:
    template <class... Args> iterator emplace(Args&&... args);
    template <class... Args> iterator emplace_hint(const_iterator position, Args&&... args);
    iterator insert(const value_type& obj);
    template <class P> iterator insert(P&& obj);
    iterator insert(const_iterator hint, const value_type& obj);
    template <class P> iterator insert(const_iterator hint, P&& obj);
    template <class InputIterator> void insert(InputIterator first, InputIterator last);
    void insert(initializer_list<value_type>);

    node_type extract(const_iterator position);
    node_type extract(const key_type& x);
    iterator insert(node_type&& nh);
    iterator insert(const_iterator hint, node_type&& nh);

    iterator erase(iterator position);
    iterator erase(const_iterator position);
    size_type erase(const key_type& k);
    iterator erase(const_iterator first, const_iterator last);
    void clear() noexcept;

    template<class H2, class P2>
    void merge(unordered_multimap<Key, T, H2, P2, Allocator>&& source);
    template<class H2, class P2>
    void merge(unordered_map<Key, T, H2, P2, Allocator>&& source);

    // observers:
    hasher hash_function() const;
    key_equal key_eq() const;

    // map operations:
    iterator find(const key_type& k);
    const_iterator find(const key_type& k) const;
    size_type count(const key_type& k) const;
    pair<iterator, iterator>
    equal_range(const key_type& k);
    pair<const_iterator, const_iterator>
    equal_range(const key_type& k) const;

    // bucket interface:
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

    // hash policy:
    float load_factor() const noexcept;
    float max_load_factor() const noexcept;
    void max_load_factor(float z);
    void rehash(size_type n);
    void reserve(size_type n);
};

template <class Key, class T, class Hash, class Pred, class Alloc>
bool operator==(const unordered_multimap<Key, T, Hash, Pred, Alloc>& a,
const unordered_multimap<Key, T, Hash, Pred, Alloc>& b);

template <class Key, class T, class Hash, class Pred, class Alloc>
bool operator!=(const unordered_multimap<Key, T, Hash, Pred, Alloc>& a,
const unordered_multimap<Key, T, Hash, Pred, Alloc>& b);

// 23.5.5.4, swap
template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_multimap<Key, T, Hash, Pred, Alloc>& x,
unordered_multimap<Key, T, Hash, Pred, Alloc>& y)
noexcept(noexcept(x.swap(y)));
}
```

## 23.5.5.2 unordered_multimap 构造函数

```
unordered_multimap() : unordered_multimap(size_type(see below)) { }
explicit unordered_multimap(size_type n,
const hasher& hf = hasher(),
const key_equal& eql = key_equal(),
const allocator_type& a = allocator_type());
```

- 效果：使用指定的哈希函数、键相等性谓词和分配器构造一个空的 unordered_multimap，并使用至少 n 个桶。对于默认构造函数，桶的数量是实现定义的。max_load_factor() 返回 1.0。
- 复杂度：常数时间。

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

- 效果：使用指定的哈希函数、键相等性谓词和分配器构造一个空的 unordered_multimap，并使用至少 n 个桶。如果未提供 n，则桶的数量是实现定义的。然后对于第一种形式插入范围 [f, l) 中的元素，或者对于第二种形式插入范围 [il.begin(), il.end()) 中的元素。max_load_factor() 返回 1.0。
- 复杂度：平均情况为线性，最坏情况为平方。

## 23.5.5.3 unordered_multimap 修改器

```
template <class P>
iterator insert(P&& obj);
```

- 效果：等效于 return emplace(std::forward<P>(obj))；
- 备注：除非 is_constructible_v<value_type, P&&> 为 true，否则此签名不参与重载决议。

```
template <class P>
iterator insert(const_iterator hint, P&& obj);
```

- 效果：等效于 return emplace_hint(hint, std::forward<P>(obj))；

