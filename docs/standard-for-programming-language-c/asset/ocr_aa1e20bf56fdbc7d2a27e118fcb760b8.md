```
1 Returns: is_heap_until(first, last) == last
  template<class ExecutionPolicy, class RandomAccessIterator>
    bool is_heap(ExecutionPolicy&& exec,
                 RandomAccessIterator first, RandomAccessIterator last);
2 Returns: is_heap_until(std::forward<ExecutionPolicy>(exec), first, last) == last
  template<class RandomAccessIterator, class Compare>
    bool is_heap(RandomAccessIterator first, RandomAccessIterator last, Compare comp);
3 Returns: is_heap_until(first, last, comp) == last
  template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
    bool is_heap(ExecutionPolicy&& exec,
                 RandomAccessIterator first, RandomAccessIterator last, Compare comp);
4 Returns:
  is_heap_until(std::forward<ExecutionPolicy>(exec), first, last, comp) == last
  template<class RandomAccessIterator>
    RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last);
  template<class ExecutionPolicy, class RandomAccessIterator>
    RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                       RandomAccessIterator first, RandomAccessIterator last);
  template<class RandomAccessIterator, class Compare>
    RandomAccessIterator is_heap_until(RandomAccessIterator first, RandomAccessIterator last,
                                       Compare comp);
  template<class ExecutionPolicy, class RandomAccessIterator, class Compare>
    RandomAccessIterator is_heap_until(ExecutionPolicy&& exec,
                                       RandomAccessIterator first, RandomAccessIterator last,
                                       Compare comp);
```

5 Returns: If (last - first) < 2, returns last. Otherwise, returns the last iterator i in [first, last) for which the range [first, i) is a heap.

6 Complexity: Linear.

# 25.7.8 Minimum and maximum [alg.min.max]

```
template<class T> constexpr const T& min(const T& a, const T& b);
template<class T, class Compare>
  constexpr const T& min(const T& a, const T& b, Compare comp);
```

+   1 Requires: For the first form, type T shall be LessThanComparable (Table 21).
+   2 Returns: The smaller value.
+   3 Remarks: Returns the first argument when the arguments are equivalent.
+   4 Complexity: Exactly one comparison.

```
template<class T>
  constexpr T min(initializer_list<T> t);
template<class T, class Compare>
  constexpr T min(initializer_list<T> t, Compare comp);
```

+   5 Requires: T shall be CopyConstructible and t.size() > 0. For the first form, type T shall be LessThanComparable.
+   6 Returns: The smallest value in the initializer_list.