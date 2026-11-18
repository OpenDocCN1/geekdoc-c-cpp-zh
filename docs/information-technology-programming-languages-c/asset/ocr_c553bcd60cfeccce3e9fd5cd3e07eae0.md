```
template <class BidirectionalIterator, class Allocator>
bool operator==(const match_results<BidirectionalIterator, Allocator>& m1,
const match_results<BidirectionalIterator, Allocator>& m2);
2 Returns: (!m1 == m2).
```

# ## 31.11 Regular expression algorithms [re.alg]

# ### 31.11.1 Exceptions [re.except]

The algorithms described in this subclause may throw an exception of type regex_error. If such an exception e is thrown, e.code() shall return either regex_constants::error_complexity or regex_constants::error_stack.

# ### 31.11.2 regex_match [re.alg.match]

```
template <class BidirectionalIterator, class Allocator, class charT, class traits>
bool regex_match(BidirectionalIterator first, BidirectionalIterator last,
match_results<BidirectionalIterator, Allocator>& m,
const basic_regex<charT, traits>& e,
regex_constants::match_flag_type flags = regex_constants::match_default);
```

+   1. Requires: The type BidirectionalIterator shall satisfy the requirements of a Bidirectional Iterator (27.2.6).

+   2. Effects: Determines whether there is a match between the regular expression e, and all of the character sequence [first, last). The parameter flags is used to control how the expression is matched against the character sequence. When determining if there is a match, only potential matches that match the entire character sequence are considered. Returns true if such a match exists, false otherwise. [Example:
+   std::regex re("Get(Value)");
+   std::cmatch m;
+   regex_search("GetValue", m, re); // returns true, and m[0] contains "Get"
+   regex_match("GetValue", m, re); // returns true, and m[0] contains "GetValue"
+   regex_search("GetValues", m, re); // returns true, and m[0] contains "Get"
+   regex_match("GetValues", m, re); // returns false
+   — end example]

+   3. Postconditions: m.ready() == true in all cases. If the function returns false, then the effect on parameter m is unspecified except that m.size() returns 0 and m.empty() returns true. Otherwise the effects on parameter m are given in Table 135.

Table 135 — Effects of regex_match algorithm

| Element | Value |
|---|---|
| m.size() | 1 + e.mark_count() |
| m.empty() | false |
| m.prefix().first | first |
| m.prefix().second | first |
| m.prefix().matched | false |
| m.suffix().first | last |
| m.suffix().second | last |
| m.suffix().matched | false |
| m[0].first | first |
| m[0].second | last |