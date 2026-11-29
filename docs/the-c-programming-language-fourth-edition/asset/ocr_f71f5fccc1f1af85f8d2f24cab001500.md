Binary Search; merge(); Set Algorithms; Heaps;
lexocgraphical_compare() ptg10564057

+   •

Min and Max

+   •

Advice

# 32.1 Introduction

This chapter presents the STL algorithms. The STL consists of the iterator,
container, algorithm, and function object parts of the standard library. The
rest of the STL is presented in Chapter 31 and Chapter 33.

# 32.2 Algorithms

There are about 80 standard algorithms defined in <algorithm>. They
operate on sequences defined by a pair of iterators (for inputs) or a single
iterator (for outputs). When copying, comparing, etc., two sequences, the
first is represented by a pair of iterators, [b:e), but the second by just a
single

# 928 STL Algorithms

# Chapter 32

iterator, b2, which is considered the start of a sequence holding sufficient
elements for the algorithm, for example, as many elements as the first
sequence: [b2:b2+(e–b)). Some algorithms, such as sort(), require random-
access iterators; whereas many, such as find(), only read their elements in
random order so that they can make do with a forward iterator. Many algorithms
follow the usual convention of returning the end of a sequence to represent
“not found” (§4.5). I don’t mention that for each algorithm.

Algorithms, both the standard-library algorithms and the users’ own ones,
are important: