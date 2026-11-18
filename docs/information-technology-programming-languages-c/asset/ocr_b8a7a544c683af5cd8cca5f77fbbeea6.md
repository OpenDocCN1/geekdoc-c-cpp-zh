# Table 91 — Unordered associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
|---|---|---|---|
| `X::key_equal` | `Pred` | `Requires: Pred is CopyConstructible. Pred shall be a binary predicate that takes two arguments of type key. Pred is an equivalence relation.` | `compile time` |
| `X::local_iterator` | `An iterator type whose category, value type, difference type, and pointer and reference types are the same as X::iterator's.` | `A local_iterator object may be used to iterate through a single bucket, but may not be used to iterate across buckets.` | `compile time` |
| `X::const_local_iterator` | `An iterator type whose category, value type, difference type, and pointer and reference types are the same as X::const_iterator's.` | `A const_local_iterator object may be used to iterate through a single bucket, but may not be used to iterate across buckets.` | `compile time` |
| `X::node_type` | `a specialization of node_handle class template, such that the public nested types are the same types as the corresponding types in X.` | `see 26.2.4` | `compile time` |
| `X(n, hf, eq) X a(n, hf, eq);` | `X` | `Effects: Constructs an empty container with at least n buckets, using hf as the hash function and eq as the key equality predicate.` | `O(n)` |
| `X(n, hf) X a(n, hf);` | `X` | `Requires: key_equal is DefaultConstructible. Effects: Constructs an empty container with at least n buckets, using hf as the hash function and key_equal() as the key equality predicate.` | `O(n)` |
| `X(n) X a(n);` | `X` | `Requires: hasher and key_equal are DefaultConstructible. Effects: Constructs an empty container with at least n buckets, using hasher() as the hash function and key_equal() as the key equality predicate.` | `O(n)` |