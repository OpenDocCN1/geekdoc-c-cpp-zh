
## Section 3.2.7

### Exceptions: Implementation, Cost, and Usage

### Implementation of Exception Handling

- standard does not specify how exception handling is to be implemented; only specifies behavior of exception handling
- consider typical implementation here
- potentially significant memory overhead for storing exception object and information required for stack unwinding
- possible to have zero time overhead if no exception thrown
- time overhead significant when exception thrown
- not practical to create exception object on stack, since object frequently needs to be propagated numerous levels up call chain
- exception objects tend to be small
- exception object can be stored in small fixed-size buffer falling back on heap if buffer not big enough

### Implementation of Exception Handling (Continued)

- memory required to maintain sufficient information to unwind stack when exception thrown
- two common strategies for maintaining information for stack unwinding: stack-based and table-based strategies
- stack-based strategy:
  - information for stack unwinding is saved on call stack, including list of destructors to execute and exception handlers that might catch exception
  - when exception is thrown, walk stack executing destructors until matching catch found
- table-based strategy:
  - store information to assist in stack unwinding in static tables outside stack
  - call stack used to determine which scopes entered but not exited
  - use look-up operation on static tables to determine where thrown exception will be handled and which destructors to execute
- table-based strategy uses less space on stack but potentially requires considerable storage for tables

- use of exceptions not appropriate in all circumstances
- in practice, exceptions can sometimes (depending on C++ implementation) have prohibitive memory cost for systems with *very limited memory* (e.g., some embedded systems)
- since throwing exception has significant time overhead only use for *infrequently occurring* situations (not common case)
- in code where exceptions can occur, often much more difficult to bound how long code path will take to execute
- since difficult to predict response time of code in presence of exceptions, exceptions often cannot be used in *time critical* component of real-time system (where operation must be guaranteed to complete in specific maximum time)
- considerable amount of code in existence that is *not exception safe*, especially legacy code
- cannot use exceptions in manner that would allow exceptions to propagate into code that is not exception safe

- whether invariants should be enforced by exceptions or assertions somewhat controversial
- would recommend only using exceptions for errors from which recovery is likely to be possible
- if error condition detected is indicative of serious programming error, program state may already be sufficiently invalid (e.g., stack trampled, heap corrupted) that exception handling will not work correctly anyhow
- tendency amongst novice programmers is to use exceptions in places where their use is either highly questionable or clearly inappropriate

## Section 3.2.8

### Smart Pointers and Other RAII Classes

```cpp
#include <cstddef>
#include <limits>

class TwoBufs {
public:
    TwoBufs(std::size_t aSize, std::size_t bSize) :
        a_(nullptr), b_(nullptr) {
        a_ = new char[aSize];
        // If new throws, a_ will be leaked.
        b_ = new char[bSize];
    }
    ~TwoBufs() {
        delete[] a_;
        delete[] b_;
    }
// ...
private:
    char* a_;
    char* b_;
};

void doWork() {
    // This may leak memory.
    TwoBufs x(1000000,
        std::numeric_limits<std::size_t>::max());
    // ...
}
```

### TwoBufs Example Corrected With unique_ptr

```cpp
#include <cstddef>
#include <limits>
#include <memory>

class TwoBufs {
public:
    TwoBufs(std::size_t aSize, std::size_t bSize) :
        a_(std::make_unique<char[]>(aSize)),
        b_(std::make_unique<char[]>(bSize)) {}
    ~TwoBufs() {}
    // ...
private:
    std::unique_ptr<char[]> a_;
    std::unique_ptr<char[]> b_;
};

void doWork() {
    // This will not leak memory.
    TwoBufs x(1000000,
        std::numeric_limits<std::size_t>::max());
}
```

```cpp
#include <iostream>
#include <ios>
#include <boost/io/ios_state.hpp>

// not exception safe
void unsafeOutput(std::ostream& out, unsigned int x) {
    auto flags = out.flags();
    // if exception thrown during output of x, old
    // formatting flags will not be restored
    out << std::hex << std::showbase << x << '\n';
    out.flags(flags);
}

// exception safe
void safeOutput(std::ostream& out, unsigned int x) {
    boost::io::ios_flags_saver ifs(out);
    out << std::hex << std::showbase << x << '\n';
}
```

RAII objects can be used to save and restore state

### Other RAII Examples

- `std::lock_guard`, `std::unique_lock`, and `std::shared_lock` can be used to manage mutexes (lock is released in destructor)
- `std::ifstream`, `std::ofstream`, and `std::fstream` can be used to manage files (file is closed in destructor)
- `std::string` can be used to manage strings (string buffer freed in destructor)
- `std::vector` can be used to manage dynamic arrays (array data freed in destructor)

## Section 3.2.9

### Exception Gotchas

```cpp
#include <memory>
class T1 { /* ... */ };
class T2 { /* ... */ };
void func(std::shared_ptr<T1> p, std::shared_ptr<T2> q)
{ /* ... */ }
void doWork() {
    // potential memory leak
    func(std::shared_ptr<T1>(new T1),
    std::shared_ptr<T2>(new T2));
    // ...
}
```

- one problematic order:
  1. allocate memory for T1
  2. construct T1
  3. allocate memory for T2
  4. construct T2
  5. construct shared_ptr<T1>
  6. construct shared_ptr<T2>
  7. call func

- another problematic order:
  1. allocate memory for T1
  2. allocate memory for T2
  3. construct T1
  4. construct T2
  5. construct shared_ptr<T1>
  6. construct shared_ptr<T2>
  7. call func

if step 3 or 4 throws, memory leaked

```cpp
#include <memory>
class T1 { /* ... */ };
class T2 { /* ... */ };
void func(std::shared_ptr<T1> p, std::shared_ptr<T2> q)
{ /* ... */ }
void doWork() {
    func(std::make_shared<T1>(), std::make_shared<T2>());
    // ...
}
```

- previously problematic line of code now does following:
  1. perform following operations in any order:
     - construct shared_ptr<T1> via make_shared<T1>
     - construct shared_ptr<T2> via make_shared<T2>
  2. call func

- each of T1 and T2 objects managed by shared_ptr at all times so no memory leak possible if exception thrown

- similar issue arises in context of std::unique_ptr and can be resolved by using std::make_unique in similar way as above

- stack class template parameterized on element type T

```cpp
template <class T>
class Stack
{
public:
// ...
// Pop the top element from the stack.
T pop() {
// If the stack is empty...
if (top_ == start_)
throw "stack is empty";
// Remove the last element and return it.
return *(--top_);
}
private:
T* start_; // start of array of stack elements
T* end_; // one past end of array
T* top_; // one past current top element
};
```

- what is potentially problematic about this code with respect to exceptions?

## Section 3.2.10

### Miscellany

### safe_add Example: Traditional Error Handling

```cpp
#include <limits>
#include <vector>
#include <iostream>

std::pair<bool, int> safe_add(int x, int y) {
    return ((y > 0 && x > std::numeric_limits<int>::max() - y)
        || (y < 0 && x < std::numeric_limits<int>::min() - y)) ?
        std::make_pair(false, 0) : std::make_pair(true, x + y);
}

int main() {
    constexpr int int_min = std::numeric_limits<int>::min();
    constexpr int int_max = std::numeric_limits<int>::max();
    std::vector<std::pair<int, int>> v{
        {int_max, int_max}, {1, 2}, {int_min, int_min},
        {int_max, int_min}, {int_min, int_max}
    };

    for (auto x : v) {
        auto result = safe_add(x.first, x.second);
        if (result.first) {
            std::cout << result.second << '\n';
        } else {
            std::cout << "overflow\n";
        }
    }
}
```
