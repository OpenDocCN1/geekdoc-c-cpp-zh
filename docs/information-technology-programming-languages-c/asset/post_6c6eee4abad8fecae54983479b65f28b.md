
the current exception object throws an exception, the function returns an `exception_ptr` object that refers to the thrown exception or, if this is not possible, to an instance of `bad_exception`. [Note: The copy constructor of the thrown exception may also fail, so the implementation is allowed to substitute a `bad_exception` object to avoid infinite recursion. — end note]

```cpp
[[noreturn]] void rethrow_exception(exception_ptr p);
```

- 9 Requires: p shall not be a null pointer.
- 10 Throws: The exception object to which p refers.

```cpp
template<class E> exception_ptr make_exception_ptr(E e) noexcept;
```

- 11 Effects: Creates an `exception_ptr` object that refers to a copy of `e`, as if:
  ```cpp
  try {
    throw e;
  } catch(...) {
    return current_exception();
  }
  ```
- 12 [Note: This function is provided for convenience and efficiency reasons. — end note]

## 21.8.7 nested_exception [except.nested]

```cpp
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

template<class T> [[noreturn]] void throw_with_nested(T&& t);
template<class E> void rethrow_if_nested(const E& e);
}
```

- 1 The class `nested_exception` is designed for use as a mixin through multiple inheritance. It captures the currently handled exception and stores it for later use.
- 2 [Note: `nested_exception` has a virtual destructor to make it a polymorphic class. Its presence can be tested for with `dynamic_cast`. — end note]

```cpp
nested_exception() noexcept;
```

- 3 Effects: The constructor calls `current_exception()` and stores the returned value.
- 4 Effects: If `nested_ptr()` returns a null pointer, the function calls `std::terminate()`. Otherwise, it throws the stored exception captured by `*this`.

```cpp
exception_ptr nested_ptr() const noexcept;
```

- 5 Returns: The stored exception captured by this `nested_exception` object.

```cpp
template <class T> [[noreturn]] void throw_with_nested(T&& t);
```

- 6 Let U be decay_t<T>.
- 7 Requires: U shall be CopyConstructible.
- 8 Throws: If is_class_v<U> && !is_final_v<U> && !is_base_of_v<nested_exception, U> is true, an exception of unspecified type that is publicly derived from both U and nested_exception and constructed from std::forward<T>(t), otherwise std::forward<T>(t).

```cpp
template <class E> void rethrow_if_nested(const E& e);
```

- 9 Effects: If E is not a polymorphic class type, or if nested_exception is an inaccessible or ambiguous base class of E, there is no effect. Otherwise, performs:
  ```cpp
  if (auto p = dynamic_cast<const nested_exception*>(addressof(e)))
    p->rethrow_nested();
  ```

## 21.9 Initializer lists [support.initlist]

1 The header <initializer_list> defines a class template and several support functions related to list-initialization (see 11.6.4). All functions specified in this subclause are signal-safe (21.10.4).

### 21.9.1 Header <initializer_list> synopsis [initializer_list.syn]

```cpp
namespace std {
template<class E> class initializer_list {
public:
using value_type = E;
using reference = const E&;
using const_reference = const E&;
using size_type = size_t;
using iterator = const E*;
using const_iterator = const E*;
constexpr initializer_list() noexcept;
constexpr size_t size() const noexcept; // number of elements
constexpr const E* begin() const noexcept; // first element
constexpr const E* end() const noexcept; // one past the last element
};
// 21.9.4, initializer list range access
template<class E> constexpr const E* begin(initializer_list<E> il) noexcept;
template<class E> constexpr const E* end(initializer_list<E> il) noexcept;
}
```

- 1 An object of type initializer_list<E> provides access to an array of objects of type E. [Note: A pair of pointers or a pointer plus a length would be obvious representations for initializer_list. initializer_list is used to implement initializer lists as specified in 11.6.4. Copying an initializer list does not copy the underlying elements. —end note]
- 2 If an explicit specialization or partial specialization of initializer_list is declared, the program is ill-formed.

### 21.9.2 Initializer list constructors

```cpp
constexpr initializer_list() noexcept;
```

- 1 Effects: Constructs an empty initializer_list object.
- 2 Postconditions: size() == 0.

### 21.9.3 Initializer list access

```cpp
constexpr const E* begin() const noexcept;
```

- 1 Returns: A pointer to the beginning of the array. If size() == 0 the values of begin() and end() are unspecified but they shall be identical.

```cpp
constexpr const E* end() const noexcept;
```

- 2 Returns: begin() + size().

```cpp
constexpr size_t size() const noexcept;
```

- 3 Returns: The number of elements in the array.
- 4 Complexity: Constant time.

### 21.9.4 Initializer list range access

```cpp
template<class E> constexpr const E* begin(initializer_list<E> il) noexcept;
```

- 1 Returns: il.begin().

```cpp
template<class E> constexpr const E* end(initializer_list<E> il) noexcept;
```

- 2 Returns: il.end().

## 21.10 Other runtime support

- 1 Headers <csetjmp> (nonlocal jumps), <csignal> (signal handling), <cstdarg> (variable arguments), and <cstdint> (runtime environment getenv, system), provide further compatibility with C code.

- 2 Calls to the function getenv (21.22) shall not introduce a data race (20.5.5.9) provided that nothing modifies the environment. [Note: Calls to the POSIX functions setenv and putenv modify the environment. — end note]

- 3 A call to the setlocale function (25.5) may introduce a data race with other calls to the setlocale function or calls to functions that are affected by the current C locale. The implementation shall behave as if no library function other than locale::global calls the setlocale function.

### 21.10.1 Header <cstdarg> synopsis

```cpp
namespace std {
using va_list = see below;
}
```

```
#define va_arg(V, P) see below
#define va_copy(VDST, VSRC) see below
#define va_end(VA) see below
#define va_start(V, P) see below
```

- 1 The contents of the header <cstdarg> are the same as the C standard library header <stdarg.h>, with the following changes: The restrictions that ISO C places on the second parameter to the va_start macro in header <stdarg.h> are different in this document. The parameter parmN is the rightmost parameter in the variable parameter list of the function definition (the one just before the ...).219 If the parameter parmN is a pack expansion (17.5.3) or an entity resulting from a lambda capture (8.1.5), the program is ill-formed, no diagnostic required. If the parameter parmN is of a reference type, or of a type that is not compatible with the type that results when passing an argument for which there is no parameter, the behavior is undefined.

SEE ALSO: ISO C 7.16.11

### 21.10.2 Header <csetjmp> synopsis [csetjmp.syn]

```cpp
namespace std {
    using jmp_buf = see below;
    [[noreturn]] void longjmp(jmp_buf env, int val);
}
```

```
#define setjmp(env) see below
```

- 1 The contents of the header <csetjmp> are the same as the C standard library header <setjmp.h>.
- 2 The function signature longjmp(jmp_buf jbuf, int val) has more restricted behavior in this document. A setjmp/longjmp call pair has undefined behavior if replacing the setjmp and longjmp by catch and throw would invoke any non-trivial destructors for any automatic objects.

See also: ISO C 7.13

### 21.10.3 Header <csignal> synopsis [csignal.syn]

```cpp
namespace std {
    using sig_atomic_t = see below;

// 21.10.4, signal handlers
extern "C" using signal-handler = void(int); // exposition only
signal-handler* signal(int sig, signal-handler* func);
int raise(int sig);
}
```

```
#define SIG_DFL see below
#define SIG_ERR see below
#define SIG_IGN see below
#define SIGABRT see below
#define SIGFPE see below
#define SIGILL see below
#define SIGINT see below
#define SIGSEGV see below
#define SIGTERM see below
```

- 1 The contents of the header <csignal> are the same as the C standard library header <signal.h>.

### 21.10.4 Signal handlers [support.signal]

- 1 A call to the function signal synchronizes with any resulting invocation of the signal handler so installed.
- 2 A plain lock-free atomic operation is an invocation of a function f from Clause 32, such that:
  - (2.1) — f is the function atomic_is_lock_free(), or
  - (2.2) — f is the member function is_lock_free(), or
  - (2.3) — f is a non-static member function invoked on an object A, such that A.is_lock_free() yields true, or
  - (2.4) — f is a non-member function, and for every pointer-to-atomic argument A passed to f, atomic_is_-

219) Note that va_start is required to work as specified even if unary operator& is overloaded for the type of parmN.
