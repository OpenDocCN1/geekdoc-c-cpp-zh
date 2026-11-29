```
```cpp
struct Date { int d, m, y; };
int day(Date* p) { return p->d; }
double sqrt(double);
template<class T> T abs(T a) { return a<0 ? -a : a; }
```
```

```
```cpp
constexpr int fac(int n) { return (n<2)?1:n*fac(n-1); } // possible compile-time evaluation (§2.2.3)
constexpr double zz { il-fac(7) }; // compile-time initialization
```
```

```
```cpp
using Cmpx = std::complex<double>; // type alias (§3.4.5, §6.5)
struct User; // alias name
enum class Beer { Carlsberg, Tuborg, Thor }; // name space
namespace NS { int a; } // name space
```
```

As can be seen from these examples, a declaration can do no more than simply associate a type with a name. Most of these declarations are also definitions. A definition is a declaration that supplies all that is needed in a program for the use of an entity. In particular, if it takes memory to represent something, that memory is set aside by its definition. A different terminology deems declarations parts of an interface and definitions parts of an implementation. When taking that view, we try to compose interfaces out of declarations that can be replicated in separate files (§15.2.2); definitions that set aside memory do not belong in interfaces.

Assuming that these declarations are in the global scope (§6.3.4), we have:

```
```cpp
char ch; // set aside memory for a char and initialize it to 0
auto count = 1; // set aside memory for an int initialized to 1
const char* name = "Njal"; // set aside memory for a pointer to char
// set aside memory for a string literal "Njal"
// initialize the pointer with the address of that string literal
```
```

```
```cpp
struct Date { int d, m, y; }; // Date is a struct with three members
int day(Date* p) { return p->d; } // day is a function that executes the specified code
```
```

```
```cpp
using Point = std::complex<double>; // Point is a name for std::complex<double>
```
```

Of the declarations above, only three are not also definitions:

```
```cpp
double sqrt(double); // function declaration
extern int error_number; // variable declaration
struct User; // type name declaration
```
```

That is, if used, the entity they refer to must be defined elsewhere. For example:

```
```cpp
double sqrt(double d) { /* ... */ }
int error_number = 1;
struct User { /* ... */ };
```
```

There must always be exactly one definition for each name in a C++ program (for the effects of #include, see §15.2.3). However, there can be many declarations.

All declarations of an entity must agree on its type. So, this fragment has two errors:

```
```cpp
int count;
int count; // error: redefinition
```
```