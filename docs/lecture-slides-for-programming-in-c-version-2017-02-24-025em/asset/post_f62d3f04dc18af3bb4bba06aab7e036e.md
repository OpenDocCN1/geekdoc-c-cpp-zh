
- if any error occurs, terminate program
- overly draconian
- pass error code back from function (via return value, reference parameter, or global object) and have caller check error code
- errors are ignored by default (i.e., explicit action required to check for error condition)
- caller may forget to check error code allowing error to go undetected
- code can become cluttered with many checks of error codes, which can adversely affect code readability and maintainability
- call error handler if error detected
- may not be possible or practical for handler to recover from particular error (e.g., handler may not have access to all information required to recover from error)

```cpp
#include <iostream>

bool func3() {
    bool success = false;
    // ...
    return success;
}

bool func2() {
    if (!func3()) {return false;}
    // ...
    return true;
}

bool func1() {
    if (!func2()) {return false;}
    // ...
    return true;
}

int main() {
    if (!func1()) {
        std::cout << "failed\n";
        return 1;
    }
    // ...
}
```

- when error condition detected, signalled by throwing exception (with *throw* statement)
- exception is object that describes error condition
- thrown exception caught by handler (in **catch** clause of **try** statement), which takes appropriate action to handle error condition associated with exception
- handler can be in different function from where exception thrown
- error-free code path tends to be relatively simple, since no need to explicitly check for error conditions
- error condition less likely to go undetected, since uncaught exception terminates program

## Example: Exceptions

```cpp
#include <iostream>
#include <stdexcept>

void func3() {
    bool success = false;
    // ...
    if (!success) { throw std::runtime_error("Yikes!" ); }
}

void func2() {
    func3();
    // ...
}

void func1() {
    func2();
    // ...
}

int main() {
    try { func1(); }
    catch (...) {
        std::cout << "failed\n";
        return 1;
    }
    // ...
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>

std::pair<bool, int> safe_divide(int x, int y) {
    if (!y) {
        return std::make_pair(false, 0);
    }
    return std::make_pair(true, x / y);
}

int main() {
    std::vector<std::pair<int, int>> v = {{10, 2}, {10, 0}};
    for (auto p : v) {
        auto result = safe_divide(p.first, p.second);
        if (result.first) {
            int quotient = result.second;
            std::cout << quotient << '\n';
        } else {
            std::cerr << "division by zero\n";
        }
    }
}
```

```cpp
#include <iostream>
#include <vector>
#include <utility>

class divide_by_zero {};

int safe_divide(int x, int y) {
    if (!y) {
        throw divide_by_zero();
    }
    return x / y;
}

int main() {
    std::vector<std::pair<int, int>> v = {{10, 2}, {10, 0}};
    for (auto p : v) {
        try {
            std::cout << safe_divide(p.first, p.second) <<
            '\n';
        }
        catch(const divide_by_zero& e) {
            std::cerr << "division by zero\n";
        }
    }
}
```

## Exceptions Versus Traditional Error Handling

- advantages of exceptions:
  - exceptions allow for error handling code to be easily separated from code that detects error
  - exceptions can easily pass error information many levels up call chain
  - passing of error information up call chain managed by language (no explicit code required)

- disadvantages of exceptions:
  - writing code that always behaves correctly in presence of exceptions requires great care (as we shall see)
  - although possible to have no execution-time cost when exceptions not thrown, still have memory cost (to store information needed for stack unwinding for case when exception is thrown)

## Section 3.2.2

### Exceptions

- exceptions are objects
- type of object used to indicate kind of error
- value of object used to provide details about particular occurrence of error
- exception object can have any type (built-in or class type)
- for convenience, standard library provides some basic exception types
- all exception classes in standard library derived (directly or indirectly) from `std::exception` class
- exception object is propagated from one part of code to another by throwing and catching
- exception processing disrupts normal control flow

## Exception Classes Derived from exception Class

| Type | Description |
| :--- | :--- |
| logic_error | faulty logic in program |
| runtime_error | error caused by circumstances beyond scope of program |
| bad_typeid | invalid operand for typeid operator |
| bad_cast | invalid expression for dynamic_cast |
| bad_weak_ptr | bad weak_ptr given |
| bad_function_call | function has no target |
| bad_alloc | storage allocation failure |
| bad_exception | use of invalid exception type in certain contexts |

## Exception Classes Derived from logic_error Class

| Type | Description |
| :--- | :--- |
| `domain_error` | domain error (e.g., square root of negative number) |
| `invalid_argument` | invalid argument |
| `length_error` | length too great (e.g., resize `vector` beyond `max_size`) |
| `out_of_range` | out of range argument (e.g., subscripting error in `vector::at`) |
| `future_error` | invalid operations on `future` objects |

## Exception Classes Derived from runtime_error Class

| Type | Description |
| :--- | :--- |
| `range_error` | range error |
| `overflow_error` | arithmetic overflow error |
| `underflow_error` | arithmetic underflow error |
| `regex_error` | error in regular expressions library |
| `system_error` | operating-system or other low-level error |

## Section 3.2.3

### Throwing and Catching Exceptions

### Throwing Exceptions

- throwing exception accomplished by **throw** statement
- throwing exception transfers control to handler
- object is passed
- type of object determines which handlers can catch it
- handlers specified with **catch** clause of **try** block
- for example

```cpp
throw "OMG !";
```

can be caught by handler of **const char*** type, as in:

```cpp
try { // ... }
catch (const char* p) {
// handle character string exceptions here
}
```

### Throwing Exceptions (Continued)

- throw statement initializes temporary object called exception object
- type of exception object determined by static type of operand of throw (so slicing can occur)
- if thrown object is class object, copy/move constructor and destructor must be accessible
- temporary may be moved/copied several times before caught
- advisable for type of exception object to be user defined to reduce likelihood of different parts of code using type in conflicting ways

### Catching Exceptions

- exception can be caught by catch clause of try-catch block
- code that might throw exception placed in try block
- code to handle exception placed in catch block
- try-catch block can have multiple catch clauses
- catch clauses checked for match in order specified and only first match used
- catch (...) can be used to catch any exception
- example:

```cpp
try {
    // code that might throw exception
}
catch (const std::logic_error& e) {
    // handle logic_error exception
}
catch (const std::runtime_error& e) {
    // handle runtime_error exception
}
catch (...) {
    // handle other exception types
}
```

- catch exceptions by reference in order to:
  - avoid copying, which might throw
  - allow exception object to be modified and then rethrown
  - avoid slicing

### Exception During Exception: Catching By Value

```cpp
#include <iostream>
#include <stdexcept>

class Error {
public:
    Error(int value) : value_(value) {}
    Error(Error& e) : value_(e.value_) {}
    Error(const Error&) {throw std::runtime_error("copy");}
    int get() const {return value_;}
private:
    int value_; // error code
};

void func2() {throw Error(42);} // might move

void func1() {
    try {func2();}
    // catch by value (copy throws)
    catch (Error e) {
        std::cerr << "yikes\n";
    }
}

int main() {
    try {func1();}
    catch (...) {std::cerr << "exception\n";}
}
