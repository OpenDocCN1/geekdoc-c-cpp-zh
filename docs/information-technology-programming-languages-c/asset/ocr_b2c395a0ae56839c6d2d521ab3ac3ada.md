Effects: Copies min(last - first, n) elements (the sample) from [first, last) (the population) to out such that each possible sample has equal probability of appearance. [Note: Algorithms that obtain such effects include selection sampling and reservoir sampling. — end note]

Returns: The end of the resulting sample range.

Complexity: O(last - first).

Remarks:
— Stable if and only if PopulationIterator satisfies the requirements of a forward iterator.
— To the extent that the implementation of this function makes use of random numbers, the object g shall serve as the implementation's source of randomness.

# 28.6.13 Shuffle [alg.random.shuffle]

```
template<class RandomAccessIterator, class UniformRandomBitGenerator>
void shuffle(RandomAccessIterator first,
 RandomAccessIterator last,
 UniformRandomBitGenerator&& g);
```

1 Requires: RandomAccessIterator shall satisfy the requirements of ValueSwappable (20.5.3.2). The type remove_reference_t<UniformRandomBitGenerator&> shall meet the requirements of a uniform random bit generator (29.6.1.3) type whose return type is convertible to iterator_traits<RandomAccessIterator>::difference_type.

2 Effects: Permutes the elements in the range [first, last) such that each possible permutation of those elements has equal probability of appearance.

3 Complexity: Exactly (last - first) - 1 swaps.

4 Remarks: To the extent that the implementation of this function makes use of random numbers, the object g shall serve as the implementation's source of randomness.

# 28.7 Sorting and related operations [alg.sorting]

1 All the operations in 28.7 have two versions: one that takes a function object of type Compare and one that uses an operator<.

2 Compare is a function object type (20.14). The return value of the function call operation applied to an object of type Compare, when contextually converted to bool (Clause 7), yields true if the first argument of the call is less than the second, and false otherwise. Compare comp is used throughout for algorithms assuming an ordering relation. It is assumed that comp will not apply any non-constant function through the dereferenced iterator.

3 For all algorithms that take Compare, there is a version that uses operator< instead. That is, comp(*i, *j) != false defaults to *i < *j != false. For algorithms other than those described in 28.7.3, comp shall induce a strict weak ordering on the values.

4 The term strict refers to the requirement of an irreflexive relation (!comp(x, x) for all x), and the term weak to requirements that are not as strong as those for a total ordering, but stronger than those for a partial ordering. If we define equiv(a, b) as !comp(a, b) && !comp(b, a), then the requirements are that comp and equiv both be transitive relations:

+   (4.1) — comp(a, b) && comp(b, c) implies comp(a, c)
+   (4.2) — equiv(a, b) && equiv(b, c) implies equiv(a, c)

> [Note: Under these conditions, it can be shown that

+   (4.3) — equiv is an equivalence relation