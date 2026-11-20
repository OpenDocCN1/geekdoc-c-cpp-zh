
array is collection of one or more objects of same type that are stored contiguously in memory

each element in array identified by (unique) integer index, with indices starting from zero

array denoted by []

example:

```cpp
double x[10]; // array of 10 doubles
int data[512][512]; // 512 by 512 array of ints
```

elements of array accessed using subscripting operator []

example:

```cpp
int x[10];
// elements of arrays are x[0], x[1], ..., x[9]
```

in C++ rarely ever need to use arrays

use std::array or std::vector type instead (as this has many practical advantages over array)

will revisit std::array and std::vector types later

## Array Example

- code:

```cpp
int a[4] = {1, 2, 3, 4};
```

- assumptions (for some completely fictitious C++ language implementation):

  - sizeof(int) is 4

  - array a starts at address 1000

- memory layout:

| Address | Value | Name |
|---|---|---|
| 1000 | 1 | a[0] |
| 1004 | 2 | a[1] |
| 1008 | 3 | a[2] |
| 1012 | 4 | a[3] |

- pointer is object whose value is address in memory where another object is stored

- pointer to object of type T denoted by T*

- null pointer is special pointer value that does not refer to any valid memory location

- null pointer value provided by nullptr keyword

- accessing object to which pointer refers called dereferencing

- dereferencing pointer performed by indirection operator (i.e., “*”)

- if p is pointer, *p is object to which pointer refers

- if x is object of type T, &x is address of object (which has type T*)

- example:

```cpp
char c;
char* cp = nullptr; // cp is pointer to char
char* cp2 = &c; // cp2 is pointer to char
```

- code:

```cpp
int i = 42;
int* p = &i;
assert (*p == 42);
```

- assumptions (for some completely fictitious C++ language implementation):

  - sizeof(int) is 4

  - sizeof(int*) is 4

  - &i is ((int*) 1000)

  - &p is ((int*) 1004)

- memory layout:

| Address | Value | Name |
|---|---|---|
| 1000 | 42 | i |
| 1004 | 1000 | p |

- reference is alias (i.e., nickname) for already existing object

- two kinds of references:

  - lvalue reference

  - rvalue reference

- lvalue reference to object of type T denoted by T&

- rvalue reference to object of type T denoted by T&&

- initializing reference called reference binding

- lvalue and rvalue references differ in their binding properties (i.e., to what kinds of objects reference can be bound)

- in most contexts, lvalue references usually needed

- rvalue references used in context of move constructors and move assignment operators (to be discussed later)

- example:

```cpp
int x;
int& y = x; // y is lvalue reference to int
int&& tmp = 3; // tmp is rvalue reference to int
```

- code:

```cpp
int i = 42;
int& j = i;
assert(j == 42);
```

- assumptions (for some completely fictitious C++ language implementation):

  - sizeof(int) is 4

  - &i is ((int*)1000)

- memory layout:

| Address | Value | Name |
|---|---|---|
| 1000 | 42 | i, j |

Assume: sizeof(int) is 4, sizeof(int*) is 4

```cpp
int i = 0;
int j = 1;
int k = 2;
```

| Address | Value | Symbol |
|---|---|---|
| 100 | 0 | i |
| 104 | 1 | j |
| 108 | 2 | k |

i = 3; vs. j = 3; ?

```cpp
int i = 0;
int& j = i;
int k = 1;
```

| Address | Value | Symbol |
|---|---|---|
| 100 | 0 | i, j |
| 104 | 1 | k |

i = 3; vs. j = 3; ?

```cpp
int i = 0;
int* j = &i;
```

| Address | Value | Symbol |
|---|---|---|
| 100 | 0 | i |
| 104 | 100 | j |

i = 3; vs. *j = 3; ?

## References Versus Pointers

- references and pointers similar in that both can be used to refer to some other entity (e.g., object or function)

- two key differences between references and pointers:

  - reference must refer to something, while pointer can have null value (`nullptr`)

  - references cannot be rebound, while pointers can be changed to point to different entity

- references have cleaner syntax than pointers, since pointers must be dereferenced upon each use (and dereference operations tend to clutter code)

- use of pointers often implies need for memory management (i.e., memory allocation, deallocation, etc.), and memory management can introduce numerous kinds of bugs when done incorrectly

- often faced with decision of using pointer or reference in code

- generally advisable to prefer use of references over use of pointers unless compelling reason to do otherwise, such as:

  - must be able to handle case of referring to nothing

  - must be able to change entity being referred to

- enumerated type provides way to describe range of values that are represented by named constants called enumerators

- object of enumerated type can take any one of enumerators as value

- enumerator values represented by some integral type

- enumerator can be assigned specific value (which may be negative)

- if enumerator not assigned specific value, value defaults to zero if first enumerator in enumeration and one greater than value for previous enumerator otherwise

- example:

```cpp
enum Suit {
  Clubs, Diamonds, Hearts, Spades
};
    
Suit suit = Clubs;
```

- example:

```cpp
enum Suit {
  Clubs = 1, Diamonds = 2, Hearts = 4, Spades = 8
};
```

## Scoped Enumerations

- scoped enumeration similar to unscoped enumeration, except

  - all enumerators are placed in scope of enumeration itself

  - integral type to used to hold enumerator values can be explicitly specified

  - conversions involving scoped enumerations are stricter (i.e., more type safe)

- class or struct added after enum keyword to make enumeration scoped

- scope resolution operator (i.e., “::”) used to access enumerators

- scoped enumerations should probably be preferred to unscoped ones

- example:

```cpp
enum struct Season {
    spring, summer, fall, winter
};

enum struct Suit : unsigned char {
    clubs, diamonds, hearts, spades
};

Season season = Season::summer;
Suit suit = Suit::spades;
```

- typedef keyword used to create alias for existing type

- example:

```cpp
typedef long long BigInt;
BigInt i; // i has type long long
typedef char* CharPtr;
CharPtr p; // p has type char*
```

## Type Aliases with using Statement

- using statement can be used to create alias for existing type

- probably preferable to use using statement over typedef

- example:

```cpp
using BigInt = long long;
BigInt i; // i has type long long

using CharPtr = char*;
CharPtr p; // p has type char*
```

- translation unit: basic unit of compilation in C++ (i.e., single source code file plus all of its directly and indirectly included header files)

- extern keyword used to declare object/function in separate translation unit

- example:

```cpp
extern int evil_global_variable;
// declaration only
// actual definition in another file
```

const qualifier specifies that object has value that is constant (i.e., cannot be changed)

qualifier that applies to object itself said to be top level

following defines x as int with value 42 that cannot be modified:
`const int x = 42;`

example:

```cpp
const int x = 42;
x = 13; // ERROR: x is const
const int& x1 = x; // OK
const int* p1 = &x; // OK
int& x2 = x; // ERROR: x const, x2 not const
int* p2 = &x; // ERROR: x const, *p2 not const
```

example:

```cpp
int x = 0;
const int& y = x;
x = 42; // OK
// y also changed to 42 since y refers to x
// y cannot be used to change x, however
// i.e., the following would cause compile error:
// y = 24; // ERROR: y is const
```

## Example: const Qualifier and Non-Pointer/Non-Reference Types

```
// with types that are not pointer or reference types, const
//   can only be applied to object itself (i.e., top level)
// object itself may be const or non-const

int i = 0; // non-const int object
const int ci = 0; // const int object

i = 42; // OK: can modify non-const object
ci = 42; // ERROR: cannot modify const object

i = ci; // OK: can modify non-const object
ci = i; // ERROR: cannot modify const object
