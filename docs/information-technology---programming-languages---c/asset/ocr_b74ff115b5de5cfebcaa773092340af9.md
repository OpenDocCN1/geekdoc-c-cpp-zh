8 The iterator returned from a.insert(p, n, t) points to the copy of the first element inserted into a, or p if n == 0.

9 The iterator returned from a.insert(p, i, j) points to the copy of the first element inserted into a, or p if i == j.

10 The iterator returned from a.insert(p, il) points to the copy of the first element inserted into a, or p if il is empty.

11 The iterator returned from a.emplace(p, args) points to the new element constructed from args into a.

12 The iterator returned from a.erase(q) points to the element immediately following q prior to the element being erased. If no such element exists, a.end() is returned.

13 The iterator returned by a.erase(q1,q2) points to the element pointed to by q2 prior to any elements being erased. If no such element exists, a.end() is returned.

14 For every sequence container defined in this Clause and in Clause 21:

+   — If the constructor

```
```cpp
template <class InputIterator>
X(InputIterator first, InputIterator last,
const_allocator_type& alloc = allocator_type())
```
```

is called with a type InputIterator that does not qualify as an input iterator, then the constructor shall not participate in overload resolution.

+   — If the member functions of the forms:

```
```cpp
template <class InputIterator> // such as insert()
rt fx1(const_iterator p, InputIterator first, InputIterator last);

template <class InputIterator> // such as append(), assign()
rt fx2(InputIterator first, InputIterator last);

template <class InputIterator> // such as replace()
rt fx3(const_iterator i1, const_iterator i2, InputIterator first, InputIterator last);
```
```

are called with a type InputIterator that does not qualify as an input iterator, then these functions shall not participate in overload resolution.

15 The extent to which an implementation determines that a type cannot be an input iterator is unspecified, except that a minimum integral types shall not qualify as input iterators.

16 Table 101 lists operations that are provided for some types of sequence containers but not others. An implementation shall provide these operations for all container types shown in the “container” column, and shall implement them so as to take amortized constant time.

# Table 101 — Optional sequence container operations

| Expression | Return type | Operational semantics | Container |
|---|---|---|---|
| a.front() | reference; const_reference for constant a | *a.begin() | basic_string, array, deque, forward_list, list, list, vector |