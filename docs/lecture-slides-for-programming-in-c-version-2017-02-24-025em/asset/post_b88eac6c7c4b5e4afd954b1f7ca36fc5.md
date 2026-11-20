
- Returning an rvalue reference to an rvalue reference parameter can potentially lead to very subtle bugs.

- Example:

```cpp
std::string&& join(std::string&& s, const char* p) {
    return std::move(s.append("", "").append(p));
}

std::string getMessage() { return "Hello"; }

void func() {
    const std::string& r = join(getMessage(), " World");
    // lifetime of temporary returned by getMessage
    // not extended to lifetime of r since not
    // directly bound to r
    // r now refers to destroyed temporary
}
```

- Fix:

```cpp
std::string join(std::string&& s, const char* p) {
    return std::move(s.append("", "").append(p));
}
```

- Returning by rvalue reference should probably be avoided, except in very special circumstances (such as `std::forward` and `std::move`).

- Never provide explicit template arguments to `std::make_pair`.
- Let `x` and `y` be objects of type `X` and `Y`, respectively.
- What is wrong with the following code?
  `std::make_pair<X, Y>(x, y)`

- `make_pair` declared as:
  ```cpp
  template <class T1, class T2>
  pair<V1, V2> make_pair(T1&& x, T2&& y);
  ```

  where `V1` and `V2` are (except in special case) `std::decay_t<T1>` and `std::decay_t<T2>`, respectively

- If, for example, `X` and `Y` are `int`, then `make_pair` has two rvalue reference parameters which cannot bind to the lvalues `x` and `y`.

- Use `make_pair(x, y)` or sometimes `pair<X, Y>(x, y)`.

- when creating `std::shared_ptr` objects, prefer to use `std::make_shared` (as opposed to explicit use of `new` with `shared_ptr`)
- more efficient
- control block and owned object can be allocated together
- one memory allocation instead of two; better cache efficiency
- better exception safety (avoid resource leaks)

## Be Careful When Mixing Signed and Unsigned Types

```cpp
#include <cassert>

int main() {
    short ss = -1;
    int si = -1;
    long sl = -1;
    long long sll = -1;
    unsigned short us = 0;
    unsigned int ui = 0;
    unsigned long ul = 0;
    unsigned long long ull = 0;

    // comparison between signed and unsigned types
    assert(ss < ui); // FAILS: ss becomes UINT_MAX
    // comparison between signed and unsigned types
    assert(si < ui); // FAILS: si becomes UINT_MAX
    // comparison between signed and unsigned types
    assert(sl < ul); // FAILS: sl becomes ULONG_MAX
    // comparison between signed and unsigned types
    assert(sll < ull); // FAILS: sll becomes ULONGLONG_MAX
}
```

- be aware of rules for promotions and conversions involving integral types
- if these rules not considered, code may not behave in manner expected

## Section 4.3

### Idioms

### Proxy Classes

- proxy class provides modified interface to another class

### Proxy Class Example

```cpp
#include <iostream>
#include <utility>

class BoolVector;

class Proxy {
public:
    Proxy() = default;
    Proxy& operator=(const Proxy&) = default;
    operator bool() const;
    void operator=(bool b);

private:
    friend class BoolVector;
    Proxy(const Proxy&) = default;
    Proxy(BoolVector* v, int i) : v_(v), i_(i) {}
    BoolVector* v_;
    int i_;
};

class BoolVector {
public:
    BoolVector(int n) : n_(n), d_(new unsigned char[(n + 7) / 8]) {
        std::fill_n(d_, (n + 7) / 8, 0);
    }
    ~BoolVector() { delete [] d_; }
    int size() const { return n_; }
    bool operator[](int i) const { return getElem(i); }
    Proxy operator[](int i) { return Proxy(this, i); }

private:
    friend class Proxy;
    bool getElem(int i) const { return (d_[i / 8] >> (i % 8)) & 1; }
    void setElem(int i, bool b) {
        (d_[i / 8] &= ~(1 << (i % 8))) |= (b << (i % 8));
    }

    int n_;
    unsigned char* d_;
};

inline void Proxy::operator=(bool b) { v_->setElem(i_, b); }
inline Proxy::operator bool() const { return v_->getElem(i_); }
```

```cpp
#include "proxy_class_example_1.hpp"

int main() {
    BoolVector v(16);
    for (int i = 0; i < v.size(); ++i) {
        v[i] = (i & 1);
    }
    for (int i = 0; i < v.size(); ++i) {
        std::cout << v[i];
    }
    std::cout << '\n';
    const BoolVector& cv = v;
    for (int i = 0; i < cv.size(); ++i) {
        std::cout << cv[i];
    }
    std::cout << '\n';
}
```

## Section 4.4

### C Compatibility

- Although C++ attempted to maintain compatibility with C where possible, there are numerous incompatibilities between the languages.
- Unfortunately, as C++ and C continue to evolve, the number of incompatibilities between these languages continue to grow.
- In practice, many C programs are valid C++ programs and can therefore be compiled with a C++ compiler.
- Some C programs, however, may require a significant number of changes to be valid C++.
- A few examples of incompatibilities between C++ and C are given in what follows.

```cpp
#include <stdio.h>
#include <unistd.h>

/* Delete a file. */
int delete(const char* filename) { /* note function name */
    return unlink(filename);
}

int main(int argc, char** argv) {
    if (argc >= 2) {
        if (delete(argv[1])) {
            printf("cannot delete file\n");
            return 1;
        }
    }
    return 0;
}
```

- C++ introduces many new keywords.
- Some C programs might use some of these keywords as identifiers (e.g., new, delete).

```cpp
1 #include <stdio.h>
2
3 int plusOne(); /* no arguments specified */
4
5 int main(int argc, char** argv) {
6     printf("%d\n", plusOne(0));
7     return 0;
8 }
9
10 int plusOne(int i) {
11     return i + 1;
12 }
```

- In C, a function declaration without arguments implies that the arguments are unspecified.
- In C++, a function declaration without arguments implies that the function takes no arguments.

```c
#include <stdio.h>
myfunc() { /* implicit return type */
   return 3;
}
int main(int argc, char **argv) {
   int i;
   i = myfunc();
   printf("%d\n", i);
   return 0;
}
```

- In C, if the return type of a function is not specified, it is treated as **int**.
- In C++, the return type of a function must always be explicitly specified.

```cpp
1 int main(int argc, char** argv) {
2     int i;
3     int* ip;
4     void* vp;
5     ip = &i;
6     vp = ip;
7     ip = vp; /* problematic */
8     return 0;
9 }
```

C provides an implicit conversion from **void*** to any pointer type, while C++ does not.

```cpp
1 struct outer {
2     struct inner {
3         int i;
4     };
5     int j;
6 };
7
8 struct inner a = {1}; /* inner vs. outer::inner */
9
10 int main(int argc, char** argv) {
11     return 0;
12 }
```

- C and C++ both allow nested struct types, but the scoping rules differ.

## Part 5

## Libraries

## Section 5.1

### Boost Libraries

### Section 5.1.1

### Introduction

- Boost libraries are collection of free peer-reviewed portable C++ source libraries
- license encourages both commercial and non-commercial use
- often Boost libraries are later adopted by C++ standard
- web site: http://www.boost.org

### Containers and Data Structures

| Library | Description |
|---|---|
| Bimap | bidirectional maps (i.e., associative containers in which both types stored in map can be used as key) |
| Container | standard library containers and extensions |
| Heap | priority queue data structures |
| Intrusive | intrusive containers and algorithms |
| Multi-Array | generic N-dimensional array |
| Multi-Index | containers that maintain one or more indices with different sorting and access semantics |

### Iterators

| Library | Description |
|---|---|
| Iterator | concepts that extend C++ standard iterator requirements and components for building iterators based on these concepts; includes several iterator adaptors |

### Math and Numerics

| Library | Description |
|---|---|
| Interval | interval arithmetic |
| Math | various numeric types and math functions |
| Multiprecision | extended precision arithmetic types for floating-point, integer, and rational arithmetic |
| Rational | rational number class |

### String and Text Processing

| Library | Description |
|---|---|
| Lexical Cast | general literal text conversions, such as converting `int` to `std::string` or vice versa |
| Tokenizer | break a string or other character sequence into a series of tokens |
