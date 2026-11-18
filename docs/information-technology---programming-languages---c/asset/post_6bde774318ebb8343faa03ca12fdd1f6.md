
reference top() { return c.back(); }
const_reference top() const { return c.back(); }
void push(const value_type& x) { c.push_back(x); }
void push(value_type&& x) { c.push_back(std::move(x)); }
template <class... Args> void emplace(Args&&... args) { c.emplace_back(std::forward<Args>(args)...); }
void pop() { c.pop_back(); }
void swap(stack& s) noexcept(noexcept(swap(c, s.c))) { using std::swap; swap(c, s.c); }
};

template <class T, class Container>
bool operator==(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator!=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator<(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator>(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator<=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator>=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Allocator>
void swap(stack<T, Allocator>& x, stack<T, Allocator>& y);
template <class T, class Container, class Alloc>
struct uses_allocator<stack<T, Container>, Alloc>
: uses_allocator<Container, Alloc>::type {};

### 23.6.5.3 stack constructors [stack.cons]

- explicit stack(const Container& cont);

  1 Effects: Initializes c with cont.

- explicit stack(Container&& cont = Container());

  2 Effects: Initializes c with std::move(cont).

### 23.6.5.4 stack constructors with allocators [stack.cons.alloc]

- 1 If uses_allocator<container_type, Alloc>::value is false, the constructors in this subclause shall not participate in overload resolution.

```
template <class Alloc>
explicit stack(const Alloc& a);
```

- 2 Effects: Initializes c with a.

```
template <class Alloc>
stack(const container_type& cont, const Alloc& a);
```

- 3 Effects: Initializes c with cont as the first argument and a as the second argument.

```
template <class Alloc>
stack(container_type&& cont, const Alloc& a);
```

- 4 Effects: Initializes c with std::move(cont) as the first argument and a as the second argument.

```
template <class Alloc>
stack(const stack& s, const Alloc& a);
```

- 5 Effects: Initializes c with s.c as the first argument and a as the second argument.

```
template <class Alloc>
stack(stack&& s, const Alloc& a);
```

- 6 Effects: Initializes c with std::move(s.c) as the first argument and a as the second argument.

### 23.6.5.5 stack operators [stack.ops]

```
template <class T, class Container>
bool operator==(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 1 Returns: x.c == y.c.

```
template <class T, class Container>
bool operator!=(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 2 Returns: x.c != y.c.

```
template <class T, class Container>
bool operator<(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 3 Returns: x.c < y.c.

```
template <class T, class Container>
bool operator<=(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 4 Returns: x.c <= y.c.

```
template <class T, class Container>
bool operator>(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 5 Returns: x.c > y.c.

```
template <class T, class Container>
bool operator>=(const stack<T, Container>& x,
 const stack<T, Container>& y);
```

- 6 Returns: x.c >= y.c.

### 23.6.5.6 stack specialized algorithms [stack.special]

```
template <class T, class Container>
void swap(stack<T, Container>& x, stack<T, Container>& y) noexcept(noexcept(x.swap(y)));
```

- 1 Effects: x.swap(y).

## 24 Iterators library [iterators]

### 24.1 General [iterators.general]

1 This Clause describes components that C++ programs may use to perform iterations over containers (Clause 23), streams (27.7), and stream buffers (27.6).

2 The following subclauses describe iterator requirements, and components for iterator primitives, predefined iterators, and stream iterators, as summarized in Table 104.

Table 104 — Iterators library summary

| Subclause | Header(s) |
| :--- | :--- |
| 24.2 Requirements | |
| 24.4 Iterator primitives | `<iterator>` |
| 24.5 Predefined iterators | |
| 24.6 Stream iterators | |

### 24.2 Iterator requirements [iterator.requirements]

#### 24.2.1 In general [iterator.requirements.general]

1 Iterators are a generalization of pointers that allow a C++ program to work with different data structures (containers) in a uniform manner. To be able to construct template algorithms that work correctly and efficiently on different types of data structures, the library formalizes not just the interfaces but also the semantics and complexity assumptions of iterators. All input iterators `i` support the expression `*i`, resulting in a value of some object type `T`, called the _value type_ of the iterator. All output iterators support the expression `*i = o` where `o` is a value of some type that is in the set of types that are _writable_ to the particular iterator type of `i`. All iterators `i` for which the expression `(*i).m` is well-defined, support the expression `i->m` with the same semantics as `(*i).m`. For every iterator type `X` for which equality is defined, there is a corresponding signed integer type called the _difference type_ of the iterator.

2 Since iterators are an abstraction of pointers, their semantics is a generalization of most of the semantics of pointers in C++. This ensures that every function template that takes iterators works as well with regular pointers. This International Standard defines five categories of iterators, according to the operations defined on them: _input iterators_, _output iterators_, _forward iterators_, _bidirectional iterators_ and _random access iterators_, as shown in Table 105.

Table 105 — Relations among iterator categories

| Random Access → Bidirectional → Forward → Input → Output |
| :--- |

3 Forward iterators satisfy all the requirements of input iterators and can be used whenever an input iterator is specified; Bidirectional iterators also satisfy all the requirements of forward iterators and can be used whenever a forward iterator is specified; Random access iterators also satisfy all the requirements of bidirectional iterators and can be used whenever a bidirectional iterator is specified.

Iterators that further satisfy the requirements of output iterators are called *mutable iterators*. Nonmutable iterators are referred to as *constant iterators*.

Just as a regular pointer to an array guarantees that there is a pointer value pointing past the last element of the array, so for any iterator type there is an iterator value that points past the last element of a corresponding sequence. These values are called *past-the-end* values. Values of an iterator `i` for which the expression `*i` is defined are called *dereferenceable*. The library never assumes that past-the-end values are dereferenceable. Iterators can also have singular values that are not associated with any sequence. [ *Example:* After the declaration of an uninitialized pointer `x` (as with `int* x;`), `x` must always be assumed to have a singular value of a pointer. — *end example*] Results of most expressions are undefined for singular values; the only exceptions are destroying an iterator that holds a singular value, the assignment of a non-singular value to an iterator that holds a singular value, and, for iterators that satisfy the `DefaultConstructible` requirements, using a value-initialized iterator as the source of a copy or move operation. [ *Note:* This guarantee is not offered for default initialization, although the distinction only matters for types with trivial default constructors such as pointers or aggregates holding pointers. — *end note*] In these cases the singular value is overwritten the same way as any other value. Dereferenceable values are always non-singular.

An iterator `j` is called *reachable* from an iterator `i` if and only if there is a finite sequence of applications of the expression `++i` that makes `i == j`. If `j` is reachable from `i`, they refer to elements of the same sequence.

Most of the library's algorithmic templates that operate on data structures have interfaces that use ranges. A range is a pair of iterators that designate the beginning and end of the computation. A range `[i,i)` is an empty range; in general, a range `[i,j)` refers to the elements in the data structure starting with the element pointed to by `i` and up to but not including the element pointed to by `j`. Range `[i,j)` is valid if and only if `j` is reachable from `i`. The result of the application of functions in the library to invalid ranges is undefined.

All the categories of iterators require only those functions that are realizable for a given category in constant time (amortized). Therefore, requirement tables for the iterators do not have a complexity column.

Destruction of an iterator may invalidate pointers and references previously obtained from that iterator.

An *invalid iterator* is an iterator that may be singular.267

In the following sections, `a` and `b` denote values of type `X` or `const X`, `difference_type` and `reference` refer to the types `iterator_traits<X>::difference_type` and `iterator_traits<X>::reference`, respectively, `n` denotes a value of `difference_type`, `u`, `tmp`, and `m` denote identifiers, `r` denotes a value of `X&`, `t` denotes a value of type `T`, `o` denotes a value of some type that is writable to the output iterator. [ *Note:* For an iterator type `X` there must be an instantiation of `iterator_traits<X>` (24.4.1). — *end note*]

#### 24.2.2 Iterator [iterator.iterators]

The *Iterator* requirements form the basis of the iterator concept taxonomy; every iterator satisfies the *Iterator* requirements. This set of requirements specifies operations for dereferencing and incrementing an iterator. Most algorithms will require additional operations to read (24.2.3) or write (24.2.4) values, or to provide a richer set of iterator movements (24.2.5, 24.2.6, 24.2.7).

- A type `X` satisfies the *Iterator* requirements if:
  - `X` satisfies the `CopyConstructible`, `CopyAssignable`, and `Destructible` requirements (17.6.3.1) and lvalues of type `X` are swappable (17.6.3.2), and
  - the expressions in Table 106 are valid and have the indicated semantics.

267) This definition applies to pointers, since pointers are iterators. The effect of dereferencing an iterator that has been invalidated is undefined.
