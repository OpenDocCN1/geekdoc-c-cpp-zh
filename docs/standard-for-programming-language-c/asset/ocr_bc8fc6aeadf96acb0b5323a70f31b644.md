# Table 83 — Container requirements (continued)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- | :--- |
| `a = rv` | `X&` | All existing elements of `a` are either move assigned to or destroyed | `a` shall be equal to the value that `rv` had before this assignment | linear |
| `(a)->~X()` | `void` | | the destructor is applied to every element of `a`; any memory obtained is deallocated. | linear |
| `a.begin()` | `iterator; const_iterator for constant a` | | | constant |
| `a.end()` | `iterator; const_iterator for constant a` | | | constant |
| `a.cbegin()` | `const_iterator` | `const_cast<X const&>(a).begin();` | | constant |
| `a.cend()` | `const_iterator` | `const_cast<X const&>(a).end();` | | constant |
| `a == b` | `convertible to bool` | `==` is an equivalence relation. `a.end(), b.end(), b.begin(), b.end()` | `Requires: T is EqualityComparable` | Constant if `a.size() != b.size()` linear otherwise |
| `a != b` | `convertible to bool` | Equivalent to `!(a == b)` | | linear |
| `a.swap(b)` | `void` | | exchanges the contents of `a` and `b` | (Note A) |
| `swap(a, b)` | `void` | `a.swap(b)` | | (Note A) |
| `r = a` | `X&` | | `Postconditions: r == a.` | linear |
| `a.size()` | `size_type` | `distance(a.begin(), a.end())` | | constant |
| `a.max_size()` | `size_type` | `distance(begin(), end())` for the largest possible container | | constant |
| `a.empty()` | `convertible to bool` | `a.begin() == a.end()` | | constant |

Those entries marked “(Note A)” or “(Note B)” have linear complexity for `array` and have constant complexity for all other standard containers. [Note: The algorithm `equal()` is defined in Clause 25. — end note]

5 The member function `size()` returns the number of elements in the container. The number of elements is