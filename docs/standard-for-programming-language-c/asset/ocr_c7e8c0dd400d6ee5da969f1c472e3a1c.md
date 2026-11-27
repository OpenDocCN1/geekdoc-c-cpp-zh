```
```cpp
constexpr move_iterator operator->(difference_type n) const;
constexpr move_iterator& operator++(difference_type n);
constexpr move_iterator unspecified-operator[](difference_type n) const;

private:
  Iterator current; // exposition only
};
```
```

```
```cpp
template <class Iterator1, class Iterator2>
constexpr bool operator==(
  const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator!=(
  const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator<(
  const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator<=(
  const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator>(
  const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr bool operator>=(
  const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
template <class Iterator1, class Iterator2>
constexpr auto operator-(
  const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y)
  -> decltype(x.base() - y.base());
template <class Iterator>
constexpr move_iterator<Iterator> operator+(
  typename move_iterator<Iterator>::difference_type n,
  const move_iterator<Iterator>& x);
template <class Iterator>
constexpr move_iterator<Iterator> make_move_iterator(Iterator i);
}
```
```

1 Let R denote iterator_traits<Iterator>::reference. If is_reference_v<R> is true, the template specialization move_iterator<Iterator> shall define the nested type named reference as a synonym for remove_reference_t<R>&&, otherwise as a synonym for R.

# **24.5.3.2 move_iterator requirements** [move.iter.requirements]

1 The template parameter Iterator shall meet the requirements of an input iterator (24.2.3). Additionally, if any of the bidirectional or random access traversal functions are instantiated, the template parameter shall meet the requirements for a Bidirectional Iterator (24.2.6) or a Random Access Iterator (24.2.7), respectively.

# **24.5.3.3 move_iterator operations** [move.iter.ops]

# **24.5.3.3.1 move_iterator constructors** [move.iter.op.const]

```
```cpp
constexpr move_iterator();
```
```

1 Effects: Constructs a move_iterator, value-initializing current. Iterator operations applied to the resulting iterator have defined behavior if and only if the corresponding operations are defined on a value-initialized iterator of type Iterator.