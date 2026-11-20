
- if exception due to parameter passing must be avoided:
  - pass by reference; or
  - ensure **noexcept** move and/or copy constructor as appropriate; or
  - ensure function invoked in manner such that copy elision is guaranteed

- if exception due to return by value must be avoided:
  - ensure **noexcept** move or copy constructor as appropriate; or
  - ensure that function invoked in manner such that copy elision is guaranteed

### noexcept Operator

- noexcept operator takes expression and returns **bool** indicating if expression can throw exception

- does not actually evaluate expression

- in determining result, only considers **noexcept** specifications for functions involved

- example:

```
#include <cstdlib>
#include <cassert>
#include <utility>

void increment(int&) noexcept;
char* memAlloc(std::size_t);

// does not throw exception, but not declared noexcept
void doesNotThrow() {};

int main() {
    assert(noexcept(1 + 1) == **true**);
    assert(noexcept(memAlloc(0)) == **false**);
    // Note: does not evaluate expression
    assert(noexcept(increment(*((int*)0))) == **true**);
    assert(noexcept(increment(std::declval<int&>())) ==
        **true**);
    // Note: only uses noexcept specifiers
    assert(noexcept(doesNotThrow()) == **false**);
}
```

### noexcept operator particularly useful for templates

### example:

```
#include <iostream>

class Int256 { /* ... */ }; // 256-bit integer
class BigInt { /* ... */ }; // arbitrary-precision integer

// function will not throw exception
Int256 operator+(const Int256& x, const Int256& y)
noexcept;

// function may throw exception
BigInt operator+(const BigInt& x, const BigInt& y);

// whether function may throw exception depends on T
template <class T>
T add(const T& x, const T& y) noexcept(noexcept(x + y) &&
std::is_nothrow_move_constructible<T>::value)
{return x + y;}

int main() {
Int256 i1, i2;
BigInt b1, b2;
std::cout << "int " << noexcept(add(1, 1)) << '\n'
<< "Int256 " << noexcept(add(i1, i2)) << '\n'
<< "BigInt " << noexcept(add(b1, b2)) << '\n';
}
```

- language offers another mechanism for stating exception specifications known as dynamic exception specifications

- dynamic exception specifications are deprecated and should not be used

- provide exception specification for function using throw specifier

- used to specify list of all types of exceptions that can be thrown

- in practice, such a list more of hindrance than help

- if list of all allowable exceptions specified, must check if thrown exception of expected type, which is unnecessary cost

- in terms of compiler optimization, what matters most is whether any exception (regardless of type) can be thrown at all

## Section 3.3.5

### Storing and Retrieving Exceptions

- might want to store exception and then later retrieve and rethrow it

- exception can be stored using `std::exception_ptr` type

- current exception can be retrieved with `std::current_exception`

- rethrow exception stored in `exception_ptr` object using `std::rethrow_exception`

- provides mechanism for moving exceptions between threads:
  - store exception on one thread
  - then retrieve and rethrow stored exception on another thread

- `std::make_exception_ptr` can be used to make `exception_ptr` object

### Example: Storing and Retrieving Exceptions

```
#include <exception>
#include <stdexcept>

void yikes() {
    throw std::runtime_error("Yikes!");
}

std::exception_ptr getException() {
    try {
        yikes();
    }
    catch (...) {
        return std::current_exception();
    }
    return nullptr;
}

int main() {
    std::exception_ptr e = getException();
    std::rethrow_exception(e);
}
```

## Section 3.3.6

### Exception Safety

### Resource Management

- **resource**: physical or virtual component of limited availability within computer system

- examples of resources include: memory, files, devices, network connections, processes, threads, and locks

- essential that acquired resource properly released when no longer needed

- when resource not properly released when no longer needed, **resource leak** said to occur

- exceptions have important implications in terms of resource management

- must be careful to avoid resource leaks

```
1 void useBuffer(char* buf) { /* ... */ }
2
3 void doWork() {
4   char* buf = new char[1024];
5   useBuffer(buf);
6   delete[] buf;
7 }
```

- if useBuffer throws exception, code that deletes buf is never reached

- cleanup operations should always be performed in destructors

- following structure for code is fundamentally flawed:

```
void func()
{
    initialize();
    do_work();
    cleanup();
}
```

- code with preceding structure not exception safe

- if do_work throws exception, cleanup never called and cleanup operation not performed

- in best case, not performing cleanup will probably cause resource leak

### Exception Safety and Exception Guarantees

- in order for exception mechanism to be useful, must know what can be assumed about state of program when exception thrown

- operation said to be exception safe if it leaves program in valid state when operation is terminated by exception

- several levels of exception safety: basic, strong, nothrow

- basic guarantee: all invariants preserved and no resources leaked

- with basic guarantee, partial execution of failed operation may cause side effects

- strong guarantee: in addition to basic guarantee, failed operation guaranteed to have no side effects (i.e., commit semantics)

- with strong guarantee, operation can still fail causing exception to be thrown

- nothrow guarantee: in addition to basic guarantee, promises not to emit exception (i.e., operation guaranteed to succeed even in presence of exceptional circumstances)

### Exception Guarantees

- assume all functions throw if not known otherwise

- code must always provide basic guarantee

- nothrow guarantee should always be provided by destructors

- whenever possible, nothrow guarantee should be provided by:

  - move operations (i.e., move constructors and move assignment operators)

  - swap operations

- provide strong guarantee when natural to do so and not more costly than basic guarantee

- examples of strong guarantee:

  - push_back for container, subject to certain container-dependent conditions being satisfied (e.g., for `std::vector`, element type has nonthrowing move or is copyable)

  - insert on `std::list`

- examples of nothrow guarantee:

  - swap of two containers

  - pop_back for container

### Resource Acquisition Is Initialization (RAII)

- resource acquisition is initialization (RAII) is programming idiom used to avoid resource leaks and provide exception safety

- associate resource with owning object (i.e., RAII object)

- period of time over which resource held is tied to lifetime of RAII object

- resource acquired during creation of RAII object

- resource released during destruction of RAII object

- provided RAII object properly destroyed, resource leak cannot occur

### implementation 1 (not exception safe; has memory leak):

```
1 void useBuffer(char* buf) { /* ... */ }
2
3 void doWork() {
4     char* buf = new char[1024];
5     useBuffer(buf);
6     delete[] buf;
7 }
```

### implementation 2 (exception safe):

```
1 template <class T>
2 class SmartPtr {
3 public:
4     SmartPtr(int size) : ptr_(new T[size]) {}
5     ~SmartPtr() { delete[] ptr_; }
6     operator T*() { return ptr_; }
7     // ...
8 private:
9     T* ptr_;
10 };
11
12 void useBuffer(char* buf) { /* ... */ }
13
14 void doWork() {
15     SmartPtr<char> buf(1024);
16     useBuffer(buf);
17 }
```

## Section 3.3.7

### Exceptions: Implementation, Cost, and Usage
