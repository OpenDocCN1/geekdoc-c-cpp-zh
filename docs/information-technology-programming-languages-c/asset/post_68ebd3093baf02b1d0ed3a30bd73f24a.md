
5 In addition to the requirements in this subclause, the nested *typedef-names* specified in 27.4.1 shall be provided for the iterator type. [*Note:* Either the iterator type must provide the *typedef-names* directly (in which case *iterator_traits* pick them up automatically), or an *iterator_traits* specialization must provide them. — *end note*]

6 Iterators that further satisfy the requirement that, for integral values n and dereferenceable iterator values a and (a + n), *(a + n) is equivalent to *(addressof(a) + n), are called *contiguous iterators*. [*Note:* For example, the type "pointer to int" is a contiguous iterator, but *reverse_iterator<int *>* is not. For a valid iterator range [a, b) with dereferenceable a, the corresponding range denoted by pointers [addressof(*a), addressof(*a) + (b - a)); b might not be dereferenceable. — *end note*]

7 Just as a regular pointer to an array guarantees that there is a pointer value pointing past the last element of the array, so for any iterator type there is an iterator value that points past the last element of a corresponding sequence. These values are called *past-the-end* values. Values of an iterator i for which the expression *i is defined are called *dereferenceable*. The library never assumes that past-the-end values are dereferenceable. Iterators can also have singular values that are not associated with any sequence. [*Example:* After the declaration of an uninitialized pointer x (as with int* x;), x must always be assumed to have a singular value of a pointer. — *end example*] Results of most expressions are undefined for singular values; the only exceptions are destroying an iterator that holds a singular value, the assignment of a non-singular value to an iterator that holds a singular value, and, for iterators that satisfy the DefaultConstructible requirements, using a value-initialized iterator as the source of a copy or move operation. [*Note:* This guarantee is not offered for default-initialization, although the distinction only matters for types with trivial default constructors such as pointers or aggregates holding pointers. — *end note*] In these cases the singular value is overwritten the same way as any other value. Dereferenceable values are always non-singular.

8 An iterator j is called *reachable* from an iterator i if and only if there is a finite sequence of applications of the expression ++i that makes i == j. If j is reachable from i, they refer to elements of the same sequence.

9 Most of the library's algorithmic templates that operate on data structures have interfaces that use ranges. A *range* is a pair of iterators that designate the beginning and end of the computation. A range [i, i) is an empty range; in general, a range [i, j) refers to the elements in the data structure starting with the element pointed to by i and up to but not including the element pointed to by j. Range [i, j) is valid if and only if j is reachable from i. The result of the application of functions in the library to invalid ranges is undefined.

10 All the categories of iterators require only those functions that are realizable for a given category in constant time (amortized). Therefore, requirement tables for the iterators do not have a complexity column.

11 Destruction of an iterator may invalidate pointers and references previously obtained from that iterator.

12 An *invalid* iterator is an iterator that may be singular. 261

13 In the following sections, a and b denote values of type X or const X, *difference_type* and *reference* refer to the types iterator_traits<X>::difference_type and iterator_traits<X>::reference, respectively, n denotes a value of *difference_type*, u, tmp, and m denote identifiers, r denotes a value of X&, t denotes a value of type T, o denotes a value of some type that is writable to the output iterator. [*Note:* For an iterator type X there must be an instantiation of *iterator_traits<X>* (27.4.1). — *end note*]

## 27.2.2 Iterator

1 The iterator requirements form the basis of the iterator concept taxonomy; every iterator satisfies the Iterator requirements. This set of requirements specifies operations for dereferencing and incrementing an iterator. Most algorithms will require additional operations to read (27.2.3) or write (27.2.4) values, or to provide a richer set of iterator movements (27.2.5, 27.2.6, 27.2.7).

2 A type X satisfies the Iterator requirements if:

- (2.1) — X satisfies the CopyConstructible, CopyAssignable, and Destructible requirements (20.5.3.1) and lvalues of type X are swappable (20.5.3.2), and
- (2.2) — the expressions in Table 94 are valid and have the indicated semantics.

261) This definition applies to pointers, since pointers are iterators. The effect of dereferencing an iterator that has been invalidated is undefined.

### Table 94 — Iterator requirements

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| `*r` | unspecified | | `Requires: r is dereferenceable.` |
| `++r` | `X&` | | |

## 27.2.3 Input iterators

[input.iterators]

1 A class or pointer type X satisfies the requirements of an input iterator for the value type T if X satisfies the Iterator (27.2.2) and EqualityComparable (Table 20) requirements and the expressions in Table 95 are valid and have the indicated semantics.

2 In Table 95, the term domain of == is used in the ordinary mathematical sense to denote the set of values over which == is (required to be) defined. This set can change over time. Each algorithm places additional requirements on the domain of == for the iterator values it uses. These requirements can be inferred from the uses that algorithm makes of == and !=. [*Example:* The call find(a, b, x) is defined only if the value of a has the property p defined as follows: b has property p and a value i has property p if (*i == x) or if (*i != x and *++i has property p). — *end example*]

### Table 95 — Input iterator requirements (in addition to Iterator)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| `a != b` | contextually convertible to bool | `!(a == b)` | `Requires: (a, b) is in the domain of ==.` |
| `*a` | reference, convertible to T | | `Requires: a is dereferenceable. The expression (void)*a, *a is equivalent to a. If a == b and (a, b) is in the domain of == then *a is equivalent to *b.` |
| `a->m` | `(*a).m` | | `Requires: a is dereferenceable.` |

### Table 95 — Input iterator requirements (in addition to Iterator) (continued)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| `++r` | `X&` | | `Requires: r is dereferenceable. Postconditions: r is dereferenceable or r is past-the-end; any copies of the previous value of r are no longer required either to be dereferenceable or to be in the domain of ==.` |
| `(void)r++` | | | `equivalent to (void)++r` |
| `*r++` | `convertible to T` | `{ T tmp = *r; ++r; return tmp; }` | |

3 [*Note:* For input iterators, `a == b` does not imply `++a == ++b`. (Equality does not guarantee the substitution property or referential transparency.) Algorithms on input iterators should never attempt to pass through the same iterator twice. They should be *single pass* algorithms. Value type `T` is not required to be a `CopyAssignable` type (Table 26). These algorithms can be used with istreams as the source of the input data through the `istream_iterator` class template. — *end note*]

## 27.2.4 Output iterators [output.iterators]

1 A class or pointer type `X` satisfies the requirements of an output iterator if `X` satisfies the `Iterator` requirements (27.2.2) and the expressions in Table 96 are valid and have the indicated semantics.

### Table 96 — Output iterator requirements (in addition to Iterator)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| `*r = o` | `result is not used` | | `Remarks: After this operation r is not required to be dereferenceable. Postconditions: r is incrementable.` |
| `++r` | `X&` | | `&r == ++r. Remarks: After this operation r is not required to be dereferenceable. Postconditions: r is incrementable.` |
| `r++` | `convertible to const X&` | `{ X tmp = r; ++r; return tmp; }` | `Remarks: After this operation r is not required to be dereferenceable. Postconditions: r is incrementable.` |
