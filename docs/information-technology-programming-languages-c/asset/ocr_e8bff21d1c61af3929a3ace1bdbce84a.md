```
pair<iterator, bool> insert_or_assign(key_type&& k, M&& obj);
template <class M>
iterator insert_or_assign(const_iterator hint, const key_type& k, M&& obj);
template <class M>
iterator insert_or_assign(const_iterator hint, key_type&& k, M&& obj);

iterator erase(iterator position);
iterator erase(const_iterator position);
size_type erase(const key_type& x);
iterator erase(const_iterator first, const_iterator last);
void swap(map&
noexcept(Allocator_traits<Allocator>::is_always_equal::value &&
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