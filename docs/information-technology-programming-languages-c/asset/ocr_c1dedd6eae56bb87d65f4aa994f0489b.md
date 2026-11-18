```
public:

default_searcher(ForwardIterator1 pat_first, ForwardIterator1 pat_last,
           BinaryPredicate pred = BinaryPredicate());

template <class ForwardIterator2>
pair<ForwardIterator2, ForwardIterator2>
operator()(ForwardIterator2 first, ForwardIterator2 last) const;

private:
ForwardIterator1 pat_first_; // exposition only
ForwardIterator1 pat_last_; // exposition only
BinaryPredicate pred_; // exposition only
};
```

```
default_searcher(ForwardIterator pat_first, ForwardIterator pat_last,
           BinaryPredicate pred = BinaryPredicate());
```

1 Effects: Constructs a default_searcher object, initializing pat_first_ with pat_first, pat_last_ with pat_last, and pred with pred.
2 Throws: Any exception thrown by the copy constructor of BinaryPredicate or ForwardIterator1.

```
template<class ForwardIterator2>
pair<ForwardIterator2, ForwardIterator2>
operator()(ForwardIterator2 first, ForwardIterator2 last) const;
```

3 Effects: Returns a pair of iterators i and j such that
(3.1) — i == search(first, last, pat_first_, pat_last_, pred_), and
(3.2) — if i == last, then j == last, otherwise j == next(i, distance(pat_first_, pat_last_)).

# ## 23.14.14.2 Class template boyer_moore_searcher [func.search.bm]

```
template <class RandomAccessIterator1,
           class Hash = hash<typename iterator_traits<RandomAccessIterator1>::value_type>,
           class BinaryPredicate = equal_to<>>
class boyer_moore_searcher {
public:
boyer_moore_searcher(RandomAccessIterator1 pat_first,
           RandomAccessIterator1 pat_last,
           Hash hf = Hash(),
           BinaryPredicate pred = BinaryPredicate());

template <class RandomAccessIterator2>
pair<RandomAccessIterator2, RandomAccessIterator2>
operator()(RandomAccessIterator2 first, RandomAccessIterator2 last) const;

private:
RandomAccessIterator1 pat_first_; // exposition only
RandomAccessIterator1 pat_last_; // exposition only
Hash hash_; // exposition only
BinaryPredicate pred_; // exposition only
};
```