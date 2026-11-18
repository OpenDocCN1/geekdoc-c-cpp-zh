```
template<class InputIterator, class RandomAccessIterator>
RandomAccessIterator partial_sort_copy(InputIterator first, InputIterator last,
                                       RandomAccessIterator result_first,
                                       RandomAccessIterator result_last);
```

```
template<class InputIterator, class RandomAccessIterator,
         class Compare>
RandomAccessIterator partial_sort_copy(InputIterator first, InputIterator last,
                                       RandomAccessIterator result_first,
                                       RandomAccessIterator result_last,
                                       Compare comp);
```

+   1 Effects: Places the first min(last - first, result_last - result_first) sorted elements into the range [result_first,result_first + min(last - first, result_last - result_first)).
+   2 Returns: The smaller of: result_last or result_first + (last - first).
+   3 Requires: RandomAccessIterator shall satisfy the requirements of ValueSwappable (17.6.3.2). The type of *result_first shall satisfy the requirements of MoveConstructible (Table 20) and of MoveAssignable (Table 22).
+   4 Complexity: Approximately (last - first) * log(min(last - first, result_last - result_first)) comparisons.

# 25.4.1.5 is_sorted [is.sorted]

```
template<class ForwardIterator>
bool is_sorted(ForwardIterator first, ForwardIterator last);
```

+   1 Returns: is_sorted_until(first, last) == last

```
template<class ForwardIterator, class Compare>
bool is_sorted(ForwardIterator first, ForwardIterator last,
               Compare comp);
```

+   2 Returns: is_sorted_until(first, last, comp) == last

```
template<class ForwardIterator>
ForwardIterator is_sorted_until(ForwardIterator first, ForwardIterator last);
template<class ForwardIterator, class Compare>
ForwardIterator is_sorted_until(ForwardIterator first, ForwardIterator last,
                                Compare comp);
```

+   3 Returns: If distance(first, last) < 2, returns last. Otherwise, returns the last iterator i in [first,last] for which the range [first,i) is sorted.
+   4 Complexity: Linear.

# 25.4.2 Nth element [alg.nth.element]

```
template<class RandomAccessIterator>
void nth_element(RandomAccessIterator first, RandomAccessIterator nth,
                 RandomAccessIterator last);
```

```
template<class RandomAccessIterator, class Compare>
```

§ 25.4.2