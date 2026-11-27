```
```cpp
template <class... Args>
  iterator try_emplace(const_iterator hint, const key_type& k, Args&&... args);
  template <class... Args>
  iterator try_emplace(const_iterator hint, key_type&& k, Args&&... args);
  template <class M>
  pair<iterator, bool> insert_or_assign(const key_type& k, M&& obj);
  template <class M>
  pair<iterator, bool> insert_or_assign(key_type&& k, M&& obj);
  template <class M>
  iterator insert_or_assign(const_iterator hint, const key_type& k, M&& obj);
  template <class M>
  iterator insert_or_assign(const_iterator hint, key_type&& k, M&& obj);

  iterator erase(iterator position);
  iterator erase(const_iterator position);
  size_type erase(const key_type& k);
  iterator erase(const_iterator first, const_iterator last);
  void swap(unordered_map&)
    noexcept(allocator_traits<Allocator>::is_always_equal::value &&
             is_nothrow_swappable_v<Hash>&&
             is_nothrow_swappable_v<Pred>);
  void clear() noexcept;

  template<class H2, class P2>
  void merge(unordered_map<Key, T, H2, P2, Allocator>& source);
  template<class H2, class P2>
  void merge(unordered_map<Key, T, H2, P2, Allocator>&& source);
  template<class H2, class P2>
  void merge(unordered_multimap<Key, T, H2, P2, Allocator>& source);
  template<class H2, class P2>
  void merge(unordered_multimap<Key, T, H2, P2, Allocator>&& source);

// observers:
  hasher hash_function() const;
  key_equal key_eq() const;

// map operations:
  iterator find(const key_type& k);
  const_iterator find(const key_type& k) const;
  size_type count(const key_type& k) const;
  pair<iterator, iterator>             equal_range(const key_type& k);
  pair<const_iterator, const_iterator> equal_range(const key_type& k) const;

// 23.5.4.3, element access
  mapped_type& operator[](const key_type& k);
  mapped_type& operator[](key_type&& k);
  mapped_type& at(const key_type& k);
  const mapped_type& at(const key_type& k) const;

// bucket interface:
  size_type bucket_count() const noexcept;
  size_type max_bucket_count() const noexcept;
  size_type bucket_size(size_type n) const;
  size_type bucket(const key_type& k) const;
  local_iterator begin(size_type n);
```
```