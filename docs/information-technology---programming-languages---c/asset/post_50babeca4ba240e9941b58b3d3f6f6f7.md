
template<class E> exception_ptr make_exception_ptr(E e) noexcept;

11 Effects: Creates an exception_ptr object that refers to a copy of e, as if try { throw e; } catch(...) { return current_exception(); }

12 [Note: This function is provided for convenience and efficiency reasons. — end note]

### 18.8.6 nested_exception

```
namespace std {
class nested_exception {
public:
nested_exception() noexcept;
nested_exception(const nested_exception&) noexcept = default;
nested_exception& operator=(const nested_exception&) noexcept = default;
virtual ~nested_exception() = default;
// access functions
[[noreturn]] void rethrow_nested() const;
exception_ptr nested_ptr() const noexcept;
};
[[noreturn]] template<class T> void throw_with_nested(T&& t);
template <class E> void rethrow_if_nested(const E& e);
}
```

1 The class nested_exception is designed for use as a mixin through multiple inheritance. It captures the currently handled exception and stores it for later use.

2 [Note: nested_exception has a virtual destructor to make it a polymorphic class. Its presence can be tested for with dynamic_cast. — end note]

```
nested_exception() noexcept;
```

3 Effects: The constructor calls current_exception() and stores the returned value.

```
[[noreturn]] void rethrow_nested() const;
```

4 Effects: If nested_ptr() returns a null pointer, the function calls terminate(). Otherwise, it throws the stored exception captured by *this.

```
exception_ptr nested_ptr() const noexcept;
```

5 Returns: The stored exception captured by this nested_exception object.

```
[[noreturn]] template <class T> void throw_with_nested(T&& t);
```

Let U be remove_reference<T>::type.

6 Requires: U shall be CopyConstructible.

7 Throws: if U is a non-union class type not derived from nested_exception, an exception of unspecified type that is publicly derived from both U and nested_exception and constructed from std::forward<T>(t), otherwise std::forward<T>(t).

```
template <class E> void rethrow_if_nested(const E& e);
```

8 Effects: If the dynamic type of e is publicly and unambiguously derived from nested_exception, calls dynamic_cast<const nested_exception&>(e).rethrow_nested().

## 18.9 Initializer lists [support.initlist]

The header <initializer_list> defines one type.

```
Header <initializer_list> synopsis
namespace std {
template<class E> class initializer_list {
public:
    typedef E value_type;
    typedef const E& reference;
    typedef const E& const_reference;
    typedef size_t size_type;

    typedef const E* iterator;
    typedef const E* const_iterator;

    initializer_list() noexcept;

    size_t size() const noexcept; // number of elements
    const E* begin() const noexcept; // first element
    const E* end() const noexcept; // one past the last element
};

// 18.9.3 initializer list range access
template<class E> const E* begin(initializer_list<E> il) noexcept;
template<class E> const E* end(initializer_list<E> il) noexcept;
}
```

2 An object of type initializer_list<E> provides access to an array of objects of type E. [Note: A pair of pointers or a pointer plus a length would be obvious representations for initializer_list. initializer_list is used to implement initializer lists as specified in 8.5.4. Copying an initializer list does not copy the underlying elements. — end note]

### 18.9.1 Initializer list constructors [support.initlist.cons]

```
initializer_list() noexcept;
```

- 1 Effects: constructs an empty initializer_list object.
- 2 Postcondition: size() == 0

### 18.9.2 Initializer list access [support.initlist.access]

```
const E* begin() const noexcept;
```

- 1 Returns: A pointer to the beginning of the array. If size() == 0 the values of begin() and end() are unspecified but they shall be identical.

```
const E* end() const noexcept;
```

Returns: begin() + size()

```
size_t size() const noexcept;
```

Returns: The number of elements in the array.

Complexity: constant time.

### 18.9.3 Initializer list range access

```
template<class E> const E* begin(initializer_list<E> il) noexcept;
```

Returns: il.begin().

```
template<class E> const E* end(initializer_list<E> il) noexcept;
```

Returns: il.end().

## 18.10 Other runtime support

- 1. Headers <csetjmp> (nonlocal jumps), <csignal> (signal handling), <cstdalign> (alignment), <cstdarg> (variable arguments), <cstdbool> (__bool_true_false_are_defined). <cstdlib> (runtime environment getenv(), system()), and <ctime> (system clock clock(), time()) provide further compatibility with C code.
- 2. The contents of these headers are the same as the Standard C library headers <setjmp.h>, <signal.h>, <cstdalign.h>, <cstdarg.h>, <cstdbool.h>, <cstdlib.h>, and <ctime.h>, respectively, with the following changes:
- 3. The restrictions that ISO C places on the second parameter to the va_start() macro in header <cstdarg.h> are different in this International Standard. The parameter parmN is the identifier of the rightmost parameter in the variable parameter list of the function definition (the one just before the ...).227 If the parameter parmN is declared with a function, array, or reference type, or with a type that is not compatible with the type that results when passing an argument for which there is no parameter, the behavior is undefined.
  - See also: ISO C 4.8.1.1.
- 4. The function signature longjmp(jmp_buf jbuf, int val) has more restricted behavior in this International Standard. A setjmp/longjmp call pair has undefined behavior if replacing the setjmp and longjmp by catch and throw would invoke any non-trivial destructors for any automatic objects.
  - See also: ISO C 7.10.4, 7.8, 7.6, 7.12.
- 5. Calls to the function getenv shall not introduce a data race (17.6.5.9) provided that nothing modifies the environment. [Note: Calls to the POSIX functions setenv and putenv modify the environment. — end note]
- 6. A call to the setlocale function may introduce a data race with other calls to the setlocale function or with calls to functions that are affected by the current C locale. The implementation shall behave as if no library function other than locale::global() calls the setlocale function.
- 7. The header <cstdalign> and the header <stdalign.h> shall not define a macro named alignas.
- 8. The header <cstdbool> and the header <stdbool.h> shall not define macros named bool, true, or false.

227) Note that va_start is required to work as specified even if unary operator& is overloaded for the type of parmN.

The common subset of the C and C++ languages consists of all declarations, definitions, and expressions that may appear in a well formed C++ program and also in a conforming C program. A POF ("plain old function") is a function that uses only features from this common subset, and that does not directly or indirectly use any function that is not a POF, except that it may use functions defined in Clause 29 that are not member functions. All signal handlers shall have C linkage. A POF that could be used as a signal handler in a conforming C program does not produce undefined behavior when used as a signal handler in a C++ program. The behavior of any other function used as a signal handler in a C++ program is implementation-defined.228

## Table 34 — Header <csetjmp> synopsis

| Type | Name(s) |
|---|---|
| Macro: | setjmp |
| Type: | jmp_buf |
| Function: | longjmp |

## Table 35 — Header <csignal> synopsis

| Type | Name(s) |
|---|---|
| Macros: | SIGABRT SIGILL SIGSEGV SIG_DFL SIG_IGN SIGFPE SIGINT SIGTERM SIG_ERR |
| Type: | sig_atomic_t |
| Functions: | raise signal |

## Table 36 — Header <cstdalign> synopsis

| Type | Name(s) |
|---|---|
| Macro: | __alignas_is_defined |

## Table 37 — Header <cstdarg> synopsis

| Type | Name(s) |
|---|---|
| Macros: | va_arg va_end va_start |
| Macros: | va_copy |
| Type: | va_list |

## Table 38 — Header <cstdbool> synopsis

| Type | Name(s) |
|---|---|
| Macro: | __bool_true_false_are_defined |

## Table 39 — Header <cstdlib> synopsis

| Type | Name(s) |
|---|---|
| Functions: | getenv system |

228 In particular, a signal handler using exception handling is very likely to have problems. Also, invoking std::exit may cause destruction of objects, including those of the standard library implementation, which, in general, yields undefined behavior in a signal handler (see 1.9).
