

- If (Mode & consume_header), the facet shall consume an initial header sequence, if present, when reading a multibyte sequence to determine the endianness of the subsequent multibyte sequence to be read.

- If (Mode & generate_header), the facet shall generate an initial header sequence when writing a multibyte sequence to advertise the endianness of the subsequent multibyte sequence to be written.

- If (Mode & little_endian), the facet shall generate a multibyte sequence in little-endian order, as opposed to the default big-endian order.

4 For the facet codecvt_utf8:

- The facet shall convert between UTF-8 multibyte sequences and UCS2 or UCS4 (depending on the size of Elem) within the program.

- Endianness shall not affect how multibyte sequences are read or written.

- The multibyte sequences may be written as either a text or a binary file.

5 For the facet codecvt_utf16:

- The facet shall convert between UTF-16 multibyte sequences and UCS2 or UCS4 (depending on the size of Elem) within the program.

- Multibyte sequences shall be read or written according to the Mode flag, as set out above.

- The multibyte sequences may be written only as a binary file. Attempting to write to a text file produces undefined behavior.

6 For the facet codecvt_utf8_utf16:

- The facet shall convert between UTF-8 multibyte sequences and UTF-16 (one or two 16-bit codes) within the program.

- Endianness shall not affect how multibyte sequences are read or written.

- The multibyte sequences may be written as either a text or a binary file.

SEE ALSO: ISO/IEC 10646-1:1993.

## 22.6 C library locales

1 Table 93 describes header <locale>.

Table 93 — Header <locale> synopsis

| Type | Name(s) |
| :--- | :--- |
| Macros: | LC_ALL LC_COLLATE LC_CTYPE LC_MONETARY LC_NUMERIC LC_TIME |
| Struct: | iconv |
| Functions: | localeconv setlocale |

2 The contents are the same as the Standard C library header <locale.h>.

3 Calls to the function setlocale may introduce a data race (17.6.5.9) with other calls to setlocale or with calls to the functions listed in Table 94.

SEE ALSO: ISO C Clause 7.4.

§ 22.6

Table 94 — Potential setlocale data races

| fprintf | isprint | iswdigit | localeconv | tolower |
| --- | --- | --- | --- | --- |
| fscanf | ispunct | iswgraph | mblen | toupper |
| isalnum | isspace | iswlower | mbstowcs | towlower |
| isalpha | isupper | iswprint | mbtowc | towupper |
| isblank | iswalnum | iswpunct | setlocale | wcscoll |
| iscntrl | iswalpha | iswspace | strcoll | wcstod |
| isdigit | iswblank | iswupper | strerror | wcstombs |
| isgraph | iswcntrl | iswxdigit | strtod | wcsxfrm |
| islower | iswctype | isxdigit | strxfrm | wctomb |

## 23 Containers library

### 23.1 General

1 This Clause describes components that C++ programs may use to organize collections of information.

2 The following subclauses describe container requirements, and components for sequence containers and associative containers, as summarized in Table 95.

| Subclause | Header(s) |
|---|---|
| 23.2 Requirements | |
| 23.3 Sequence containers | <array> <deque> <forward_list> <list> <vector> |
| 23.4 Associative containers | <map> <set> |
| 23.5 Unordered associative containers | <unordered_map> <unordered_set> |
| 23.6 Container adaptors | <queue> <stack> |

### 23.2 Container requirements

### 23.2.1 General container requirements

1 Containers are objects that store other objects. They control allocation and deallocation of these objects through constructors, destructors, insert and erase operations.

2 All of the complexity requirements in this Clause are stated solely in terms of the number of operations on the contained objects. [ Example: the copy constructor of type vector <vector<int> > has linear complexity, even though the complexity of copying each contained vector<int> is itself linear. — end example ]

3 For the components affected by this subclause that declare an allocator_type, objects stored in these components shall be constructed using the allocator_traits<allocator_type>::construct function and destroyed using the allocator_traits<allocator_type>::destroy function (20.6.8.2). These functions are called only for the container’s element type, not for internal types used by the container. [ Note: This means, for example, that a node-based container might need to construct nodes containing aligned buffers and call construct to place the element into the buffer. — end note ]

4 In Tables 96 and 97, X denotes a container class containing objects of type T, a and b denote values of type X, u denotes an identifier, r denotes a non-const value of type X, and rv denotes a non-const rvalue of type X.

Table 96 — Container requirements

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- | :--- |
| `X::value_type` | `T` | | `Requires: T is Destructible` | `compile time` |
| `X::reference` | `lvalue of T` | | | `compile time` |
| `X::const_reference` | `const lvalue of T` | | | `compile time` |
| `X::iterator` | `iterator type whose value type is T` | | `any iterator category that meets the forward iterator requirements. convertible to X::const_iterator.` | `compile time` |
| `X::const_iterator` | `constant iterator type whose value type is T` | | `any iterator category that meets the forward iterator requirements.` | `compile time` |
| `X::difference_type` | `signed integer type` | | `is identical to the difference type of X::iterator and X::const_iterator` | `compile time` |
| `X::size_type` | `unsigned integer type` | | `size_type can represent any non-negative value of difference_type` | `compile time` |
| `X u;` | | | `post: u.empty()` | `constant` |
| `X()` | | | `post: X().empty()` | `constant` |
| `X(a)` | | | `Requires: T is CopyInsertable into X (see below). post: a == X(a).` | `linear` |
| `X u(a)<br>X u = a;` | | | `Requires: T is CopyInsertable into X (see below). post: u == a.` | `linear` |
| `X u(rv)<br>X u = rv` | | | `post: u shall be equal to the value that rv had before this construction` | `(Note B)` |
| `a = rv` | `X&` | `All existing elements of a are either move assigned to or destroyed` | `a shall be equal to the value that rv had before this assignment` | `linear` |
| `a.~X()` | `void` | | `note: the destructor is applied to every element of a; all the memory is deallocated.` | `linear` |

Table 96 — Container requirements (continued)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition | Complexity |
|---|---|---|---|---|
| `a.begin()` | `iterator; const_iterator for constant a` | | | `constant` |
| `a.end()` | `iterator; const_iterator for constant a` | | | `constant` |
| `a.cbegin()` | `const_iterator` | `const_cast<X const&>(a).begin()` | | `constant` |
| `a.cend()` | `const_iterator` | `const_cast<X const&>(a).end()` | | `constant` |
| `a == b` | `convertible to bool` | `== is an equivalence relation. distance(a.begin(), a.end()) == distance(b.begin(), b.end()) && equal(a.begin(), a.end(), b.begin())` | `Requires: T is EqualityComparable` | `linear` |
| `a != b` | `convertible to bool` | `Equivalent to: !(a == b)` | | `linear` |
| `a.swap(b)` | `void` | | `exchanges the contents of a and b` | `(Note A)` |
| `swap(a, b)` | `void` | `a.swap(b)` | | `(Note A)` |
| `r = a` | `X&` | | `post: r == a.` | `linear` |
| `a.size()` | `size_type` | `distance(a.begin(), a.end())` | | `constant` |
| `a.max_size()` | `size_type` | `distance(begin(), end()) for the largest possible container` | | `constant` |
| `a.empty()` | `convertible to bool` | `a.begin() == a.end()` | | `constant` |

Notes: the algorithm equal() is defined in Clause 25. Those entries marked “(Note A)” or “(Note B)” have linear complexity for array and have constant complexity for all other standard containers.

5 The member function size() returns the number of elements in the container. The number of elements is defined by the rules of constructors, inserts, and erases.

6 begin() returns an iterator referring to the first element in the container. end() returns an iterator which is the past-the-end value for the container. If the container is empty, then begin() == end();

7 Unless otherwise specified, all containers defined in this clause obtain memory using an allocator (see 17.6.3.5). Copy constructors for these container types obtain an allocator by calling allocator_traits<allocator_-

§ 23.2.1
