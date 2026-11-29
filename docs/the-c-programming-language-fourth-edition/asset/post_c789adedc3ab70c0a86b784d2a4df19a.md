
## Chapter 6 Types and Declarations

```
// pointer to character
using PF = int(*)(double); // pointer to function taking a double and returning an int
```

Similar types can define the same name as a member alias:

```
template<class T>
class vector {
using value_type = T;
// every container has a value_type
// ...
};

template<class T>
class list {
using value_type = T;
// every container has a value_type
// ...
};
```

For good and bad, type aliases are synonyms for other types rather than distinct types. That is, an alias refers to the type for which it is an alias. For example:

```
char* p1 = nullptr; // p1 is a char*
char* p3 = p1; // fine
```

People who would like to have distinct types with identical semantics or identical representation should look at enumerations (§8.4) and classes (Chapter 16).

An older syntax using the keyword typedef and placing the name being declared where it would have been in a declaration of a variable can equivalently be used in many contexts. For example:

```
typedef int int32_t; // equivalent to “using int32_t = int;”
typedef short int16_t; // equivalent to “using int16_t = short;”
typedef void(*PtoF)(int); // equivalent to “using PtoF = void(*)(int);”
```

Aliases are used when we want to insulate our code from details of the underlying machine. The name int32_t indicates that we want it to represent a 32-bit integer. Having written our code in terms of int32_t, rather than “plain int,” we can port our code to a machine with sizeof(int)==2 by redefining the single occurrence of int32_t in our code to use a longer integer: using int32_t = long;

The _t suffix is conventional for aliases (“typedefs”). The int16_t, int32_t, and other such aliases can be found in <stdint> (§43.7). Note that naming a type after its representation rather than its purpose is not necessarily a good idea (§6.3.3).

The using keyword can also be used to introduce a template alias (§23.6). For example:

```
template<typename T>
using Vector = std::vector<T, My_allocator<T>>;
```

We cannot apply type specifiers, such as unsigned, to an alias. For example:

```
using Char = char;
using Uchar = unsigned Char; // error
using Uchar = unsigned char; // OK
```

### 6.6 Advice

- [1] For the final word on language definition issues, see the ISO C++ standard; §6.1.
- [2] Avoid unspecified and undefined behavior; §6.1.
- [3] Isolate code that must depend on implementation-defined behavior; §6.1.
- [4] Avoid unnecessary assumptions about the numeric value of characters; §6.2.3.2, §10.5.2.1.
- [5] Remember that an integer starting with a 0 is octal; §6.2.4.1.
- [6] Avoid “magic constants”; §6.2.4.1.
- [7] Avoid unnecessary assumptions about the size of integers; §6.2.8.
- [8] Avoid unnecessary assumptions about the range and precision of floating-point types; §6.2.8.
- [9] Prefer plain char over signed char and unsigned char; §6.2.3.1.
- [10] Beware of conversions between signed and unsigned types; §6.2.3.1.
- [11] Declare one name (only) per declaration; §6.3.2.
- [12] Keep common and local names short, and keep uncommon and nonlocal names longer; §6.3.3.
- [13] Avoid similar-looking names; §6.3.3.
- [14] Name an object to reflect its meaning rather than its type; §6.3.3.
- [15] Maintain a consistent naming style; §6.3.3.
- [16] Avoid ALL_CAPS names; §6.3.3.
- [17] Keep scopes small; §6.3.4.
- [18] Don't use the same name in both a scope and an enclosing scope; §6.3.4.
- [19] Prefer the {} -initializer syntax for declarations with a named type; §6.3.5.
- [20] Prefer the = syntax for the initialization in declarations using auto; §6.3.5.
- [21] Avoid uninitialized variables; §6.3.5.1.
- [22] Use an alias to define a meaningful name for a built-in type in cases in which the built-in type used to represent a value might change; §6.5.
- [23] Use an alias to define synonyms for types; use enumerations and classes to define new types; §6.5.

This page intentionally left blank

## Pointers, Arrays, and References

> The sublime and the ridiculous
> are often so nearly related that
> it is difficult to class them separately.
> - Thomas Paine

- Introduction
  - void*; nullptr
- Pointers
- Arrays
  - Array Initializers; String Literals
- Pointers into Arrays
  - Navigating Arrays; Multidimensional Arrays; Passing Arrays
- Pointers and const
- Pointers and Ownership
- References
  - Lvalue References; Rvalue References; References to References; Pointers and References
- Advice

### 7.1 Introduction

This chapter deals with the basic language mechanisms for referring to memory. Obviously, we can refer to an object by name, but in C++ (most) objects “have identity.” That is, they reside at a specific address in memory, and an object can be accessed if you know its address and its type. The language constructs for holding and using addresses are pointers and references.

### 7.2 Pointers

For a type T, T* is the type “pointer to T.” That is, a variable of type T* can hold the address of an object of type T. For example:

```
char c = 'a';
char* p = &c; // p holds the address of c; & is the address-of operator
```

or graphically:

- p:
- &c
- c: 'a'

The fundamental operation on a pointer is dereferencing, that is, referring to the object pointed to by the pointer. This operation is also called indirection. The dereferencing operator is (prefix) unary *. For example:

```
char c = 'a';
char* p = &c; // p holds the address of c; & is the address-of operator
char c2 = *p; // c2 == 'a'; * is the dereference operator
```

The object pointed to by p is c, and the value stored in c is 'a', so the value of *p assigned to c2 is 'a'.

It is possible to perform some arithmetic operations on pointers to array elements (§7.4).

The implementation of pointers is intended to map directly to the addressing mechanisms of the machine on which the program runs. Most machines can address a byte. Those that can't tend to have hardware to extract bytes from words. On the other hand, few machines can directly address an individual bit. Consequently, the smallest object that can be independently allocated and pointed to using a built-in pointer type is a char. Note that a bool occupies at least as much space as a char (§6.2.8). To store smaller values more compactly, you can use the bitwise logical operations (§11.1.1), bit-fields in structures (§8.2.7), or a bitset (§34.2.2).

The *, meaning “pointer to,” is used as a suffix for a type name. Unfortunately, pointers to arrays and pointers to functions need a more complicated notation:

```
int* pi; // pointer to int
char** ppc; // pointer to pointer to char
int* ap[15]; // array of 15 pointers to ints
int (*fp)(char*); // pointer to function taking a char* argument; returns an int
int *f(char*); // function taking a char* argument; returns a pointer to int
```

See §6.3.1 for an explanation of the declaration syntax and §iso.A for the complete grammar.

Pointers to functions can be useful; they are discussed in §12.5. Pointers to class members are presented in §20.6.

#### 7.2.1 void*

In low-level code, we occasionally need to store or pass along an address of a memory location without actually knowing what type of object is stored there. A void* is used for that. You can read void* as “pointer to an object of unknown type.”

A pointer to any type of object can be assigned to a variable of type void*, but a pointer to function (§12.5) or a pointer to member (§20.6) cannot. In addition, a void* can be assigned to another void*, void*s can be compared for equality and inequality, and a void* can be explicitly converted to another type. Other operations would be unsafe because the compiler cannot know what kind of object is really pointed to. Consequently, other operations result in compile-time errors. To use a void*, we must explicitly convert it to a pointer to a specific type. For example:

```
void f(int* pi)
{
void* pv = pi; // ok: implicit conversion of int* to void*
*pv; // error: can’t dereference void*
++pv; // error: can’t increment void* (the size of the object pointed to is unknown)
int* pi2 = static_cast<int*>(pv); // explicit conversion back to int*
double* pd1 = pv; // error
double* pd2 = pi; // error
}
```
