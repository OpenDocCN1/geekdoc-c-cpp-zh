
```cpp
enum class Printer_flags {
    acknowledge = 1,
    paper_empty = 2,
    busy = 4,
    out_of_black = 8,
    out_of_color = 16,
    //
};
```

The values for the Printer_flags enumerators are chosen so that they can be combined by bitwise operations. An enum is a user-defined type, so we can define the | and & operators for it (§3.2.1.1, Chapter 18). For example:

```cpp
constexpr Printer_flags operator|(Printer_flags a, Printer_flags b)
{
    return static_cast<Printer_flags>(static_cast<int>(a) | static_cast<int>(b));
}
```

```cpp
constexpr Printer_flags operator&(Printer_flags a, Printer_flags b)
{
    return static_cast<Printer_flags>(static_cast<int>(a) & static_cast<int>(b));
}
```

The explicit conversions are necessary because an enum class does not support implicit conversions.

Given these definitions of | and & for Printer_flags, we can write: void try_to_print(Printer_flags x)

```cpp
{
    if (x & Printer_flags::acknowledge) {
        // ...
    }
    else if (x & Printer_flags::busy) {
        // ...
    }
    else if (x & (Printer_flags::out_of_black | Printer_flags::out_of_color)) {
        // either we are out of black or we are out of color
        // ...
    }
    // ...
}
```

Section 8.4.1

enum classes 221

I defined operator|() and operator&() to be constexpr functions (§10.4, §12.1.6) because someone might want to use those operators in constant expressions. For example:

```cpp
void g(Printer_flags x)
{
    switch (x) {
    case Printer_flags::acknowledge:
        // ...
        break;
    case Printer_flags::busy:
        // ...
        break;
    case Printer_flags::out_of_black:
        // ...
        break;
    case Printer_flags::out_of_color:
        // ...
        break;
    case Printer_flags::out_of_black & Printer_flags::out_of_color:
        // we are out of black *and* out of color
        // ...
        break;
    }
    // ...
}
```

It is possible to declare an enum class without defining it (§6.3) until later. For example: enum class Color_code : char;

```cpp
// declaration
void foobar(Color_code* p); // use of declaration
// ...

enum class Color_code : char {
    // definition
    red, yellow, green, blue
};
```

ptg10564057

A value of integral type may be explicitly converted to an enumeration type. The result of such a conversion is undefined unless the value is within the range of the enumeration's underlying type.

For example:

```cpp
enum class Flag : char { x = 1, y = 2, z = 4, e = 8 };
Flag f0 {}; // f0 gets the default value 0
Flag f1 = 5;
// type error: 5 is not of type Flag
Flag f2 = Flag{5}; // error : no narrowing conversion to an enum class Flag
Flag f3 = static_cast<Flag>(5); // brute force
Flag f4 = static_cast<Flag>(999); // error : 999 is not a char value (maybe not caught)
```

The last assignments show why there is no implicit conversion from an integer to an enumeration; most integer values do not have a representation in a particular enumeration.

Structures, Unions, and Enumerations

Chapter 8

Each enumerator has an integer value. We can extract that value explicitly. For example: int i = static_cast<int>(Flag::y);

```cpp
// i becomes 2
```

```cpp
char c = static_cast<char>(Flag::e);
```

```cpp
// c becomes 8
```

The notion of a range of values for an enumeration differs from the enumeration notion in the Pascal family of languages. However, bit-manipulation examples that require values outside the set of enumerators to be well-defined (e.g., the Printer_flags example) have a long history in C and C++.

The sizeof an enum class is the sizeof of its underlying type. In particular, if the underlying type is not explicitly specified, the size is sizeof(int).

### 8.4.2 Plain enums

A “plain enum” is roughly what C++ offered before the enum classes were introduced, so you’ll find them in lots of C and C++98-style code. The enumerators of a plain enum are exported into the enum’s scope, and they implicitly convert to values of some integer type. Consider the examples from §8.4.1 with the “class” removed:

```cpp
enum Traffic_light { red, yellow, green };
```

```cpp
enum Warning { green, yellow, orange, red }; // fire alert levels
// error : two definitions of yellow (to the same value)
// error : two definitions of red (to different values)
Warning a1 = 7;
// error : no int->Warning conversion
int a2 = green;
// OK: green is in scope and converts to int
int a3 = Warning::green;
// OK: Warning->int conversion
Warning a4 = Warning::green;
// OK
void f(Traffic_light x)
{
    if (x == 9) { /* ... */ }
    // OK (but Traffic_light doesn't have a 9)
    ptg10564057
    if (x == red) { /* ... */ }
    // error : two reds in scope
    if (x == Warning::red) { /* ... */ }
    // OK (Ouch!)
    if (x == Traffic_light::red) { /* ... */ } // OK
}
```

We were “lucky” that defining red in two plain enumerations in a single scope saved us from hard-to-spot errors. Consider “cleaning up” the plain enums by disambiguating the enumerators (as is easily done in a small program but can be done only with great difficulty in a large one): enum Traffic_light { tl_red, tl_yellow, tl_green };

```cpp
enum Warning { green, yellow, orange, red }; // fire alert levels
```

Section 8.4.2

Plain enums

223

```cpp
void f(Traffic_light x)
{
    if (x == red) { /* ... */ }
    // OK (ouch!)
    if (x == Warning::red) { /* ... */ }
    // OK (ouch!)
    if (x == Traffic_light::red) { /* ... */ }
    // error : red is not a Traffic_light value
}
```

The compiler accepts the x==red, which is almost certainly a bug. The injection of names into an enclosing scope (as enums, but not enum classes or classes, do) is *namespace pollution* and can be a major problem in larger programs (Chapter 14).

You can specify the underlying type of a plain enumeration, just as you can for `enum` classes. If you do, you can declare the enumerations without defining them until later. For example: `enum Traffic_light : char { tl_red, tl_yellow, tl_green };`

```cpp
// underlying type is char
```

```cpp
enum Color_code : char;
```

```cpp
// declaration
```

```cpp
void foobar(Color_code* p); // use of declaration
```

```cpp
// ...
```

`enum Color_code : char { red, yellow, green, blue };` // definition If you don't specify the underlying type, you can't declare the `enum` without defining it, and its underlying type is determined by a relatively complicated algorithm: when all enumerators are non-negative, the range of the enumeration is [0:2^k-1] where 2^k is the smallest non-negative power of 2 for which all enumerators are within the range. If there are negative enumerators, the range is [-2^k:2^k-1]. This defines the smallest bit-field capable of holding the enumerator values using the conventional two's complement representation. For example:

```cpp
enum E1 { dark, light };
```

```cpp
// range 0:1
```

```cpp
enum E2 { a = 3, b = 9 };
```

```cpp
// range 0:15
```

```cpp
enum E3 { min = -10, max = 1000000 }; // range -1048576:1048575
```

The rule for explicit conversion of an integer to a plain **enum** is the same as for the **enum class** except that when there is no explicit underlying type, the result of such a conversion is undefined ptg10564057 unless the value is within the range of the enumeration. For example:

```cpp
enum Flag { x = 1, y = 2, z = 4, e = 8 };
// range 0:15
Flag f0 {}; // f0 gets the default value 0
Flag f1 = 5;
// type error: 5 is not of type Flag
```

```cpp
Flag f2 = Flag{5}; // error : no explicit conversion from int to Flag
Flag f2 = static_cast<Flag>(5); // OK: 5 is within the range of Flag
Flag f3 = static_cast<Flag>(z|e); // OK: 12 is within the range of Flag
Flag f4 = static_cast<Flag>(99); // undefined: 99 is not within the range of Flag
```

Because there is an implicit conversion from a plain **enum** to its underlying type, we don't need to define | to make this example work: z and e are converted to **int** so that z|e can be evaluated. The **sizeof** an enumeration is the **sizeof** its underlying type. If the underlying type isn't explicitly specified, it is some integral type that can hold its range and not larger than **sizeof(int)**, unless an enumerator cannot be represented as an **int** or as an **unsigned int**. For example, sizeof(E1) could be 1 or maybe 4 but not 8 on a machine where sizeof(int)==4.

Structures, Unions, and Enumerations

Chapter 8

### 8.4.3 Unnamed enums

A plain **enum** can be unnamed. For example:
