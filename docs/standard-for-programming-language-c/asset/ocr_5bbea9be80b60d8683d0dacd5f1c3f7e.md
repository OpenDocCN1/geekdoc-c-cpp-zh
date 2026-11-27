- first.

# 25.7.9 Bounded value

```
template<class T>
constexpr T clamp(const T& v, const T& lo, const T& hi);
template<class T, class Compare>
constexpr T clamp(const T& v, const T& lo, const T& hi, Compare comp);
```

+   1 Requires: The value of lo shall be no greater than hi. For the first form, type T shall be LessThanComparable (Table 21).

+   2 Returns: lo if v is less than lo, hi if hi is less than v, otherwise v.

+   3 [Note: If NaN is avoided, T can be a floating-point type. — end note]

+   4 Complexity: At most two comparisons.

# 25.7.10 Lexicographical comparison

```
template<class InputIterator1, class InputIterator2>
bool
lexicographical_compare(InputIterator1 first1, InputIterator1 last1,
                        InputIterator2 first2, InputIterator2 last2);
```

```
template<class ExecutionPolicy, class InputIterator1, class InputIterator2>
bool
lexicographical_compare(ExecutionPolicy&& exec,
                        InputIterator1 first1, InputIterator1 last1,
                        InputIterator2 first2, InputIterator2 last2);
```

```
template<class InputIterator1, class InputIterator2, class Compare>
bool
lexicographical_compare(InputIterator1 first1, InputIterator1 last1,
                        InputIterator2 first2, InputIterator2 last2,
                        Compare comp);
```

```
template<class ExecutionPolicy, class InputIterator1, class InputIterator2, class Compare>
bool
lexicographical_compare(ExecutionPolicy&& exec,
                        InputIterator1 first1, InputIterator1 last1,
                        InputIterator2 first2, InputIterator2 last2,
                        Compare comp);
```

+   1 Returns: true if the sequence of elements defined by the range [first1, last1) is lexicographically less than the sequence of elements defined by the range [first2, last2) and false otherwise.

+   2 Complexity: At most 2min(last1 - first1, last2 - first2) applications of the corresponding comparison.

+   3 Remarks: If two sequences have the same number of elements and their corresponding elements (if any) are equivalent, then neither sequence is lexicographically less than the other. If one sequence is a prefix of the other, then the shorter sequence is lexicographically less than the longer sequence. Otherwise, the lexicographical comparison of the sequences yields the same result as the comparison of the first corresponding pair of elements that are not equal.

+   4 [ Example: The following sample implementation satisfies these requirements:
+   for ( ; first1 != last1 && first2 != last2 ; ++first1, (void) ++first2 ) {
+     if (*first1 < *first2) return true;
+     if (*first2 < *first1) return false;
+   }