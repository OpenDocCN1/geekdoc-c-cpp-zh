# Table 84 — Reversible container requirements

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `X::reverse_iterator` | iterator type whose value type is T | `reverse_iterator<iterator>` | compile time |
| `X::const_reverse_iterator` | Constant iterator type whose value type is T | `reverse_iterator<const_iterator>` | compile time |
| `a.rbegin()` | `reverse_iterator`; `const_reverse_iterator` for constant a | `reverse_iterator(end())` | constant |
| `a.rend()` | `reverse_iterator`; `const_reverse_iterator` for constant a | `reverse_iterator(begin())` | constant |
| `a.crbegin()` | `const_reverse_iterator` | `const_cast<X const&>(a).rbegin()` | constant |
| `a.crend()` | `const_reverse_iterator` | `const_cast<X const&>(a).rend()` | constant |

11 Unless otherwise specified (see 23.2.6.1, 23.2.7.1, 23.3.8.4, and 23.3.11.5) all container types defined in this Clause meet the following additional requirements:
(11.1) — if an exception is thrown by an insert() or emplace() function while inserting a single element, that function has no effects.
(11.2) — if an exception is thrown by a push_back(), push_front(), emplace_back(), or emplace_front() function, that function has no effects.
(11.3) — no erase(), clear(), pop_back() or pop_front() function throws an exception.
(11.4) — no copy constructor or assignment operator of a returned iterator throws an exception.
(11.5) — no swap() function throws an exception.
(11.6) — no swap() function invalidates any references, pointers, or iterators referring to the elements of the containers being swapped. [Note: The end() iterator does not refer to any element, so it may be invalidated. — end note]

12 Unless otherwise specified (either explicitly or by defining a function in terms of other functions), invoking a container member function or passing a container as an argument to a library function shall not invalidate iterators to, or change the values of, objects within that container.

13 A contiguous container is a container that supports random access iterators (24.2.7) and whose member types iterator and const_iterator are contiguous iterators (24.2.1).

14 Table 85 lists operations that are provided for some types of containers but not others. Those containers for which the listed operations are provided shall implement the semantics described in Table 85 unless otherwise stated.