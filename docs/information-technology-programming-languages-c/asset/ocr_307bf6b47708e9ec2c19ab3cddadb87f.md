```
template <class K>
  pair<const_iterator, const_iterator> equal_range(const K& x) const;
};

template<class InputIterator,
  class Compare = less<typename iterator_traits<InputIterator>::value_type>,
  class Allocator = allocator<typename iterator_traits<InputIterator>::value_type>>
set(InputIterator, InputIterator, const Compare& = Compare(), Allocator = Allocator())
  -> set<typename iterator_traits<InputIterator>::value_type, Compare, Allocator>;

template<class Key, class Compare = less<Key>, class Allocator = allocator<Key>>
set(initializer_list<Key>, Compare = Compare(), Allocator = Allocator())
  -> set<Key, Compare, Allocator>;

template<class InputIterator, class Allocator>
set(InputIterator, InputIterator, Allocator)
  -> set<typename iterator_traits<InputIterator>::value_type,
         less<typename iterator_traits<InputIterator>::value_type>, Allocator>;

template<class Key, class Allocator>
set(initializer_list<Key>, Allocator) -> set<Key, less<Key>, Allocator>;

template <class Key, class Compare, class Allocator>
  bool operator==(const set<Key, Compare, Allocator>& x,
                  const set<Key, Compare, Allocator>& y);
template <class Key, class Compare, class Allocator>
  bool operator!=(const set<Key, Compare, Allocator>& x,
                  const set<Key, Compare, Allocator>& y);
template <class Key, class Compare, class Allocator>
  bool operator<(const set<Key, Compare, Allocator>& x,
                 const set<Key, Compare, Allocator>& y);
template <class Key, class Compare, class Allocator>
  bool operator>(const set<Key, Compare, Allocator>& x,
                 const set<Key, Compare, Allocator>& y);
template <class Key, class Compare, class Allocator>
  bool operator<=(const set<Key, Compare, Allocator>& x,
                  const set<Key, Compare, Allocator>& y);
template <class Key, class Compare, class Allocator>
  bool operator>=(const set<Key, Compare, Allocator>& x,
                  const set<Key, Compare, Allocator>& y);

// 26.4.6.3, specialized algorithms
template<class Key, class Compare, class Allocator>
  void swap(set<Key, Compare, Allocator>& x,
            set<Key, Compare, Allocator>& y)
    noexcept(noexcept(x.swap(y)));

}
```

# 26.4.6.2 set constructors, copy, and assignment [set.cons]

```
explicit set(const Compare& comp, const Allocator& = Allocator());
```

+   1 Effects: Constructs an empty set using the specified comparison objects and allocator.
+   2 Complexity: Constant.