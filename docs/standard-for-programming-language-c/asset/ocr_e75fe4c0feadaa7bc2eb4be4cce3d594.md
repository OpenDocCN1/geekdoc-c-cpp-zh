# 28.10.7 match_results swap [re.results.swap]

```
void swap(match_results& that);
```

+   1 Effects: Swaps the contents of the two sequences.

+   2 Postconditions: *this contains the sequence of matched sub-expressions that were in that, that contains the sequence of matched sub-expressions that were in *this.

+   3 Complexity: Constant time.

```
template<class BidirectionalIterator, class Allocator>
void swap(match_results<BidirectionalIterator, Allocator>& m1,
          match_results<BidirectionalIterator, Allocator>& m2);
```

+   4 Effects: As if by m1.swap(m2).

# 28.10.8 match_results non-member functions [re.results.nonmember]

```
template<class BidirectionalIterator, class Allocator>
bool operator==(const match_results<BidirectionalIterator, Allocator>& m1,
                 const match_results<BidirectionalIterator, Allocator>& m2);
```

+   1 Returns: true if neither match result is ready, false if one match result is ready and the other is not. If both match results are ready, returns true only if:

+   (1.1) — m1.empty() && m2.empty(), or

+   (1.2) — !m1.empty() && !m2.empty(), and the following conditions are satisfied:

+   (1.2.1) — m1.prefix() == m2.prefix(),

+   (1.2.2) — m1.size() == m2.size() && equal(m1.begin(), m1.end(), m2.begin()), and

+   (1.2.3) — m1.suffix() == m2.suffix().

> [ Note: The algorithm equal is defined in Clause 25. — end note ]

```
template<class BidirectionalIterator, class Allocator>
bool operator!=(const match_results<BidirectionalIterator, Allocator>& m1,
                 const match_results<BidirectionalIterator, Allocator>& m2);
```

+   2 Returns: !(m1 == m2).

# 28.11 Regular expression algorithms [re.alg]

# 28.11.1 Exceptions [re.except]

+   1 The algorithms described in this subclause may throw an exception of type regex_error. If such an exception e is thrown, e.code() shall return either regex_constants::error_complexity or regex_constants::error_stack.

# 28.11.2 regex_match [re.alg.match]

```
template<class BidirectionalIterator, class Allocator, class charT, class traits>
bool regex_match(BidirectionalIterator first, BidirectionalIterator last,
                 match_results<BidirectionalIterator, Allocator>& m,
                 const basic_regex<charT, traits>& e,
                 regex_constants::match_flag_type flags = regex_constants::match_default);
```

+   1 Requires: The type BidirectionalIterator shall satisfy the requirements of a Bidirectional Iterator (24.2.6).