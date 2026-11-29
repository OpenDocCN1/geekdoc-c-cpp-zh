# # STL Algorithms

> > Form is liberating.  
> > – Engineer's proverb

+   - Introduction
+   - Algorithms
+     - Sequences; Policy Arguments; Complexity
+   - Nonmodifying Sequence Algorithms
+     - `for_each()`; Sequence Predicates; `count()`; `find()`; `equal()` and `mismatch()`; `search()`
+   - Modifying Sequence Algorithms
+     - `copy()`; `unique()`; `remove()` and `replace()`; `rotate()`, `random_shuffle()`, and `partition()`; Permutations; `fill()`; `swap()`
+   - Sorting and Searching
+     - Binary Search; `merge()`; Set Algorithms; Heaps; `lexicographical_compare()`
+   - Min and Max
+   - Advice

# ## 32.1 Introduction

This chapter presents the STL algorithms. The STL consists of the iterator, container, algorithm, and function object parts of the standard library. The rest of the STL is presented in Chapter 31 and Chapter 33.

# ## 32.2 Algorithms

There are about 80 standard algorithms defined in `<algorithm>`. They operate on sequences defined by a pair of iterators (for inputs) or a single iterator (for outputs). When copying, comparing, etc., two sequences, the first is represented by a pair of iterators, `[b:e)`, but the second by just a single