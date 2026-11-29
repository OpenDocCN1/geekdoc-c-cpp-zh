
If no suffix is provided, the compiler gives an integer literal a suitable type based on its value and the implementation's integer sizes (§6.2.4.2).

It is a good idea to limit the use of nonobvious constants to a few well-commented const (§7.5), constexpr (§10.4), and enumerator (§8.4) initializers.

## 6.2.4.2 Types of Integer Literals

In general, the type of an integer literal depends on its form, value, and suffix:

- If it is decimal and has no suffix, it has the first of these types in which its value can be represented: int, long int, long long int.
- If it is octal or hexadecimal and has no suffix, it has the first of these types in which its value can be represented: int, unsigned int, long int, unsigned long int, long long int, unsigned long long int.
- If it is suffixed by u or U, its type is the first of these types in which its value can be represented: unsigned int, unsigned long int, unsigned long long int.
- If it is decimal and suffixed by l or L, its type is the first of these types in which its value can be represented: long int, long long int.
- If it is octal or hexadecimal and suffixed by l or L, its type is the first of these types in which its value can be represented: long int, unsigned long int, long long int, unsigned long long int.
- If it is suffixed by ul, uL, Ul, UL, lu, lU, Lu, or LU, its type is the first of these types in which its value can be represented: unsigned long int, unsigned long long int.
- If it is decimal and is suffixed by ll or LL, its type is long long int.
- If it is octal or hexadecimal and is suffixed by ll or LL, its type is the first of these types in which its value can be represented: long long int, unsigned long long int.
- If it is suffixed by llu, lLu, llU, LLU, lluLL, uLL, or ULL, its type is unsigned long long int.

For example, 100000 is of type int on a machine with 32-bit ints but a machine with 16-bit ints and 32-bit longs. Similarly, 0XA000 is of type int on a machine with 32-bit ints but of type unsigned int on a machine with 16-bit ints. These implementation dependencies can be avoided by using suffixes: 100000L is of type long int on all machines and 0XA000U is of type unsigned int on all machines.

## 6.2.5 Floating-Point Types

The floating-point types represent floating-point numbers. A floating-point number is an approximation of a real number represented in a fixed amount of memory. There are three floating-point types: float (single-precision), double (double-precision), and long double (extended-precision).

The exact meaning of single-, double-, and extended-precision is implementation-defined. Choosing the right precision for a problem where the choice matters requires significant understanding of floating-point computation. If you don't have that understanding, get advice, take the time to learn, or use double and hope for the best.

### 6.2.5.1 Floating-Point Literals

By default, a floating-point literal is of type double. Again, a compiler ought to warn about floating-point literals that are too large to be represented. Here are some floating-point literals:

1.23  .23  0.23  1.  1.0  1.2e10  1.23e-15

Note that a space cannot occur in the middle of a floating-point literal. For example, 65.43 e-21 is not a floating-point literal but rather four separate lexical tokens (causing a syntax error:

65.43  e  -  21

If you want a floating-point literal of type float, you can define one using the suffix f or F:

3.14159265f  2.0f  2.997925f  2.9e-3f

If you want a floating-point literal of type long double, you can define one using the suffix l or L:

3.14159265L  2.0L  2.997925L  2.9e-3L

## 6.2.6 Prefixes and Suffixes

There is a minor zoo of suffixes indicating types of literals and also a few prefixes:

| Notation | Kind | Meaning | Example | Reference | ISO |
|---|---|---|---|---|---|
| 0 | prefix | octal | 0776 | §6.2.4.1 | §iso.2.14.2 |
| 0x 0X | prefix | hexadecimal | 0Xff | §6.2.4.1 | §iso.2.14.2 |
| u U | suffix | unsigned | 10u | §6.2.4.1 | §iso.2.14.2 |
| l L | suffix | long | 200000L | §6.2.4.1 | §iso.2.14.2 |
| ll LL | suffix | long long | 2000000LL | §6.2.4.1 | §iso.2.14.2 |
| f F | suffix | float | 10f | §6.2.5.1 | §iso.2.14.4 |
| e E | infix | floating-point | 10e-4 | §6.2.5.1 | §iso.2.14.4 |
| . | infix | floating-point | 12.3 | §6.2.5.1 | §iso.2.14.4 |
| ' | prefix | char | 'c' | §6.2.3.2 | §iso.2.14.3 |
| u' | prefix | char16_t | u'c' | §6.2.3.2 | §iso.2.14.3 |
| U' | prefix | char32_t | U'c' | §6.2.3.2 | §iso.2.14.3 |
| L' | prefix | wchar_t | L'c' | §6.2.3.2 | §iso.2.14.3 |
| " | prefix | string | "mess" | §7.3.2 | §iso.2.14.5 |
| R" | prefix | raw string | R"(b)" | §7.3.2.1 | §iso.2.14.5 |
| u8" u8R" | prefix | UTF-8 string | u8"foo" | §7.3.2.2 | §iso.2.14.5 |
| u" uR" | prefix | UTF-16 string | u"foo" | §7.3.2.2 | §iso.2.14.5 |
| U" UR" | prefix | UTF-32 string | U"foo" | §7.3.2.2 | §iso.2.14.5 |
| L" LR" | prefix | wchar_t string | L"foo" | §7.3.2.2 | §iso.2.14.5 |

Note that “string” here means “string literal” (§7.3.2) rather than “of type std::string.”

Obviously, we could also consider . and e as infix and R" and u8" as the first part of a set of delimiters. However, I consider the nomenclature less important than giving an overview of the bewildering variety of literals.

The suffixes l and L can be combined with the suffixes u and U to express unsigned long types.

For example:

- 1LU // unsigned long
- 2UL // unsigned long
- 3ULL // unsigned long long
- 4LLU // unsigned long long
- 5LU // error

The suffixes `l` and `L` can be used for floating-point literals to express `long double`. For example:

- 1L // long int
- 1.0L // long double

Combinations of `R`, `L`, and `u` prefixes are allowed, for example, `uR"(foo(bar))"`. Note the dramatic difference in the meaning of a `U` prefix for a character (`unsigned`) and for a string UTF-32 encoding (§7.3.2.2).

In addition, a user can define new suffixes for user-defined types. For example, by defining a user-defined literal operator (§19.2.6), we can get

- "foo bar"s // a literal of type std::string
- 123_km // a literal of type Distance

Suffixes not starting with `_` are reserved for the standard library.

## 6.2.7 void

The type `void` is syntactically a fundamental type. It can, however, be used only as part of a more complicated type; there are no objects of type `void`. It is used either to specify that a function does not return a value or as the base type for pointers to objects of unknown type. For example:

```
void x; // error: there are no void objects
void& r; // error: there are no references to void
void f(); // function f() does not return a value (§12.1.4)
void* pv; // pointer to object of unknown type (§7.2.1)
```

When declaring a function, you must specify the type of the value returned. Logically, you would expect to be able to indicate that a function didn't return a value by omitting the return type. However, that would make a mess of the grammar (§iso.A). Consequently, `void` is used as a "pseudo return type" to indicate that a function doesn't return a value.

## 6.2.8 Sizes

Some of the aspects of C++'s fundamental types, such as the size of an `int`, are implementation-defined (§6.1). I point out these dependencies and often recommend avoiding them or taking steps to minimize their impact. Why should you bother? People who program on a variety of systems or use a variety of compilers care a lot because if they don't, they are forced to waste time finding and fixing obscure bugs. People who claim they don't care about portability usually do so because they use only a single system and feel they can afford the attitude that "the language is what my compiler implements." This is a narrow and shortsighted view. If your program is a success, it will be ported, so someone will have to find and fix problems related to implementation-dependent features. In addition, programs often need to be compiled with other compilers for the same system, and even a future release of your favorite compiler may do some things differently from the current
