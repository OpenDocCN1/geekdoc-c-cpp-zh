# 25.4.6.5 is_heap [is.heap]

```
```cpp
template<class RandomAccessIterator>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last);
```
```

+   1 Returns: is_heap_until(first, last) == last

```
```cpp
template<class RandomAccessIterator, class Compare>
bool is_heap(RandomAccessIterator first, RandomAccessIterator last, Compare comp);
```
```

+   2 Returns: is_heap_until(first, last, comp) == last

```
```cpp
template<class RandomAccessIterator>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last);
template<class RandomAccessIterator, class Compare>
RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last,
Compare comp);
```
```

+   3 Returns: If distance(first, last) < 2, returns last. Otherwise, returns the last iterator i in [first,last) for which the range [first,i) is a heap.

+   4 Complexity: Linear.

# 25.4.7 Minimum and maximum [alg.min.max]

```
```cpp
template<class T> const T& min(const T& a, const T& b);
template<class T, class Compare>
const T& min(const T& a, const T& b, Compare comp);
```
```

+   1 Requires: Type T is LessThanComparable (Table 18).

+   2 Returns: The smaller value.

+   3 Remarks: Returns the first argument when the arguments are equivalent.

```
```cpp
template<class T>
T min(initializer_list<T> t);
template<class T, class Compare>
T min(initializer_list<T> t, Compare comp);
```
```

+   4 Requires: T is LessThanComparable and CopyConstructible and t.size() > 0.

+   5 Returns: The smallest value in the initializer_list.

+   6 Remarks: Returns a copy of the leftmost argument when several arguments are equivalent to the smallest.

```
```cpp
template<class T> const T& max(const T& a, const T& b);
template<class T, class Compare>
const T& max(const T& a, const T& b, Compare comp);
```
```

+   7 Requires: Type T is LessThanComparable (Table 18).

+   8 Returns: The larger value.

+   9 Remarks: Returns the first argument when the arguments are equivalent.

```
```cpp
template<class T>
T max(initializer_list<T> t);
template<class T, class Compare>
```
```

§ 25.4.7