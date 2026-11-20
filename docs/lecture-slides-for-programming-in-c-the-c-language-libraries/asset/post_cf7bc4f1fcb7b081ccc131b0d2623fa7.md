
```cpp
#include <new>
#include <vector>
#include <cassert>
#include <utility>

void func_1() {
    int buffer;
    int* ip = new (static_cast<void*>(&buffer)) int(42);
    assert(ip == &buffer && buffer == 42);
}

void func_2() {
    alignas(int) char buffer[sizeof(int)];
    int* ip = new (static_cast<void*>(buffer)) int(42);
    assert(static_cast<void*>(ip) == buffer && *ip == 42);
}

template <class T, class... Args>
T* construct_at(void* ptr, Args&&... args) {
    return ::new (ptr) T(std::forward<Args>(args)...);
}

void func_3() {
    alignas(std::vector<int>) char buffer[sizeof(std::vector<int>)];
    std::vector<int>* vp = construct_at<std::vector<int>>(buffer, 1000, 42);
    assert(static_cast<void*>(vp) == buffer && vp->size() == 1000 &&
           (*vp)[0] == 42);
    // ... (destroy vector)
}
```

## Direct Destructor Invocation

- can directly invoke destructor of class object
- only very special circumstances necessitate direct invocation of destructor
- used in situations where deallocation must be performed separately from destruction (in which case delete expression cannot be used as it performs both destruction and deallocation together)
- typical use case is for implementing container classes where destruction of object stored in container and deallocation of memory occupied by that object done at different points in time
- given pointer p to class object of type T, can directly invoke destructor through pointer using syntax:

```
p->~T()
```

- example:

```
alignas(std::vector<int>) char buf[
    sizeof(std::vector<int>)];
std::vector<int>* vp = new (static_cast<void*>(buf))
    std::vector<int>(1024);
vp->~vector();
```

## Section 3.1.2

## More on Memory Management

- for memory management purposes, often necessary to obtain address of object
- if class overloads address-of operator, obtaining address of object becomes more difficult
- for convenience, standard library provides std::addressof function template for querying address of object, which yields correct result even if class overloads address-of operator
- declaration:

```
template <class T>
constexpr T* addressof(T& arg) noexcept;

template <class T>
const T* addressof(const T&&) = delete;
```

- addressof function should be used any time address of object is required whose class may have overloaded address-of operator
- example:

```
template <class T> foo(const T& x) {
const T* p = std::addressof(x);
// ...
}
```

```cpp
#include <iostream>
#include <cassert>
#include <memory>

// class that overloads address-of operator
class Foo {
public:
    Foo(int i) : i_(i) {}
    const Foo* operator&() const {return nullptr;}
    Foo* operator&() {return nullptr;}
    int get() const {return i_;}
    // ...
private:
    int i_;
};

int main() {
    Foo f(42);
    assert(&f == nullptr);
    assert(std::addressof(f) != nullptr &&
    std::addressof(f)->get() == 42);
    std::cout << std::addressof(f) << '\n';
}
```

- often need can arise for buffer of particular size and alignment
- for convenience, standard library provides `std::aligned_storage` class template for specifying such buffers
- declaration:

```
template <std::size_t Size, std::size_t Align = __default_alignment> struct aligned_storage;
```

- Size is size of storage buffer in bytes
- Align is alignment of storage buffer (which has implementation-dependent default)
- for additional convenience, `std::aligned_storage_t` alias template also provided
- declaration:

```
template <std::size_t Size, std::size_t Align = __default_alignment> using aligned_storage_t = typename aligned_storage<Size, Align>::type;
```

- example:

```
std::aligned_storage_t<sizeof(std::string), alignof(std::string)> buffer;
```

## Optional Value Example

- consider container class called `optval` that can hold optional value
- class templated on type `T` of optional value
- container object in one of two states:
    - holding value of type `T`
    - not holding any value
- can query if container is holding value, and if so, access held value
- somewhat similar in spirit to `std::optional`
- want to store object of type `T` *in optval object itself*
- no memory allocation required
- example demonstrates use of placement new (to construct object at particular place in memory) and direct invocation of destructor

```cpp
#include <new>
#include <type_traits>

template <class T> class optval {
public:
    optval() : valid_(false) {}
    ~optval() { clear(); }
    optval(const optval&) = delete; // for simplicity
    optval& operator=(const optval&) = delete; // for simplicity
    bool has_value() const noexcept { return valid_; }
    const T& get() const { return reinterpret_cast<const T&>(storage_); }
    void clear() noexcept {
        if (valid_) {
            reinterpret_cast<T*>(&storage_)->~T();
            valid_ = false;
        }
    }
    void set(const T& value) {
        clear();
        ::new (static_cast<void*>(&storage_)) T(value);
        valid_ = true;
    }
private:
    bool valid_; // is value valid?
    std::aligned_storage_t<sizeof(T), alignof(T)> storage_;
    // storage for value
    // or alternatively: alignas(T) char storage_[sizeof(T)];
};
```

```cpp
#include <cassert>
#include <string>
#include <iostream>
#include "optional_l_util.hpp"

int main() {
    optval<std::string> s;
    assert(!s.has_value());
    s.set("Hello, World");
    assert(s.has_value());
    std::cout << s.get() << '\n';
    s.clear();
    assert(!s.has_value());
}
```

## Handling Uninitialized Storage

- sometimes need may arise to work with uninitialized storage
- may want to construct objects in uninitialized storage (by using placement new to invoke constructor) and later destroy objects
- may want to move or copy objects into uninitialized storage (by using placement new to invoke move or copy constructor)
- code required to perform above operations is not very long, but must be written with some care to ensure that exceptions handled correctly
- standard library provides functions that perform these operations for convenience
- these functions useful for code that manages memory without using standard-compliant allocators

## Operations on Uninitialized Memory

| Name | Description |
| --- | --- |
| `uninitialized_copy` | copy range of objects to uninitialized area of memory |
| `uninitialized_copy_n` | copy number of objects to uninitialized area of memory |
| `uninitialized_fill` | copy object to uninitialized area of memory, defined by range |
| `uninitialized_fill_n` | copy object to uninitialized area of memory, defined by start and count |
| `uninitialized_move` | move range of objects to uninitialized area of memory |
| `uninitialized_move_n` | move number of objects to uninitialized area of memory |
| `uninitialized_default_construct` | construct objects by default initialization in uninitialized area of memory defined by range |
| `uninitialized_default_construct_n` | construct objects by default initialization in uninitialized area of memory defined by start and count |
| `uninitialized_value_construct` | construct objects by value initialization in uninitialized area of memory defined by range |
| `uninitialized_value_construct_n` | construct objects by value initialization in uninitialized area of memory defined by start and count |
| `destroy_at` | destroy object at given address |
| `destroy` | destroy range of objects |
| `destroy_n` | destroy number of objects in range |

```cpp
template<class InputIter, class ForwardIter>
ForwardIter uninitialized_copy(InputIter first, InputIter last,
                               ForwardIter result) {
    using Value = typename std::iterator_traits<ForwardIter>::value_type;
    ForwardIter current = result;
    try {
        for (; first != last; ++first, (void) ++current) {
            ::new (static_cast<void*>(std::addressof(*current))) Value(*first);
        }
    } catch (...) {
        for (; result != current; ++result) {
            result->~Value();
        }
        throw;
    }
    return current;
}
```

```cpp
template <class ForwardIter>
void destroy(ForwardIter first, ForwardIter last) {
    for (; first != last; ++first) {
        std::destroy_at(std::addressof(*first));
    }
}
```

```cpp
template <class T>
void destroy_at(T* p) { p->~T(); }
```
