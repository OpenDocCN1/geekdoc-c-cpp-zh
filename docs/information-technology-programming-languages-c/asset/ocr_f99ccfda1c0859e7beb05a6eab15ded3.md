```
template <class InputIterator>
multiset(InputIterator first, InputIterator last,
 const Compare& comp = Compare(), const Allocator& = Allocator());
```

Effects: Constructs an empty multiset using the specified comparison object and allocator, and inserts elements from the range [first, last).

Complexity: Linear in N if the range [first, last) is already sorted using comp and otherwise N log N, where N is last - first.

# 26.4.7.3 multiset specialized algorithms

```
template <class Key, class Compare, class Allocator>
void swap(multiset<Key, Compare, Allocator>& x,
 multiset<Key, Compare, Allocator>& y)
noexcept(noexcept(x.swap(y)));
```

Effects: As if by x.swap(y).

# 26.5 Unordered associative containers

# 26.5.1 In general

The header <unordered_map> defines the class templates unordered_multimap; the header <unordered_set> defines the class templates unordered_set and unordered_multiset.

The exposition-only alias templates iter_key_t, iter_val_t, and iter_to_alloc_t defined in 26.4.1 may appear in deduction guides for unordered containers.

# 26.5.2 Header <unordered_map> synopsis

```
#include <initializer_list>
// 26.5.4, class template unordered_map
template <class Key,
 class T,
 class Hash = hash<Key>,
 class Pred = equal_to<Key>,
 class Alloc = allocator<pair<const Key, T>>>
class unordered_map;

// 26.5.5, class template unordered_multimap
template <class T,
 class Key,
 class Hash = hash<Key>,
 class Pred = equal_to<Key>,
 class Alloc = allocator<pair<const Key, T>>>
class unordered_multimap;

template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_map<Key, T, Hash, Pred, Alloc>& x,
 unordered_map<Key, T, Hash, Pred, Alloc>& y)
noexcept(noexcept(x.swap(y)));

template <class Key, class T, class Hash, class Pred, class Alloc>
void swap(unordered_multimap<Key, T, Hash, Pred, Alloc>& x,
 unordered_multimap<Key, T, Hash, Pred, Alloc>& y)
noexcept(noexcept(x.swap(y)));
```