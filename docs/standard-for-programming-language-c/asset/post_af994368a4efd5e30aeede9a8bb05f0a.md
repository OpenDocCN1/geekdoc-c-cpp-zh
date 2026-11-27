
[ Note: A container calls allocator_traits<A>::construct(m, p, args) to construct an element at p using args, with m == get_allocator(). The default construct in allocator will call ::new((void*)p) T(args), but specialized allocators may choose a different definition. — end note ]

- 16. In Table 86, X denotes an allocator-aware container class with a value_type of T using allocator of type A, u denotes a variable, a and b denote non-const lvalues of type X, t denotes an lvalue or a const rvalue of type X, rv denotes a non-const rvalue of type X, and m is a value of type A.

## Table 86 — Allocator-aware container requirements

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| allocator_type | A | Requires: allocator_type::value_type is the same as X::value_type. | compile time |
| get_allocator() | A | | constant |
| X(); X u; | | DefaultConstructible. Postconditions: u.empty() returns true, u.get_allocator() == A() | constant |
| X(m) X u(m); | | Postconditions: u.empty() returns true, u.get_allocator() == m | constant |
| X(t, m) X u(t, m); | | Requires: T is CopyInsertable into X. Postconditions: u == t, u.get_allocator() == m | linear |
| X(rv) X u(rv); | | Postconditions: u shall have the same elements as rv had before this construction; the value of u.get_allocator() shall be the same as the value of rv.get_allocator() before this construction. | constant |
| X(rv, m) X u(rv, m); | | Requires: T is MoveInsertable into X. Postconditions: u shall have the same elements, or copies of the elements, that rv had before this construction, u.get_allocator() == m | constant if m == rv.get_allocator(), otherwise linear |
| a = t | X& | Requires: T is CopyInsertable into X and CopyAssignable. Postconditions: a == t | linear |
| a = rv | X& | Requires: If allocator_traits<allocator_type>::propagate_on_container_copy_assignment::value is false, T is MoveInsertable into X and MoveAssignable. All existing elements of a are either move assigned to or destroyed. Postconditions: a shall be equal to the value that rv had before this assignment. | linear |
| a.swap(b) | void | exchanges the contents of a and b | constant |

## 23.2.2 Container data races

[container.requirements.dataraces]

- 1. For purposes of avoiding data races (17.5.5.9), implementations shall consider the following functions to be const: begin, end, rbegin, rend, front, back, data, find, lower_bound, upper_bound, equal_range, at and, except in associative or unordered associative containers, operator[].

- 2. Notwithstanding 17.5.5.9, implementations are required to avoid data races when the contents of the contained object in different elements in the same container, excepting vector<bool>, are modified concurrently.

- 3. [Note: For a vector<int> x with a size greater than one, x[1] = 5 and *x.begin() = 10 can be executed concurrently without a data race, but x[0] = 5 and x.begin()[1] = 10 executed concurrently may result in a data race. As an exception to the general rule, for a vector<bool> y, y[0] = true may race with y[1] = true. — end note]

## 23.2.3 Sequence containers

[sequence.reqmts]

- 1. A sequence container organizes a finite set of objects, all of the same type, into a strictly linear arrangement. The library provides four basic kinds of sequence containers: vector, forward_list, list, and deque. In addition, array is provided as a sequence container which provides limited sequence operations because it has a fixed number of elements. The library also provides container adaptors that make it easy to construct abstract data types, such as stacks or queues, out of the basic sequence container kinds (or out of other kinds of sequence containers that the user might define).

- 2. The sequence containers offer the programmer different complexity trade-offs and should be used accordingly. vector or array is the type of sequence container that should be used by default. list or forward_list should be used when there are frequent insertions and deletions from the middle of the sequence. deque is the data structure of choice when most insertions and deletions take place at the beginning or at the end of the sequence.

- 3. In Tables 87 and 88, X denotes a sequence container class, a denotes a value of type X containing elements of type T, u denotes the name of a variable being declared, A denotes X::allocator_type if the qualified-id X::allocator_type is valid and denotes a type (14.8.2) and allocator<T> if it doesn't, i and j denote iterators satisfying input iterator requirements and refer to elements implicitly convertible to value_type, [i, j) denotes a valid range, il designates an object of type initializer_list<value_type>, n denotes a value of type X::size_type, p denotes a valid constant iterator to a, q denotes a valid dereferenceable constant iterator to a, [q1, q2) denotes a valid range of constant iterators in a, t denotes an lvalue or a const rvalue of X::value_type, and rv denotes a non-const rvalue of X::value_type. Args denotes a template parameter pack; args denotes a function parameter pack with the pattern Args&&.

- 4. The complexities of the expressions are sequence dependent.

## Table 87 — Sequence container requirements (in addition to container)

| Expression | Return type | Assertion/note pre-/post-condition |
| :--- | :--- | :--- |
| X(n, t) X u(n, t); | | Requires: T shall be CopyInsertable into X. Postconditions: distance(begin(), end()) == n Constructs a sequence container with n copies of t |
| X(i, j) X u(i, j); | | Requires: T shall be EmplaceConstructible into X from *i. For vector, if the iterator does not meet the forward iterator requirements (24.2.5), T shall also be MoveInsertable into X. Each iterator in the range [i, j) shall be dereferenced exactly once. Postconditions: distance(begin(), end()) == distance(i, j) Constructs a sequence container equal to the range [i, j) |
| X(il) | | Equivalent to X(il.begin(), il.end()) |
| a = il | X& | Requires: T is CopyInsertable into X and CopyAssignable. Assigns the range [il.begin(), il.end()) into a. All existing elements of a are either assigned to or destroyed. Returns: *this. |
| a.emplace(p, args) | iterator | Requires: T is EmplaceConstructible into X from args. For vector and deque, T is also MoveInsertable into X and MoveAssignable. Effects: Inserts an object of type T constructed with std::forward<Args>(args)... before p. |
| a.insert(p, t) | iterator | Requires: T shall be CopyInsertable into X. For vector and deque, T shall also be CopyAssignable. Effects: Inserts a copy of t before p. |
| a.insert(p, rv) | iterator | Requires: T shall be MoveInsertable into X. For vector and deque, T shall also be MoveAssignable. Effects: Inserts a copy of rv before p. |
| a.insert(p, n, t) | iterator | Requires: T shall be CopyInsertable into X and CopyAssignable. Inserts n copies of t before p. |
| a.insert(p, i, j) | iterator | Requires: T shall be EmplaceConstructible into X from *i. For vector and deque, T shall also be MoveInsertable into X, MoveConstructible, MoveAssignable, and swappable (17.5.3.2). Each iterator in the range [i, j) shall be dereferenced exactly once. Requires: i and j are not iterators into a. Inserts copies of elements in [i, j) before p |
| a.insert(p, il) | iterator | a.insert(p, il.begin(), il.end()). |
| a.erase(q) | iterator | Requires: For vector and deque, T shall be MoveAssignable. Effects: Erases the element pointed to by q. |
| a.erase(q1, q2) | iterator | Requires: For vector and deque, T shall be MoveAssignable. Effects: Erases the elements in the range [q1, q2). |
| a.clear() | void | Destroys all elements in a. Invalidates all references, pointers, and iterators referring to the elements of a and may invalidate the past-the-end iterator. Postconditions: a.empty() returns true. Complexity: Linear. |
| a.assign(i, j) | void | Requires: T shall be EmplaceConstructible into X from *i and shall be assignable from *i. For vector, if the iterator does not meet the forward iterator requirements (24.2.5), T shall also be MoveInsertable into X. Each iterator in the range [i, j) shall be dereferenced exactly once. Requires: i, j are not iterators into a. Replaces elements in a with a copy of [i, j). Invalidates all references, pointers and iterators referring to the elements of a. For vector and deque, also invalidates the past-the-end iterator. |
| a.assign(il) | void | a.assign(il.begin(), il.end()). |
| a.assign(n, t) | void | Requires: T shall be CopyInsertable into X and CopyAssignable. Requires: t is not a reference into a. Replaces elements in a with n copies of t. Invalidates all references, pointers and iterators referring to the elements of a. For vector and deque, also invalidates the past-the-end iterator. |
