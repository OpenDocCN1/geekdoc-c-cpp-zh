
ate ints out of shorter integer types. This reflects the original purpose of these promotions: to bring operands to the “natural” size for arithmetic operations. In addition, float to double is considered a promotion. Promotions are used as part of the usual arithmetic conversions (see §A.5.2.2).

## A.5.2.2 Conversions

The fundamental types can be converted into each other in a bewildering number of ways. When writing code, you should always aim to avoid undefined behavior and conversions that quietly throw away information (see §3.9 and §25.5.3). A compiler can warn about many questionable conversions.

- **Integral conversions:** An integer can be converted to another integer type. An enumeration value can be converted to an integer type. If the destination type is unsigned, the resulting value is simply as many bits from the source as will fit in the destination (high-order bits are thrown away if necessary). If the destination type is signed, the value is unchanged if it can be represented in the destination type; otherwise, the value is implementation-defined. Note that bool and char are integer types.
- **Floating-point conversions:** A floating-point value can be converted to another floating-point type. If the source value can be exactly represented in the destination type, the result is the original numeric value. If the source value is between two adjacent destination values, the result is one of those values. Otherwise, the behavior is undefined. Note that float to double is considered a promotion.
- **Pointer and reference conversions:** Any pointer to an object type can be implicitly converted to a void* (§178, §273.5). A pointer (reference) to a derived class can be implicitly converted to a pointer (reference) to an accessible and unambiguous base (§14.3). A constant expression (§A.5, §4.3.1) that evaluates to 0 can be implicitly converted to any pointer type. A T* can be implicitly converted to a const T*. Similarly, a T& can be implicitly converted to a const T&.
- **Boolean conversions:** Pointers, integrals, and floating-point values can be implicitly converted to bool. A nonzero value converts to true; a zero value converts to false.
- **Floating-integral conversions:** When a floating-point value is converted to an integer value, the fractional part is discarded. In other words, conversion from a floating-point type to an integer type truncates. The behavior is undefined if the truncated value cannot be represented in the destination type. Conversions from integer to floating types are as mathematically correct as the hardware allows. Loss of precision occurs if an integral value cannot be represented exactly as a value of the floating type.
- **Usual arithmetic conversions:** These conversions are performed on the operands of a binary operator to bring them to a common type, which is then used as the type of the result:

  1. If either operand is of type long double, the other is converted to long double. Otherwise, if either operand is double, the other is converted to double. Otherwise, if either operand is float, the other is converted to float. Otherwise, integral promotions are performed on both operands.

  2. Then, if either operand is unsigned long, the other is converted to unsigned long. Otherwise, if one operand is a long int and the other is an unsigned int, then if a long int can represent all the values of an unsigned int, the unsigned int is converted to a long int; otherwise, both operands are converted to unsigned long int. Otherwise, if either operand is long, the other is converted to long. Otherwise, if either operand is unsigned, the other is converted to unsigned. Otherwise, both operands are int.

Obviously, it is best not to rely too much on complicated mixtures of types, so as to minimize the need for implicit conversions.

## A.5.2.3 User-defined conversions

In addition to the standard promotions and conversions, a programmer can define conversions for user-defined types. A constructor that takes a single argument defines a conversion from its argument type to its type. If the constructor is explicit (see §18.3.1), the conversion happens only when the programmer explicitly requires the conversion. Otherwise, the conversion can be implicit.

## A.5.3 Constant expressions

A constant expression is an expression that can be evaluated at compile time and involves only int operands. (That's a slight simplification, but good enough for most purposes.) For example:

```
const int a = 2*3;
const int b = a+3;
```

Constant expressions are required in a few places, such as array bounds, case labels, enumerator initializers, and int template arguments. For example:

```
int var = 7;
```

```
switch (x) {
case 77: // OK
case a+2: // OK
case var: // error (var is not a constant expression)
// ...
}
```

## A.5.4 sizeof

In sizeof(x), x can be a type or an expression. If x is an expression, the value of sizeof(x) is the size of the resulting object. If x is a type, sizeof(x) is the size of an object of type x. Sizes are measured in bytes. By definition, sizeof(char)==1.

## A.5.5 Logical expressions

C++ provides logical operators for integer types:

| x&y | bitwise and of x and y |
| x|y | bitwise or of x and y |
| x^y | bitwise exclusive or of x and y |

| x&&y | logical and; returns true or false; evaluate y only if x is true |
| x||y | logical or; returns true or false; evaluate y only if x is false |

The bitwise operators do their operation on each bit of their operands, whereas the logical operators (&& and ||) treat a 0 as the value false and anything else as the value true. The definitions of the operations are:

| & | 0 | 1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |

| | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 1 |

| ^ | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 0 |

## A.5.6 new and delete

Memory on the free store (dynamic store, heap) is allocated using new and deallocated ("freed") using delete (for individual objects) or delete[] (for an array).

If memory is exhausted, new throws a bad_alloc exception. A successful new operation allocates at least 1 byte and returns a pointer to the allocated object. The type of object allocated is specified after new. For example:

```
int* p1 = new int; // allocate an (uninitialized) int
int* p2 = new int(7); // allocate an int initialized to 7
int* p3 = new int[100]; // allocate 100 (uninitialized) ints
// ...
delete p1; // deallocate individual object
delete p2;
delete[] p3; // deallocate array
```

If you allocate objects of a built-in type using new, they will not be initialized unless you specify an initializer. If you allocate objects of a class with a constructor using new, a constructor is called; the default constructor is called unless you specify an initializer (§17.4.4).

A delete invokes the destructor, if any, for its operand. Note that a destructor may be virtual (§A.12.3.1).

## A.5.7 Casts

There are four type-conversion operators:

| Expression | Description |
|---|---|
| x=dynamic_cast<D*>(p) | Try to convert v into a D* (may return 0). |
| x=dynamic_cast<D&>(*p) | Try to convert *p into a D& (may throw bad_cast). |
| x=static_cast<T>(v) | Convert v into a T if a T can be converted into v's type. |
| x=reinterpret_cast<T>(v) | Convert v into a T represented by the same bit pattern. |
| x=const_cast<T>(v) | Convert v into a T by adding or subtracting const. |
| x=T(v) | C-style cast: do any old cast. |
| x=T(v) | Functional cast: do any old cast. |

The dynamic cast is typically used for class hierarchy navigation where p is a pointer to a base class and D is derived from that base. It returns 0 if v is not a D*. If you want dynamic_cast to throw an exception (bad_cast) instead of returning 0, cast to a reference instead of to a pointer. The dynamic cast is the only cast that relies on run-time checking.

Static cast is used for “reasonably well-behaved conversions,” that is, where v could have been the result of an implicit conversion from a T; see §17.8.
