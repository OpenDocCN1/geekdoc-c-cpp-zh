
## Prefer Use of std::make_shared

- when creating `std::shared_ptr` objects, prefer to use `std::make_shared` (as opposed to explicit use of **new** with `shared_ptr`)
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

### C++ Compatibility

- many changes have been made to C++ language and standard library during evolution of C++ from C++98 to present
- some changes resulted in incompatibilities between different versions of C++ standard
- subsequent slides list some reference material that discusses how C++ standard changed from one version to next
- knowing such changes helps to understand incompatibilities between different versions

- 1. Leor Zolman, An Overview of C++11/14, CppCon, Bellevue, WA, USA, Sept 8, 2014. (This talk is in two parts.) Available online at https://youtu.be/Gycxew-hztI and https://youtu.be/pBI0tS2yfjw.
- 2. Alisdair Meredith, A Quick Tour of C++14, CppCon, Bellevue, WA, USA, Sept. 11, 2014. Available online at https://youtu.be/fBU1R7jp_TE.
- 3. Alisdair Meredith, C++17 in Breadth, CppCon, Bellevue, WA, USA, Sept. 19, 2016. (This talk is in two parts.) Available online at https://youtu.be/22jIHfvelZk and https://youtu.be/-rIxnNJM4k.
- 4. Nicolai Josuttis, C++17: The Language Features, Norwegian Developers Conference, London, UK, Jan. 16–20 2017. Available online at https://youtu.be/pEzV32yRu4U.
- 5. Nicolai Josuttis, C++17: The Library Features, Norwegian Developers Conference, London, UK, Jan. 16–20 2017. Available online at https://youtu.be/ELwTKHiKZS4.
- 6. Bryce Lelbach, C++17 Features, C++Now, Aspen, CO, USA, May 16, 2017. Available online at https://youtu.be/LvwXJjRQfHk.

## Section 4.5

### C Compatibility

- Although C++ attempted to maintain compatibility with C where possible, there are numerous incompatibilities between the languages.
- Unfortunately, as C++ and C continue to evolve, the number of incompatibilities between these languages continue to grow.
- In practice, many C programs are valid C++ programs and can therefore be compiled with a C++ compiler.
- Some C programs, however, may require a significant number of changes to be valid C++.
- A few examples of incompatibilities between C++ and C are given in what follows.

## Conflicts with New Keywords

```c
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

### Function Declarations Without Arguments

```c
#include <stdio.h>
int plusOne(); /* no arguments specified */
int main(int argc, char** argv) {
    printf("%d\n", plusOne(0));
    return 0;
}
int plusOne(int i) {
    return i + 1;
}
```

- In C, a function declaration without arguments implies that the arguments are unspecified.
- In C++, a function declaration without arguments implies that the function takes no arguments.

### Implicit Return Type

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

```c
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

- C provides an implicit conversion from **void*** to any pointer type, while C++ does not.

```c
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

- C and C++ both allow nested **struct** types, but the scoping rules differ.

## Part 5

### Libraries

## Section 5.1

### Boost Libraries

## Section 5.1.1

### Introduction

- Boost libraries are a collection of free peer-reviewed portable C++ source libraries
- license encourages both commercial and non-commercial use
- often Boost libraries later adopted by C++ standard
- web site: http://www.boost.org

| Library | Description |
| :--- | :--- |
| Bimap | bidirectional maps (i.e., associative containers in which both types stored in map can be used as key) |
| Container | standard library containers and extensions |
| Heap | priority queue data structures |
| Intrusive | intrusive containers and algorithms |
| Multi-Array | generic N-dimensional array |
| Multi-Index | containers that maintain one or more indices with different sorting and access semantics |

| Library | Description |
| :--- | :--- |
| Iterator | concepts that extend C++ standard iterator requirements and components for building iterators based on these concepts; includes several iterator adaptors |
