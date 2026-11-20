
## ADL Example

```
#include <iostream>
#include <string>

using namespace std::string_literals;

namespace N {
  struct C {};
  void f(int) {std::cout << "N::f\n";}
  void g(C x) {std::cout << "N::g\n";}
  void h(const std::string& x) {std::cout << "N::h\n";}
  namespace M {
    void f(int x) {std::cout << "N::M::f\n";}
    // hides N::f
    void g(int x) {std::cout << "N::M::g\n";}
    // hides N::g
    void h() {std::cout << "N::M::h\n";} // hides N::h
    void u() {
      N::C c;
      f(42); // calls N::M::f (ADL looks nowhere)
      g(c); // calls N::g via ADL (ADL looks in N)
      h("hi"s); // ERROR: lookup finds N::M::h
    // (ADL does not look in N)
    }
  }
}

int main() {N::M::u();}
```

- Consider two objects x and y of class type T whose values are to be swapped.
- If the class T provides its own swap function for reasons of efficiency, one would normally want to use it.
- In the absence of such a function, one would normally want to fall back on the use of std::swap.
- The above behavior can be achieved using code like the following:

```
using std::swap;
swap(x, y);
```

- If the type T provides its own swap function, the name lookup on swap will yield this function through ADL.
- Otherwise, the name lookup will find std::swap.
- Thus, code like the above will result in a more efficient swap function being used if available, with the std::swap function used as a fallback.

## Part 3

## More C++

## Section 3.1

## Smart Pointers

## Section 3.1.1

## Introduction

### Memory Management, Ownership, and Raw Pointers

- responsibility of owner of chunk of dynamically-allocated memory to deallocate that memory when no longer needed
- so managing dynamically-allocated memory essentially reduces to problem of ownership management
- raw pointer does not have any ownership relationship with memory to which pointer refers
- consequently, raw pointer does not itself directly participate in memory management (e.g., deallocation)
- raw pointers often problematic in presence of exceptions, since such pointers do not know how to free their pointed-to memory
- raw pointers should only be used in situations where no ownership responsibility for pointees is needed (e.g., to simply observe object without managing its associated memory)

### Smart Pointers

- smart pointer is object that has interface similar to raw pointer (e.g., provides operations such as indirection/dereferencing and assignment) but offers some additional functionality
- smart pointers provide RAII mechanism for managing memory resource (i.e., pointed-to memory)
- unlike raw pointer, smart pointer owns its pointed-to memory
- consequently, smart pointer must provide mechanism for deallocating pointed-to memory when no longer needed
- some smart-pointer types allow only exclusive ownership, while others allow shared ownership
- destructor for smart pointer releases memory to which pointer refers if no longer needed (i.e., no other owners remain)
- smart pointers play crucial role in writing exception-safe code
- smart pointers should always be used (instead of raw pointers) when ownership of piece of memory needs to be tracked (e.g., so that it can be deallocated when no longer needed)

## Section 3.1.2

## The `std::unique_ptr` Class Template

- std::unique_ptr is smart pointer that retains exclusive ownership of object through pointer
- declaration:

```
template <class T, class Deleter = std::default_delete<T>>
class unique_ptr;
```

- T is type of object to be managed (i.e., owned object)
- Deleter is callable entity used to delete owned object
- also correctly handles array types via partial specialization (e.g., T could be array of char)
- owned object destroyed when unique_ptr object goes out of scope
- no two unique_ptr objects can own same object
- unique_ptr object is movable; move operation transfers ownership
- unique_ptr object is not copyable, as copying would create additional owners
- std::make_unique template function often used to create unique_ptr objects (for exception-safety reasons)

### The std::unique_ptr Template Class (Continued)

![](img/c86dde5803a22b036ed54d757bc4f205_521_0.png)

- reasonable implementation would have zero memory cost for deleter state in case of:
  - default deleter
  - deleter of functor/closure type with no state
- if no memory cost for deleter state, `unique_ptr` has same memory cost as raw pointer

### Construction, Destruction, and Assignment

| Member Name | Description |
| :--- | :--- |
| constructor | constructs new `unique_ptr` |
| destructor | destroys managed object (if any) |
| operator= | assigns `unique_ptr` |

### Modifiers

| Member Name | Description |
| :--- | :--- |
| release | returns pointer to managed object and releases ownership |
| reset | replaces managed object |
| swap | swaps managed objects |

### Observers

| Member Name | Description |
| :--- | :--- |
| get | returns pointer to managed object |
| get_deleter | returns deleter used for destruction of managed object |
| operator bool | check if there is associated managed object |

### Dereferencing/Subscribing

| Member Name | Description |
| --- | --- |
| `operator*` | dereferences pointer to managed object |
| `operator->` | dereferences pointer to managed object |
| `operator[]` | provides indexed access to managed array |

```
#include <memory>
#include <cassert>

void func() {
    auto p1(std::make_unique<int>(42));
    assert(*p1 == 42);

    // std::unique_ptr<int> p3(p1); // ERROR: not copyable
    // p3 = p1; // ERROR: not copyable

    std::unique_ptr<int> p2(std::move(p1)); // OK: movable
    // Transfers ownership from p1 to p2, invalidating p1.
    assert(p1.get() == nullptr && *p2 == 42);

    p1 = std::move(p2); // OK: movable
    // Transfers ownership from p2 to p1, invalidating p2.
    assert(p2.get() == nullptr && *p1 == 42);

    p1.reset();
    // Invalidates p1.
    assert(p1.get() == nullptr);
}
```

## Section 3.1.3

## The `std::shared_ptr` Class Template

- `std::shared_ptr` is *smart pointer* that retains *shared* ownership of object through pointer
- declaration:
  `template <class T> class shared_ptr;`
- T is type of object to be managed (i.e., owned object)
- multiple `shared_ptr` objects may own same object
- owned object is deleted when last remaining owning `shared_ptr` object is destroyed, assigned another pointer via assignment, or reset via `reset`
- `shared_ptr` object is *movable*, where move transfers ownership
- `shared_ptr` object is *copyable*, where copy creates additional owner
- thread safety guaranteed for `shared_ptr` object itself but not owned object
- `std::make_shared` (and `std::allocate_shared`) often used to create `shared_ptr` objects (for both efficiency and exception-safety reasons)
- `shared_ptr` has more overhead than `unique_ptr` so `unique_ptr` should be preferred unless shared ownership required

## The std::shared_ptr Template Class (Continued)

![](img/c86dde5803a22b036ed54d757bc4f205_527_0.png)

- each `shared_ptr<T>` object contains:
  - pointer to object of type T (i.e., managed object or subobject thereof)
  - pointer to control block
- control block contains:
  - pointer to managed object (for deletion)
  - use count: number of `shared_ptr` instances pointing to object
  - weak count: to be discussed later
  - other data (i.e., deleter and allocator)
- managed object is deleted when use count reaches zero

shared_ptr<T>
Pointer to T Object
Pointer to Control Block

Control Block
Pointer to Managed Object
Use Count (1)
Weak Count (1)
Other Data

Managed Object
...
T Object
...

shared_ptr<T>

Pointer to T Object
Pointer to Control Block

shared_ptr<T>

Pointer to T Object
Pointer to Control Block

Control Block

Pointer to Managed Object
Use Count (2)
Weak Count (1)
Other Data

Managed Object

:
T Object
:
