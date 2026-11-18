Table 103 — Unordered associative container requirements (in addition to container) (continued)

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| X(n, hf)<br>X a(n, hf) | X | Requires: hasher is CopyConstructible and key_equal is DefaultConstructible.<br>Effects: Constructs an empty container with at least n buckets, using hf as the hash function and key_equal() as the key equality predicate. | O(n) |
| X(n)<br>X a(n) | X | Requires: hasher and key_equal are DefaultConstructible.<br>Effects: Constructs an empty container with at least n buckets, using hasher() as the hash function and key_equal() as the key equality predicate. | O(n) |
| X()<br>X a | X | Requires: hasher and key_equal are DefaultConstructible.<br>Effects: Constructs an empty container with an unspecified number of buckets, using hasher() as the hash function and key_equal() as the key equality predicate. | constant |
| X(i, j, n, hf, eq)<br>X a(i, j, n, hf, eq) | X | Requires: hasher and key_equal are CopyConstructible.<br>value_type is EmplaceConstructible into X from *i.<br>Effects: Constructs an empty container with at least n buckets, using hf as the hash function and eq as the key equality predicate, and inserts elements from [i, j) into it. | Average case O(N) (N is distance(i, j)), worst case O(N^2) |