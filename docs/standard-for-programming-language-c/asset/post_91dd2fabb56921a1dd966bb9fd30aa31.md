
- 1. Requires: The range [first, last - 1) shall be a valid heap. The type of *first shall satisfy the MoveConstructible requirements (Table 23) and the MoveAssignable requirements (Table 25).
- 2. Effects: Places the value in the location last - 1 into the resulting heap [first, last).
- 3. Complexity: At most log(last - first) comparisons.

## 25.7.7.2 pop_heap

```cpp
template<class RandomAccessIterator>
void pop_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void pop_heap(RandomAccessIterator first, RandomAccessIterator last,
              Compare comp);
```

- 1. Requires: The range [first, last) shall be a valid non-empty heap. RandomAccessIterator shall satisfy the requirements of ValueSwappable (17.5.3.2). The type of *first shall satisfy the requirements of MoveConstructible (Table 23) and of MoveAssignable (Table 25).
- 2. Effects: Swaps the value in the location first with the value in the location last - 1 and makes [first, last - 1) into a heap.
- 3. Complexity: At most 2 log(last - first) comparisons.

## 25.7.7.3 make_heap

```cpp
template<class RandomAccessIterator>
void make_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void make_heap(RandomAccessIterator first, RandomAccessIterator last,
               Compare comp);
```

- 1. Requires: The type of *first shall satisfy the MoveConstructible requirements (Table 23) and the MoveAssignable requirements (Table 25).
- 2. Effects: Constructs a heap out of the range [first, last).
- 3. Complexity: At most 3(last - first) comparisons.

## 25.7.7.4 sort_heap

```cpp
template<class RandomAccessIterator>
void sort_heap(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
void sort_heap(RandomAccessIterator first, RandomAccessIterator last,
               Compare comp);
```

- 1. Requires: The range [first, last) shall be a valid heap. RandomAccessIterator shall satisfy the requirements of ValueSwappable (17.5.3.2). The type of *first shall satisfy the requirements of MoveConstructible (Table 23) and of MoveAssignable (Table 25).
- 2. Effects: Sorts elements in the heap [first, last).
- 3. Complexity: At most N log(N) comparisons, where N = last - first.

## 25.7.7.5 is_heap

```cpp
template<class RandomAccessIterator>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last);
```

- 1 Returns: is_heap_until(first, last) == last

```cpp
template<class ExecutionPolicy, class RandomAccessIterator>
bool is_heap(ExecutionPolicy&& exec,
             RandomAccessIterator first, RandomAccessIterator last);
```

- 2 Returns: is_heap_until(std::forward<ExecutionPolicy>(exec), first, last) == last

```cpp
template<class RandomAccessIterator, class Compare>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last, Compare comp);
```

- 3 Returns: is_heap_until(first, last, comp) == last

```cpp
template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
bool is_heap(ExecutionPolicy&& exec,
             RandomAccessIterator first, RandomAccessIterator last, Compare comp);
```

- 4 Returns:
  is_heap_until(std::forward<ExecutionPolicy>(exec), first, last, comp) == last

```cpp
template<class RandomAccessIterator>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class ExecutionPolicy, class RandomAccessIterator>
RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                   RandomAccessIterator first, RandomAccessIterator last);
```

```cpp
template<class RandomAccessIterator, class Compare>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last,
                                   Compare comp);
```

```cpp
template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                   RandomAccessIterator first, RandomAccessIterator last,
                                   Compare comp);
```

- 5 Returns: If (last - first) < 2, returns last. Otherwise, returns the last iterator i in [first, last) for which the range [first, i) is a heap.

- 6 Complexity: Linear.

## 25.7.8 Minimum and maximum [alg.min.max]

```cpp
template<class T> constexpr const T& min(const T& a, const T& b);
template<class T, class Compare>
  constexpr const T& min(const T& a, const T& b, Compare comp);
```

- 1 Requires: For the first form, type T shall be LessThanComparable (Table 21).
- 2 Returns: The smaller value.
- 3 Remarks: Returns the first argument when the arguments are equivalent.
- 4 Complexity: Exactly one comparison.

```cpp
template<class T>
  constexpr T min(initializer_list<T> t);
template<class T, class Compare>
  constexpr T min(initializer_list<T> t, Compare comp);
```

- 5 Requires: T shall be CopyConstructible and t.size() > 0. For the first form, type T shall be LessThanComparable.
- 6 Returns: The smallest value in the initializer_list.
- 7 Remarks: Returns a copy of the leftmost argument when several arguments are equivalent to the smallest.
- 8 Complexity: Exactly t.size() - 1 comparisons.

```cpp
template<class T> constexpr const T& max(const T& a, const T& b);
template<class T, class Compare>
constexpr const T& max(const T& a, const T& b, Compare comp);
```

- 1 Requires: For the first form, type T shall be LessThanComparable (Table 21).
- 2 Returns: The larger value.
- 3 Remarks: Returns the first argument when the arguments are equivalent.
- 4 Complexity: Exactly one comparison.

```cpp
template<class T>
constexpr T max(initializer_list<T> t);
template<class T, class Compare>
constexpr T max(initializer_list<T> t, Compare comp);
```

- 5 Requires: T shall be CopyConstructible and t.size() > 0. For the first form, type T shall be LessThanComparable.
- 6 Returns: The largest value in the initializer_list.
- 7 Remarks: Returns a copy of the leftmost argument when several arguments are equivalent to the largest.
- 8 Complexity: Exactly t.size() - 1 comparisons.

```cpp
template<class T> constexpr pair<const T&, const T&> minmax(const T& a, const T& b);
template<class T, class Compare>
constexpr pair<const T&, const T&> minmax(const T& a, const T& b, Compare comp);
```

- 1 Requires: For the first form, type T shall be LessThanComparable (Table 21).
- 2 Returns: pair<const T&, const T&>(b, a) if b is smaller than a, and pair<const T&, const T&>(a, b) otherwise.
- 3 Remarks: Returns pair<const T&, const T&>(a, b) when the arguments are equivalent.
- 4 Complexity: Exactly one comparison.

```cpp
template<class T>
constexpr T minmax(initializer_list<T> t);
template<class T, class Compare>
constexpr pair<T, T> minmax(initializer_list<T> t, Compare comp);
```

- 5 Requires: T shall be CopyConstructible and t.size() > 0. For the first form, type T shall be LessThanComparable.
- 6 Returns: pair<T, T>(x, y), where x has the smallest and y has the largest value in the initializer list.
- 7 Remarks: x is a copy of the leftmost argument when several arguments are equivalent to the smallest. y is a copy of the rightmost argument when several arguments are equivalent to the largest.
- 8 Complexity: At most (3/2)t.size() applications of the corresponding predicate.

```cpp
template<class ForwardIterator>
constexpr ForwardIterator min_element(ForwardIterator first, ForwardIterator last);
template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator min_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
constexpr ForwardIterator min_element(ForwardIterator first, ForwardIterator last,
                                      Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
ForwardIterator min_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last,
                            Compare comp);
```

- 25 Returns: The first iterator i in the range [first, last) such that for every iterator j in the range [first, last) the following corresponding conditions hold: !(*j < *i) or comp(*j, *i) == false. Returns last if first == last.

- 26 Complexity: Exactly max(last - first - 1, 0) applications of the corresponding comparisons.

```cpp
template<class ForwardIterator>
constexpr ForwardIterator max_element(ForwardIterator first, ForwardIterator last);

template<class ExecutionPolicy, class ForwardIterator>
ForwardIterator max_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
constexpr ForwardIterator max_element(ForwardIterator first, ForwardIterator last,
                                      Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
ForwardIterator max_element(ExecutionPolicy&& exec,
                            ForwardIterator first, ForwardIterator last,
                            Compare comp);
```

- 27 Returns: The first iterator i in the range [first, last) such that for every iterator j in the range [first, last) the following corresponding conditions hold: !(*i < *j) or comp(*i, *j) == false. Returns last if first == last.

- 28 Complexity: Exactly max(last - first - 1, 0) applications of the corresponding comparisons.

```cpp
template<class ForwardIterator>
constexpr pair<ForwardIterator, ForwardIterator>
minmax_element(ForwardIterator first, ForwardIterator last);

template<class ExecutionPolicy, class ForwardIterator>
pair<ForwardIterator, ForwardIterator>
minmax_element(ExecutionPolicy&& exec,
               ForwardIterator first, ForwardIterator last);

template<class ForwardIterator, class Compare>
constexpr pair<ForwardIterator, ForwardIterator>
minmax_element(ForwardIterator first, ForwardIterator last, Compare comp);

template<class ExecutionPolicy, class ForwardIterator, class Compare>
pair<ForwardIterator, ForwardIterator>
minmax_element(ExecutionPolicy&& exec,
               ForwardIterator first, ForwardIterator last, Compare comp);
```

- 29 Returns: make_pair(first, first) if [first, last) is empty, otherwise make_pair(m, M), where m is the first iterator in [first, last) such that no iterator in the range refers to a smaller element, and where M is the last iterator 266 in [first, last) such that no iterator in the range refers to a larger element.

266) This behavior intentionally differs from max_element().
