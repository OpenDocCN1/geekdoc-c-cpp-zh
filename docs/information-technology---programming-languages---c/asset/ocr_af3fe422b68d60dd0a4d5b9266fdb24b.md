continue to refer to this same element but as a member of *this. Iterators to *i (including i itself) continue to refer to the same element, but now behave as iterators into *this, not into x.

8 Requires: i is a valid dereferenceable iterator of x.
9 Throws: Nothing.
10 Complexity: Constant time.

```
void splice(const_iterator position, list<T,Allocator>& x, const_iterator first,
 const_iterator last);
void splice(const_iterator position, list<T,Allocator>&& x, const_iterator first,
 const_iterator last);
```

11 Effects: Inserts elements in the range [first,last) before position and removes the elements from x.
12 Requires: [first, last) is a valid range in x. The result is undefined if position is an iterator in the range [first,last). Pointers and references to the moved elements of x now refer to those same elements but as members of *this. Iterators referring to the moved elements will continue to refer to their elements, but they now behave as iterators into *this, not into x.
13 Throws: Nothing.
14 Complexity: Constant time if &x == this; otherwise, linear time.

```
void remove(const T& value);
template <class Predicate> void remove_if(Predicate pred);
```

15 Effects: Erases all the elements in the list referred by a list iterator i for which the following conditions hold: *i == value, pred(*i) != false. Invalidates only the iterators and references to the erased elements.
16 Throws: Nothing unless an exception is thrown by *i == value or pred(*i) != false.
17 Remarks: Stable.
18 Complexity: Exactly size() applications of the corresponding predicate.

```
void unique();
template <class BinaryPredicate> void unique(BinaryPredicate binary_pred);
```

19 Effects: Erases all but the first element from every consecutive group of equal elements referred to by the iterator i in the range [first + 1,last) for which *i == *(i-1) (for the version of unique with no arguments) or pred(*i, *(i - 1)) (for the version of unique with a predicate argument) holds. Invalidates only the iterators and references to the erased elements.
20 Throws: Nothing unless an exception in thrown by *i == *(i-1) or pred(*i, *(i - 1))
21 Complexity: If the range [first, last) is not empty, exactly (last - first) - 1 applications of the corresponding predicate, otherwise no applications of the predicate.

```
void merge(list<T,Allocator>& x);
void merge(list<T,Allocator>&& x);
template <class Compare> void merge(list<T,Allocator>& x, Compare comp);
template <class Compare> void merge(list<T,Allocator>&& x, Compare comp);
```

22 Requires: comp shall define a strict weak ordering (25.4), and both the list and the argument list shall be sorted according to this ordering.

# § 23.3.5.5