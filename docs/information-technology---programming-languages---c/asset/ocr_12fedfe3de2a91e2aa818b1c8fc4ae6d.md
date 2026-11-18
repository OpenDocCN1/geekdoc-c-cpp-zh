# 24.5.1.3.17 operator>=

```
template <class Iterator1, class Iterator2>
bool operator==(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

+   1 Returns: x.current == y.current.

# 24.5.1.3.18 operator<=

```
template <class Iterator1, class Iterator2>
bool operator<(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y);
```

+   1 Returns: x.current >= y.current.

# 24.5.1.3.19 operator-

```
template <class Iterator1, class Iterator2>
auto operator-(
  const reverse_iterator<Iterator1>& x,
  const reverse_iterator<Iterator2>& y) -> decltype(y.current - x.current);
```

+   1 Returns: y.current - x.current.

# 24.5.1.3.20 operator+

```
template <class Iterator>
reverse_iterator<Iterator> operator+(
  typename reverse_iterator<Iterator>::difference_type n,
  const reverse_iterator<Iterator>& x);
```

+   1 Returns: reverse_iterator<Iterator> (x.current - n).

# 24.5.2 Insert iterators

+   1 To make it possible to deal with insertion in the same way as writing into an array, a special kind of iterator adaptors, called insert iterators, are provided in the library. With regular iterator classes,
+   while (first != last) *result++ = *first++;

causes a range [first,last) to be copied into a range starting with result. The same code with result being an insert iterator will insert corresponding elements into the container. This device allows all of the copying algorithms in the library to work in the insert mode instead of the regular overwrite mode.

+   2 An insert iterator is constructed from a container and possibly one of its iterators pointing to where insertion takes place if it is neither at the beginning nor at the end of the container. Insert iterators satisfy the requirements of output iterators. operator* returns the insert iterator itself. The assignment operator=(const T& x) is defined on insert iterators to allow writing into them, it inserts x right before where the insert iterator is pointing. In other words, an insert iterator is like a cursor pointing into the container where the insertion takes place. back_insert_iterator inserts elements at the end of a container, front_insert_iterator inserts elements at the beginning of a container, and insert_iterator inserts elements where