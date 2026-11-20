
## The assert Macro

- assert macro allows testing of boolean condition at run time
- typically used to test sanity of code (e.g., test preconditions, postconditions, or other invariants) or test validity of assumptions made by code
- defined in header file cassert
- macro takes single argument: boolean expression
- if assertion fails, program is terminated by calling std::abort
- if NDEBUG preprocessor symbol is defined at time cassert header file included, all assertions are disabled (i.e., not checked)
- example:

```cpp
#include <cassert>
double sqrt(double x) {
    assert(x >= 0);
    // ...
}
```

## Section 2.3.5

### Input/Output (I/O)

- relevant declarations and such in header file iostream
- std::istream: stream from which characters/data can be read (i.e., input stream)
- std::ostream: stream to which characters/data can be written (i.e., output stream)
- std::istream std::cin standard input stream
- std::ostream std::cout standard output stream
- std::ostream std::cerr standard error stream
- in most environments, above three streams refer to user's terminal by default
- output operator (inserter) <<
- input operator (extractor) >>
- stream can be used as bool expression; converts to true if stream has not encountered any errors and false otherwise (e.g., if invalid data read or I/O error occurred)

```cpp
#include <iostream>

int main() {
    std::cout << "Enter an integer: ";
    int x;
    std::cin >> x;
    if (std::cin) {
        std::cout << "The integer entered was "
            << x << ".\n";
    } else {
        std::cerr <<
            "End-of-file reached or I/O error.\n";
    }
}
```

- manipulators provide way to control formatting of data values written to streams as well as parsing of data values read from streams
- declarations related information for manipulators can be found in header files: ios, iomanip, istream, and ostream
- most manipulators used to control output formatting
- focus here on manipulators as they pertain to output
- manipulator may have immediate effect (e.g., endl), only affect next data value output (e.g., setw), or affect all subsequent data values output (e.g., setprecision)

| Name | Description |
| :--- | :--- |
| setw | set field width |
| setfill | set fill character |
| endl | insert newline and flush |
| flush | flush stream |
| dec | use decimal |
| hex | use hexadecimal |
| oct | use octal |
| showpos | show positive sign |
| noshowpos | do not show positive sign |
| left | left align |
| right | right align |
| fixed | write floating-point values in fixed-point notation |
| scientific | write floating-point values in scientific notation |
| setprecision | for default notation, specify maximum number of meaningful digits to display before and after decimal point; for fixed and scientific notations, specify exactly how many digits to display after decimal point (padding with trailing zeros if necessary) |

```cpp
#include <iostream>
#include <ios>
#include <iomanip>

int main() {
    constexpr double pi = 3.1415926535;
    constexpr double big = 123456789.0;
    // default notation
    std::cout << pi << ' ' << big << '\n';
    // fixed-point notation
    std::cout << std::fixed << pi << ' ' << big << '\n';
    // scientific notation
    std::cout << std::scientific << pi << ' ' << big << '\n';
    // fixed-point notation with 7 digits after decimal point
    std::cout << std::fixed << std::setprecision(7) << pi << ' '
              << big << '\n';
    // fixed-point notation with precision and width specified
    std::cout << std::setw(8) << std::fixed << std::setprecision(2)
              << pi << ' ' << std::setw(20) << big << '\n';
    // fixed-point notation with precision, width, and fill specified
    std::cout << std::setw(8) << std::setfill('x') << std::fixed
              << std::setprecision(2) << pi << ' ' << std::setw(20) << big << '\n';
}
/* This program produces the following output:
3.14159 1.23457e+08
3.141593 123456789.000000
3.141593e+00 1.234568e+08
3.1415927 123456789.0000000
3.14 3.14 123456789.00
xxx3.14 xxxxxxxx123456789.00
*/
```

## Section 2.3.6

### Miscellany

### Namespaces

- namespace is region that provides scope for identifiers declared inside
- namespace provides mechanism for reducing likelihood of naming conflicts
- syntax for namespace has general form:
  ```
  namespace name {
    body
  }
  ```
- name: identifier that names namespace
- body: body of namespace (i.e., code)
- all identifiers (e.g., names of variables, functions, and types) declared in body made to belong to scope associated with namespace name
- same identifier can be re-used in different namespaces, since each namespace is separate scope
- scope-resolution operator (i.e., ::) can be used to explicitly specify namespace to which particular identifier belongs
- using statement can be used to bring identifiers from other namespaces into current scope

```cpp
#include <iostream>

using std::cout; // bring std::cout into current scope

namespace mike {
    int someValue;
    void initialize() {
        cout << "mike::initialize called\n";
        someValue = 0;
    }
}

namespace fred {
    double someValue;
    void initialize() {
        cout << "fred::initialize called\n";
        someValue = 1.0;
    }
}

void func() {
    mike::initialize(); // call initialize in namespace mike
    fred::initialize(); // call initialize in namespace fred
    using mike::initialize;
    // bring mike::initialize into current scope
    initialize(); // call mike::initialize
}
```

```cpp
#include <iostream>

namespace foobar {
    namespace miscellany {
        namespace experimental {
            int get_meaning_of_life() { return 42; }
            void greet() { std::cout << "hello\n"; }
        }
    }
}

int main() {
    namespace n = foobar::miscellany::experimental;
    n::greet();
    std::cout << n::get_meaning_of_life() << '\n';
}
```

```cpp
#include <cassert>

// some awesome library
namespace awesome {
  // version 1
  namespace v1 {
    int meaning_of_life() {return 41;}
  }
  // new and improved version 2
  // which should be default for library users
  inline namespace v2 {
    int meaning_of_life() {return 42;}
  }
}

int main() {
  assert(awesome::v1::meaning_of_life() == 41);
  assert(awesome::v2::meaning_of_life() == 42);
  assert(awesome::meaning_of_life() == 42);
}
```

### Memory Allocation: new and delete

- to allocate memory, use **new** statement
- to deallocate memory allocated with **new** statement, use **delete** statement
- similar to malloc and free in C
- two forms of allocation: 1) single object (i.e., nonarray case) and 2) array of objects
- array version of new/delete distinguished by []
- example:

```cpp
char* buffer = new char[64]; // allocate
// array of 64 chars
delete [] buffer; // deallocate array
double* x = new double; // allocate single double
delete x; // deallocate single object
```

- important to match nonarray and array versions of new and delete:

```cpp
char* buffer = new char[64]; // allocate
delete buffer; // ERROR: nonarray delete to
// delete array
// may compile fine, but crash
```

```cpp
1 #include <iostream>
2 #include <complex>
3
4 std::complex<long double> operator "" _i(long double d) {
5     return std::complex<long double>(0.0, d);
6 }
7
8 int main() {
9     auto z = 3.14_i;
10     std::cout << z << '\n';
11 }
12
13 // Program output:
14 // (0,3.14)
```

## Section 2.3.7

### References

### References I

1. D. Saks. Placing const in declarations. *Embedded Systems Programming*, pages 19–20, June 1998.
2. D. Saks. What const really means. *Embedded Systems Programming*, pages 11–14, Aug. 1998.
3. D. Saks. const T vs. T const. *Embedded Systems Programming*, pages 13–16, Feb. 1999.
4. D. Saks. Top-level cv-qualifiers in function parameters. *Embedded Systems Programming*, pages 63–65, Feb. 2000.
