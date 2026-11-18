
```cpp
pair<iterator, bool> insert_or_assign(key_type&& k, M&& obj);
template <class M>
iterator insert_or_assign(const_iterator hint, const key_type& k, M&& obj);
template <class M>
iterator insert_or_assign(const_iterator hint, key_type&& k, M&& obj);

iterator erase(iterator position);
iterator erase(const_iterator position);
size_type erase(const key_type& x);
iterator erase(const_iterator first, const_iterator last);
void swap(map&) noexcept(allocator_traits<Allocator>::is_always_equal::value &&
                         is_nothrow_swappable_v<Compare>);
void clear() noexcept;

template<class C2>
void merge(map<Key, T, C2, Allocator>& source);
template<class C2>
void merge(map<Key, T, C2, Allocator>&& source);
template<class C2>
void merge(multimap<Key, T, C2, Allocator>& source);
template<class C2>
void merge(multimap<Key, T, C2, Allocator>&& source);

// observers:
key_compare key_comp() const;
value_compare value_comp() const;

// map operations:
iterator
find(const key_type& x);
const_iterator find(const key_type& x) const;
template <class K> iterator
find(const K& x);
template <class K> const_iterator find(const K& x) const;

size_type
count(const key_type& x) const;
template <class K> size_type count(const K& x) const;

iterator
lower_bound(const key_type& x);
const_iterator lower_bound(const key_type& x) const;
template <class K> iterator
lower_bound(const K& x);
template <class K> const_iterator
lower_bound(const K& x) const;

iterator
upper_bound(const key_type& x);
const_iterator upper_bound(const key_type& x) const;
template <class K> iterator
upper_bound(const K& x);
template <class K> const_iterator
upper_bound(const K& x) const;

pair<iterator, iterator>
equal_range(const key_type& x);
pair<const_iterator, const_iterator>
equal_range(const key_type& x) const;
template <class K>
pair<iterator, iterator>
equal_range(const K& x);
template <class K>
pair<const_iterator, const_iterator>
equal_range(const K& x) const;
};
```

```cpp
template<class InputIterator, class Compare = less<iter_key_t<InputIterator>>,
 class Allocator = allocator<iter_to_alloc_t<InputIterator>>>
  map(InputIterator, InputIterator, Compare = Compare(), Allocator = Allocator())
    -> map<iter_key_t<InputIterator>, iter_val_t<InputIterator>, Compare, Allocator>;
```

```cpp
template<class Key, class T, class Compare = less<Key>,
 class Allocator = allocator<pair<const Key, T>>>
  map(initializer_list<pair<const Key, T>>, Compare = Compare(), Allocator = Allocator())
    -> map<Key, T, Compare, Allocator>;
```

```cpp
template <class InputIterator, class Allocator>
  map(InputIterator, InputIterator, Allocator) -> map<iter_key_t<InputIterator>,
   iter_val_t<InputIterator>, less<iter_key_t<InputIterator>>, Allocator>;
```

```cpp
template<class Key, class T, class Allocator>
  map(initializer_list<pair<const Key, T>>, Allocator) -> map<Key, T, less<Key>, Allocator>;
```

```cpp
template <class Key, class T, class Compare, class Allocator>
  bool operator==(const map<Key, T, Compare, Allocator>& x,
    const map<Key, T, Compare, Allocator>& y);
template <class Key, class T, class Compare, class Allocator>
  bool operator!=(const map<Key, T, Compare, Allocator>& x,
    const map<Key, T, Compare, Allocator>& y);
template <class Key, class T, class Compare, class Allocator>
  bool operator< (const map<Key, T, Compare, Allocator>& x,
    const map<Key, T, Compare, Allocator>& y);
template <class Key, class T, class Compare, class Allocator>
  bool operator> (const map<Key, T, Compare, Allocator>& x,
    const map<Key, T, Compare, Allocator>& y);
template <class Key, class T, class Compare, class Allocator>
  bool operator<=(const map<Key, T, Compare, Allocator>& x,
    const map<Key, T, Compare, Allocator>& y);
template <class Key, class T, class Compare, class Allocator>
  bool operator>=(const map<Key, T, Compare, Allocator>& x,
    const map<Key, T, Compare, Allocator>& y);
```

```cpp
// 26.4.4.5, specialized algorithms

template <class Key, class T, class Compare, class Allocator>
  void swap(map<Key, T, Compare, Allocator>& x,
    map<Key, T, Compare, Allocator>& y)
    noexcept(noexcept(x.swap(y)));
}
```

## 26.4.4.2 map constructors, copy, and assignment

```cpp
explicit map(const Compare& comp, const Allocator& = Allocator());
```

- 1 Effects: Constructs an empty map using the specified comparison object and allocator.
- 2 Complexity: Constant.

```cpp
template <class InputIterator>
  map(InputIterator first, InputIterator last,
    const Compare& comp = Compare(), const Allocator& = Allocator());
```

- 3 Effects: Constructs an empty map using the specified comparison object and allocator, and inserts elements from the range [first, last).
- 4 Complexity: Linear in N if the range [first, last) is already sorted using comp and otherwise N log N, where N is last – first.

## 26.4.4.3 map element access

```cpp
T& operator[](const key_type& x);
```

- 1 Effects: Equivalent to: return try_emplace(x).first->second;

```cpp
T& operator[](key_type&& x);
```

- 2 Effects: Equivalent to: return try_emplace(std::move(x)).first->second;

```cpp
T& at(const key_type& x);
const T& at(const key_type& x) const;
```

- 3 Returns: A reference to the mapped_type corresponding to x in *this.
- 4 Throws: An exception object of type out_of_range if no such element is present.
- 5 Complexity: Logarithmic.

## 26.4.4.4 map modifiers

```cpp
template<class P>
pair<iterator, bool> insert(P&& x);
template<class P>
iterator insert(const_iterator position, P&& x);
```

- 1 Effects: The first form is equivalent to return emplace(std::forward<P>(x)). The second form is equivalent to return emplace_hint(position, std::forward<P>(x)).
- 2 Remarks: These signatures shall not participate in overload resolution unless is_constructible<value_type, P&&> is true.

```cpp
template<class... Args>
pair<iterator, bool> try_emplace(const key_type& k, Args&&... args);
template<class... Args>
iterator try_emplace(const_iterator hint, const key_type& k, Args&&... args);
```

- 3 Requires: value_type shall be EmplaceConstructible into map from piecewise_construct, forward_as_tuple(k), forward_as_tuple(std::forward<Args>(args)...).
- 4 Effects: If the map already contains an element whose key is equivalent to k, there is no effect. Otherwise inserts an object of type value_type constructed with piecewise_construct, forward_as_tuple(k), forward_as_tuple(std::forward<Args>(args)...).
- 5 Returns: In the first overload, the bool component of the returned pair is true if and only if the insertion took place. The returned iterator points to the map element whose key is equivalent to k.
- 6 Complexity: The same as emplace and emplace_hint, respectively.

```cpp
template<class... Args>
pair<iterator, bool> try_emplace(key_type&& k, Args&&... args);
template<class... Args>
iterator try_emplace(const_iterator hint, key_type&& k, Args&&... args);
```

- 7 Requires: value_type shall be EmplaceConstructible into map from piecewise_construct, forward_as_tuple(std::move(k)), forward_as_tuple(std::forward<Args>(args)...).
- 8 Effects: If the map already contains an element whose key is equivalent to k, there is no effect. Otherwise inserts an object of type value_type constructed with piecewise_construct, forward_as_tuple(std::move(k)), forward_as_tuple(std::forward<Args>(args)...).
- 9 Returns: In the first overload, the bool component of the returned pair is true if and only if the insertion took place. The returned iterator points to the map element whose key is equivalent to k.
- 10 Complexity: The same as emplace and emplace_hint, respectively.

```cpp
template<class M>
  pair<iterator, bool> insert_or_assign(const key_type& k, M&& obj);
template<class M>
  iterator insert_or_assign(const_iterator hint, const key_type& k, M&& obj);
```

- 11 Requires: is_assignable_v<mapped_type&, M&&> shall be true. value_type shall be EmplaceConstructible into map from k, forward<M>(obj).
- 12 Effects: If the map already contains an element e whose key is equivalent to k, assigns std::forward<M>(obj) to e.second. Otherwise inserts an object of type value_type constructed with k, std::forward<M>(obj).
- 13 Returns: In the first overload, the bool component of the returned pair is true if and only if the insertion took place. The returned iterator points to the map element whose key is equivalent to k.
- 14 Complexity: The same as emplace and emplace_hint, respectively.

```cpp
template<class M>
  pair<iterator, bool> insert_or_assign(key_type&& k, M&& obj);
template<class M>
  iterator insert_or_assign(const_iterator hint, key_type&& k, M&& obj);
```

- 15 Requires: is_assignable_v<mapped_type&, M&&> shall be true. value_type shall be EmplaceConstructible into map from std::move(k), forward<M>(obj).
- 16 Effects: If the map already contains an element e whose key is equivalent to k, assigns std::forward<M>(obj) to e.second. Otherwise inserts an object of type value_type constructed with std::move(k), std::forward<M>(obj).
- 17 Returns: In the first overload, the bool component of the returned pair is true if and only if the insertion took place. The returned iterator points to the map element whose key is equivalent to k.
- 18 Complexity: The same as emplace and emplace_hint, respectively.

## 26.4.4.5 map specialized algorithms

```cpp
template<class Key, class T, class Compare, class Allocator>
  void swap(map<Key, T, Compare, Allocator>& x,
            map<Key, T, Compare, Allocator>& y)
    noexcept(see below);
```

- 1 Effects: As if by x.swap(y).

## 26.4.5 Class template multimap

## 26.4.5.1 Class template multimap overview

- 1 A multimap is an associative container that supports equivalent keys (possibly containing multiple copies of the same key value) and provides for fast retrieval of values of another type T based on the keys. The multimap class supports bidirectional iterators.
- 2 A multimap satisfies all of the requirements of a container and of a reversible container (26.2), of an associative container (26.2.6), and of an allocator-aware container (Table 86). A multimap also provides most operations described in 26.2.6 for equal keys. This means that a multimap supports the a_eq operations in 26.2.6 but
