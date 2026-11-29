
### 10.5.2.2 Floating-Point Conversions

A floating-point value can be converted to another floating-point type. If the source value can be exactly represented in the destination type, the result is the original numeric value. If the source value is between two adjacent destination values, the result is one of those values. Otherwise, the behavior is undefined. For example:

```cpp
float f1 = FLT_MAX;        // largest float value
double d = f1;             // OK: d == f1

double d2 = DBL_MAX;       // largest double value
float f2 = d2;             // undefined if FLT_MAX<DBL_MAX

long double ld = d2;       // OK: ld = d2
long double ld2 = numeric_limits<long double>::max();
double d3 = ld2;           // undefined if sizeof(long double)>sizeof(double)
```

DBL_MAX and FLT_MAX are defined in <climits>; numeric_limits is defined in <limits> (§40.2).

### 10.5.2.3 Pointer and Reference Conversions

Any pointer to an object type can be implicitly converted to a void* (§7.2.1). A pointer (reference) to a derived class can be implicitly converted to a pointer (reference) to an accessible and unambiguous base (§20.2). Note that a pointer to function or a pointer to member cannot be implicitly converted to a void*.

A constant expression (§10.4) that evaluates to 0 can be implicitly converted to a null pointer of any pointer type. Similarly, a constant expression that evaluates to 0 can be implicitly converted to a pointer-to-member type (§20.6). For example:

```cpp
int* p = (1+2)*(2-(1-1));   // OK, but weird
```

Prefer nullptr (§7.2.2).

A T* can be implicitly converted to a const T* (§7.5). Similarly, a T& can be implicitly converted to a const T&.

### 10.5.2.4 Pointer-to-Member Conversions

Pointers and references to members can be implicitly converted as described in §20.6.3.

### 10.5.2.5 Boolean Conversions

Pointer, integral, and floating-point values can be implicitly converted to bool (§6.2.2). A nonzero value converts to true; a zero value converts to false. For example:

```cpp
void f(int* p, int i)
{
    bool is_not_zero = p;       // true if p!=0
    bool b2 = i;                // true if i!=0
    // ...
}
```

The pointer-to-bool conversion is useful in conditions, but confusing elsewhere:

```cpp
void f(int);
void fb(bool);

void ff(int* p, int* q)
{
    if (p) do_something(p);        // OK
    if (q!=nullptr) do_something(q); // OK, but verbose
    // ...
    int i = p;                     // error: no pointer to int conversion
    fb(p);                         // OK: pointer to bool conversion (surprise!?)
}
```

Hope for a compiler warning for fb(p).

### 10.5.2.6 Floating-Integral Conversions

When a floating-point value is converted to an integer value, the fractional part is discarded. In other words, conversion from a floating-point type to an integer type truncates. For example, the value of int(1.6) is 1. The behavior is undefined if the truncated value cannot be represented in the destination type. For example:

```cpp
int i = 2.7;            // i becomes 2
char b = 2000.7;        // undefined for 8-bit chars: 2000 cannot be represented as an 8-bit char
```

Conversions from integer to floating types are as mathematically correct as the hardware allows. Loss of precision occurs if an integral value cannot be represented exactly as a value of the floating type. For example:

```cpp
int i = float(1234567890);
```

On a machine where both ints and floats are represented using 32 bits, the value of i is 1234567936.

Clearly, it is best to avoid potentially value-destroying implicit conversions. In fact, compilers can detect and warn against some obviously dangerous conversions, such as floating to integral and long int to char. However, general compile-time detection is impractical, so the programmer must be careful. When “being careful” isn’t enough, the programmer can insert explicit checks. For example:

```cpp
char checked_cast(int i)
{
    char c = i;      // warning: not portable (§10.5.2.1)
    if (i != c) throw std::runtime_error("Int-to-char check failed");
    return c;
}

void my_code(int i)
{
    char c = checked_cast(i);
    // ...
}
```

A more general technique for expressing checked conversions is presented in §25.2.5.1.

To truncate in a way that is guaranteed to be portable requires the use of `numeric_limits` (§40.2). In initializations, truncation can be avoided by using the `{}`-initializer notation (§6.3.5).

### 10.5.3 Usual Arithmetic Conversions

These conversions are performed on the operands of a binary operator to bring them to a common type, which is then used as the type of the result:

- [1] If either operand is of type `long double`, the other is converted to `long double`.
  - Otherwise, if either operand is `double`, the other is converted to `double`.
  - Otherwise, if either operand is `float`, the other is converted to `float`.
  - Otherwise, integral promotions (§10.5.1) are performed on both operands.
- [2] Otherwise, if either operand is `unsigned long long`, the other is converted to `unsigned long long`.
  - Otherwise, if one operand is a `long long int` and the other is an `unsigned long int`, then if a `long long int` can represent all the values of an `unsigned long int`, the `unsigned long int` is converted to a `long long int`; otherwise, both operands are converted to `unsigned long long int`.
  - Otherwise, if one operand is a `long int` and the other is an `unsigned int`, then if a `long int` can represent all the values of an `unsigned int`, the `unsigned int` is converted to a `long int`; otherwise, both operands are converted to `unsigned long int`.
  - Otherwise, if either operand is `long`, the other is converted to `long`.
  - Otherwise, if either operand is `unsigned`, the other is converted to `unsigned`.
  - Otherwise, both operands are `int`.

These rules make the result of converting an unsigned integer to a signed one of possibly larger size implementation-defined. That is yet another reason to avoid mixing unsigned and signed integers.

### 10.6 Advice

- [1] Prefer the standard library to other libraries and to “handcrafted code”; §10.2.8.
- [2] Use character-level input only when you have to; §10.2.3.
- [3] When reading, always consider ill-formed input; §10.2.3.
- [4] Prefer suitable abstractions (classes, algorithms, etc.) to direct use of language features (e.g., `ints`, statements); §10.2.8.
- [5] Avoid complicated expressions; §10.3.3.
- [6] If in doubt about operator precedence, parenthesize; §10.3.3.
- [7] Avoid expressions with undefined order of evaluation; §10.3.2.
- [8] Avoid narrowing conversions; §10.5.2.
- [9] Define symbolic constants to avoid “magic constants”; §10.4.1.
- [10] Avoid narrowing conversions; §10.5.2.

This page intentionally left blank

## 11 Select Operations

> *When someone says*
> *"I want a programming language in which*
> *I need only say what I wish done,"*
> *give him a lollipop.*
> — Alan Perlis

- Etc. Operators
  - Logical Operators; Bitwise Logical Operators; Conditional Expressions; Increment and Decrement
- Free Store
  - Memory Management; Arrays; Getting Memory Space; Overloading new
- Lists
  - Implementation Model; Qualified Lists; Unqualified Lists
- Lambda Expressions
  - Implementation Model; Alternatives to Lambdas; Capture; Call and Return; The Type of a Lambda
- Explicit Type Conversion
  - Construction; Named Casts; C-Style Cast; Function-Style Cast
- Advice

### 11.1 Etc. Operators

This section examines a mixed bag of simple operators: logical operators (&&, ||, and !), bitwise logical operators (&, |, ^, <<, and >>), conditional expressions (?:), and increment and decrement operators (++ and --). They have little in common beyond their details not fitting elsewhere in the discussions of operators.
