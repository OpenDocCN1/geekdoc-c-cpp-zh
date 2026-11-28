| **Unord** | **Effect** |
| :--- | :--- |
| unordered_set<`Elem`> | An unordered set that by default hashes with `Hash<>` and compares `equal_to<>` (operator `==`) |
| unordered_set<`Elem`, `Hash`> | An unordered set that by default hashes with `Hash` and compares `equal_to<>` (operator `==`) |
| unordered_set<`Elem`, `Hash`, `Cmp`> | An unordered set that by default hashes with `Hash` and compares with `Cmp` |
| unordered_multiset<`Elem`> | An unordered multiset that by default hashes with `Hash<>` and compares `equal_to<>` (operator `==`) |
| unordered_multiset<`Elem`, `Hash`> | An unordered multiset that by default hashes with `Hash` and compares `equal_to<>` (operator `==`) |
| unordered_multiset<`Elem`, `Hash`, `Cmp`> | An unordered multiset that by default hashes with `Hash` and compares with `Cmp` |
| unordered_map<`Key`, `T`> | An unordered map that by default hashes with `Hash<>` and compares `equal_to<>` (operator `==`) |
| unordered_map<`Key`, `T`, `Hash`> | An unordered map that by default hashes with `Hash` and compares `equal_to<>` (operator `==`) |
| unordered_map<`Key`, `T`, `Hash`, `Cmp`> | An unordered map that by default hashes with `Hash` and compares with `Cmp` |
| unordered_multimap<`Key`, `T`> | An unordered multimap that by default hashes with `Hash<>` and compares `equal_to<>` (operator `==`) |
| unordered_multimap<`Key`, `T`, `Hash`> | An unordered multimap that by default hashes with `Hash` and compares `equal_to<>` (operator `==`) |
| unordered_multimap<`Key`, `T`, `Hash`, `Cmp`> | An unordered multimap that by default hashes with `Hash` and compares with `Cmp` |

Table 7.48. Possible Types Unord of Unordered Containers

For the construction, you have multiple abilities to pass arguments. On one hand, you can pass values as initial elements:

+   * An existing container of the same type (copy constructor)
+   * All elements of a range \[begin,end)
+   * All elements of an initializer list

On the other hand, you can pass arguments that influence the behavior of the unordered container:

+   * The hash function (either as template or as constructor argument)
+   * The equivalence criterion (either as template or as constructor argument)
+   * The initial number of buckets (as constructor argument)