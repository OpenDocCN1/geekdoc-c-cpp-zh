
## Chapter 39

### `<clocale>`
Represent cultural differences C-style

### `<codecvt>`
Code conversion facets

§39.4.6

A locale localizes differences such as the output format for dates, the symbol used to represent currency, and string collation criteria that vary among different natural languages and cultures.

# Language Support

### `<limits>`
Numeric limits

§40.2

### `<climits>`
C-style numeric scalar-limit macros

§40.2

### `<cfloat>`
C-style numeric floating-point limit macros

§40.2

### `<cstdint>`
Standard integer type names

§43.7

### `<new>`
Dynamic memory management

§11.2.3

### `<typeinfo>`
Run-time type identification support

§22.5

### `<exception>`
Exception-handling support

§30.4.1.1

### `<initializer_list>`
`initializer_list`

§30.3.1

### `<cstddef>`
C library language support

§10.3.1

### `<cstdarg>`
Variable-length function argument lists

§12.2.4

### `<csetjmp>`
C-style stack unwinding

### `<cstdlib>`
Program termination

§15.4.3

### `<ctime>`
System clock

§43.6

### `<csignal>`
C-style signal handling

The `<cstddef>` header defines the type of values returned by `sizeof()`, `size_t`, the type of the result of pointer subtraction and of array subscripts, `ptrdiff_t` (§10.3.1), and the infamous `NULL` macro (§7.2.2).

C-style stack unwinding (using `setjmp` and `longjmp` from `<csetjmp>`) is incompatible with the use of destructors and with exception handling (Chapter 13, §30.4) and is best avoided. C-style stack unwinding and signals are not discussed in this book.

# Numerics

### `<complex>`
Complex numbers and operations

§40.4

### `<valarray>`
Numeric vectors and operations

§40.5

### `<numeric>`
Generalized numeric operations

§40.6

### `<cmath>`
Standard mathematical functions

§40.3

### `<cstdlib>`
C-style random numbers

§40.7

### `<random>`
Random number generators

§40.7

For historical reasons, `abs()` and `div()` are found in `<cstdlib>` rather than in `<cmath>` with the rest of the mathematical functions (§40.3).

# 866 Standard-Library Overview

# Chapter 30

# Concurrency

### `<atomic>`
Atomic types and operations

§41.3

### `<condition_variable>`
Waiting for an action

§42.3.4

### `<future>`
Asynchronous task

§42.4.4

### `<mutex>`
Mutual exclusion classes

§42.3.1

### `<thread>`
Threads

§42.2

C provides standard-library facilities of varying relevance to C++ programmers. The C++ standard library provides access to all such facilities:

### C Compatibility

### `<cinttypes>`
Aliases for common integer types

§43.7

### `<cstdbool>`
C bool

### `<ccomplex>`
C complex numbers

### `<cfenv>`
Floating-point environment

### `<cstdalign>`
C alignment

### `<ctgmath>`
C “type generic math”: `<complex>` and `<cmath>`

The `<cstdbool>` header will not define macros `bool`, `true`, or `false`. The `<cstdalign>` header will not define a macro `alignas`. The `.h` equivalents to `<cstdbool>`, `<ccomplex>`, `<cstdalign>`, and `<ctgmath>` approximate C++ facilities for C. Avoid them if you can.

The `<cfenv>` header provides types (such as `fenv_t` and `fexcept_t`), floating-point status flags, and control modes describing an implementation’s floating-point environment.

A user or a library implementer is not allowed to add or subtract declarations from the standard headers. Nor is it acceptable to try to change the contents of a header by defining macros to change the meaning of declarations in a header (§15.2.3). Any program or implementation that plays such games does not conform to the standard, and programs that rely on such tricks are not portable.

Even if they work today, the next release of any part of an implementation may break them. Avoid such trickery.

For a standard-library facility to be used, its header must be included. Writing out the relevant declarations yourself is not a standards-conforming alternative. The reason is that some implementations optimize compilation based on standard header inclusion, and others provide optimized implementations of standard-library facilities triggered by the headers. In general, implementers use standard headers in ways programmers cannot predict and shouldn't have to know about.

A programmer can, however, specialize utility templates, such as `swap()` (§35.5.2), for non-standard-library, user-defined types.

## 30.3 Language Support

A small but essential part of the standard library is language support, that is, facilities that must be present for a program to run because language features depend on them.

# Library Supported Language Features

- `<new>`: `new` and `delete` (§11.2)
- `<typeinfo>`: `typeid()` and `type_info` (§22.5)
- `<iterator>`: Range-for (§30.3.2)
- `<initializer_list>`: `initializer_list` (§30.3.1)

## 30.3.1 `initializer_list` Support

A `{}`-list is converted into an object of type `std::initializer_list<X>` according to the rules described in §11.3. In `<initializer_list>`, we find `initializer_list`:

```cpp
template<typename T>
class initializer_list {
// §iso.18.9
public:
    using value_type = T;
    using reference = const T&;
    // note const: initializer_list elements are immutable
    using const_reference = const T&;
    using size_type = size_t;
    using iterator = const T*;
    using const_iterator = const T*;
    initializer_list() noexcept;
    size_t size() const noexcept;
    // number of elements
    const T* begin() const noexcept; // first element
    const T* end() const noexcept;
    // one-past-last element
};

template<typename T>
const T* begin(initializer_list<T> lst) noexcept { return lst.begin(); }

template<typename T>
const T* end(initializer_list<T> lst) noexcept { return lst.end(); }
```

Unfortunately, `initializer_list` does not offer a subscript operator. If you want to use `[]` rather than `*`, subscript a pointer:

```cpp
void f(initializer_list<int> lst)
{
    for(int i=0; i<lst.size(); ++i)
        cout << lst[i] << '\n';
    // error
    
    const int* p = lst.begin();
    for(int i=0; i<lst.size(); ++i)
        cout << p[i] << '\n';
    // OK
}
```

Naturally, an `initializer_list` can also be used by a range-for. For example:

```cpp
void f2(initializer_list<int> lst)
{
    for (auto x : lst)
        cout << x << '\n';
}
```

## 30.3.2 Range-for Support

A range-for statement is mapped to a `for`-statement using an iterator as described in §9.5.1.

In `<iterator>`, the standard library provides `std::begin()` and `std::end()` functions for built-in arrays and for every type that provides member `begin()` and `end()`; see §33.3.

All standard-library containers (e.g., `vector` and `unordered_map`) and strings support iteration using range-for; container adapters (such as `stack` and `priority_queue`) do not. The container headers, such as `<vector>`, include `<initializer_list>`, so the user rarely has to do so directly.

## 30.4 Error Handling

The standard library consists of components developed over a period of almost 40 years. Thus, their style and approaches to error handling are not consistent:

- C-style libraries consist of functions, many of which set `errno` to indicate that an error happened; see §13.1.2 and §40.3.
- Many algorithms operating on a sequence of elements return an iterator to the one-past-the-last element to indicate “not found” or “failure”; see §33.1.1.
- The I/O streams library relies on a state in each stream to reflect errors and may (if the user requests it) throw exceptions to indicate errors; see §38.3.
- Some standard-library components, such as **vector**, **string**, and **bitset**, throw exceptions to indicate errors.
- The standard library is designed so that all facilities obey “the basic guarantee” (§13.2); that is, even if an exception is thrown, no resource (such as memory) is leaked and no invariant for a standard-library class is broken.

### 30.4.1 Exceptions

Some standard-library facilities report errors by throwing exceptions:

# Standard-Library Exceptions

| Component | Exception Thrown |
| :--- | :--- |
| **bitset** | Throws `invalid_argument`, `out_of_range`, `overflow_error` |
| **iostream** | Throws `ios_base::failure` if exceptions are enabled |
| **regex** | Throws `regex_error` |
