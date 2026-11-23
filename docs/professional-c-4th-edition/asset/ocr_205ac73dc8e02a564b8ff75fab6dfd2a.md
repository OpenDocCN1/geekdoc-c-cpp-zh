elements or the order of elements within the sequence. This category contains three types of algorithms. The following tables list and provide brief summaries of the various non-modifying algorithms. With these algorithms, you should rarely need to write a `for` loop to iterate over a sequence of values.

# Search Algorithms

These algorithms do not require the sequence to be sorted. _N_ is the size of the sequence to search in, and _M_ is the size of the pattern to find.

| ALGORITHM NAME | ALGORITHM SYNOPSIS | COMPLEXITY |
|---|---|---|
| `adjacent_find()` | Finds the first instance of two consecutive elements that are equal to each other or are equivalent to each other as specified by a predicate. | _O_(_N_) |
| `find()`
`find_if()` | Finds the first element that matches a value or causes a predicate to return true. | _O_(_N_) |
| `find_first_of()` | Like `find()`, but searches for one of several elements at the same time. | _O_(_NM_) |
| `find_if_not()` | Finds the first element that causes a predicate to return `false`. | _O_(_N_) |
| `find_end()` | Finds the last subsequence in a sequence that matches another sequence or whose elements are equivalent, as specified by a predicate. | _O_(_M_*(_N_-_M_)) |
| `search()` | Finds the first subsequence in a sequence that matches another sequence or whose elements are equivalent, as specified by a predicate.* | _O_(_NM_)* |
| `search_n()` | Finds the first instance of _n_ consecutive elements that are equal to a given value or relate to that value according to a predicate. | _O_(_N_) |

> *Since C++17, `search()` accepts an optional extra parameter to specify the searching algorithm to use (`default_searcher`, `boyer_moore_searcher`, or `boyer_moore_horspool_searcher`). With the Boyer-Moore searchers, the worst-case complexity is _O_(_N_+_M_) when the pattern is not found, and _O_(_NM_) when the pattern is found.

# Comparison Algorithms

The following comparison algorithms are provided. None of them require the source sequences to be ordered. All of them have a linear worst-case complexity.