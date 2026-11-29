
- Enumeration constants. The purpose of an enumerated type is to associate a list of constants with each other. This is not to say the definition of an enumerated type containing a single enumeration constant should not occur, but this usage would be unusual. Enumeration constants share the same unvoiced developer bias as macro names—perceived efficiency.

- Objects initialized with the constant. This approach is advocated by some coding guideline documents for C++. The extent to which this is because an object declared with the const qualifier really is constant and a translator need not allocate storage for it, or because use of the preprocessor (often called the C preprocessor, as if it were not also in C++) is frowned on in the C++ community and is left to the reader to decide.

The enumeration constant versus macro name issue is discussed in detail elsewhere.

What name to choose? The constant 6.621E-34 illustrates another pitfall. Planck's constant is almost universally represented, within the physics community, using the letter h (a closely related constant is h, the reduced Planck constant). A developer might be tempted to make use of this idiom to name the value, perhaps even trying to find a way of using UCNs to obtain the appropriate h. The single letter h probably gives no more information than the value. The name PLANCK_CONSTANT is self-evident. The developer attitude—anybody who does not know what 6.621E-34 represents has no business reading the source—is not very productive or helpful.

Table 822.1: Occurrence of different kinds of constants (as a percentage of all tokens). Based on the visible form of the .c and .h files.

| Kind of Constant | .c files | .h files |
|---|---|---|
| character-constant | 0.16 | 0.06 |
| integer-constant | 6.70 | 20.79 |
| floating-constant | 0.02 | 0.20 |
| string-literal | 1.02 | 0.74 |

## Constraints

823 The value of a constant shall be in the range of representable values for its type.

## Commentary

This is something of a circular definition in that a constant's value is also used to determine its type. The lexical form of a constant is also a factor in determining which of a number of possible types it may take. An unsuffixed constant that is too large to be represented in the type `long long`, or a suffixed constant that is larger than the type with the greatest rank applicable to that suffix, violates this requirement (unless there is some extended integer type supported by the implementation into whose range the value falls).

It can be argued that all floating constants are in range if the implementation supports ±∞.

There is a similar constraint for enumeration constants

## C++

The C++ Standard has equivalent wording covering `integer-literals` (2.13.1p3), `character-literals` (2.13.2p3) and `floating-literals` (2.13.3p1). For `enumeration-literals` their type depends on the context in which the question is asked:

> Following the closing brace of an enum-specifier, each enumerator has the type of its enumeration. Prior to the closing brace, the type of each enumerator is the type of its initializing value.

The underlying type of an enumeration is an integral type that can represent all the enumerator values defined in the enumeration.

## Other Languages

Most languages have a similar requirement, even those supporting a single integer or floating type.

## Common Implementations

Some implementations use the string-to-integer conversions provided by the library, while others prefer the flexibility (and fuller control of error recovery) afforded by specially written code. Parker[1074] describes the minimal functionality required.

## Example

```
char ch = '\0\0\0\0\0';
float f_1 = 1e09999999999999999999999999999999999999999999999999;
float f_2 = 0e999999999999999999999999999999999999999999999999999;
float f_3 = 1e-999999999999999999999999999999999999999999999999999; /* Approximately zero. */
float f_4 = 0e-999999999999999999999999999999999999999999999999999; /* Exact zero. */
short s_1 = 9999999999999999999999999999999999999999999999999999;
short s_2 = 99999999999999999999999999999999 / 99999999999999999999999999999999;
```

The integer constant 1000000000000000000L would violate this constraint on an implementation that represented the type long long in 64 bits. The use of an L suffix precludes the constant being given the type unsigned long long

## Semantics

Each constant has a type, determined by its form and value, as detailed later, shall have a type and the value of a constant shall be in the range of representable values for its type.

## Commentary

- Just as there are different floating and integer object types, the possible types that constants may have is not limited to a single type.
- It is a constraint violation for a constant to occur during translation phase 7 without a type.
- The requirement that a constant be in the range of representable values for its type is a requirement on the implementation.
- The wording was changed by the response to DR #298.

## C++

The type of an integer literal depends on its form, value, and suffix.

The type of a floating literal is double unless explicitly specified by a suffix. The suffixes f and F specify float, the suffixes l and L specify long double.

There are no similar statements for the other kinds of literals, although C++ does support suffixes on the floating types. However, the syntactic form of string literals, character literals, and boolean literals determines their type.

## Coding Guidelines

The type of a constant, unlike object types, can vary between implementations. For instance, the integer constant 40000 can have either the type int or long int. The suffix on the integer constant 40000U only ensures that it has one of the listed unsigned integer types. The coding guideline issues associated with the possibility that the type of a constant can vary between implementations is discussed elsewhere.

## 6.4.4.1 Integer constants

```
825
integer-constant:
    decimal-constant integer-suffix_opt
    octal-constant integer-suffix_opt
    hexadecimal-constant integer-suffix_opt

decimal-constant:
    nonzero-digit
    decimal-constant digit

octal-constant:
    0
    octal-constant octal-digit

hexadecimal-constant:
    hexadecimal-prefix hexadecimal-digit
    hexadecimal-constant hexadecimal-digit

hexadecimal-prefix: one of
    0x 0X

nonzero-digit: one of
    1 2 3 4 5 6 7 8 9

octal-digit: one of
    0 1 2 3 4 5 6 7

hexadecimal-digit: one of
    0 1 2 3 4 5 6 7 8 9
    a b c d e f
    A B C D E F

integer-suffix:
    unsigned-suffix long-suffix_opt
    unsigned-suffix long-long-suffix
    long-suffix unsigned-suffix_opt
    long-long-suffix unsigned-suffix_opt

unsigned-suffix: one of
    u U

long-suffix: one of
    l L

long-long-suffix: one of
    ll LL
```

## Commentary

Integer constants are created in translation phase 7 when the preprocessing tokens pp-number are converted into tokens denoting various forms of constant. Integer-constants always denote positive values. The character sequence -1 consists of the two tokens { -, 1}, a constant expression.

An integer-suffix can be used to restrict the set of possible types the constant can have, it also specifies the lowest rank an integer constant may have (which for ll or LL leaves fewer further possibilities). The U, or u, suffix indicates that the integer constant is unsigned.

All translation time integer constants are nonnegative. The character sequence -1 consists of the token sequence unary minus followed by the decimal-constant 1. Support for translation time negative constants in the lexical grammar would create unjustified complexity by requiring lexers to disambiguate binary from unary operators used in, for instance: X-1.

## C90

Support for long-long-suffix and the nonterminal hexadecimal-prefix is new in C99.

## C++

The C++ syntax is identical to the C90 syntax. Support for long-long-suffix and the nonterminal hexadecimal-prefix is not available in C++.

## Common Implementations

Some implementations specify that the prefix 0b (or 0B) denotes an integer constant expressed in binary notation. Over the years the C Committee received a number of requests for such a suffix to be added to the C Standard. The Committee did not see sufficient utility for this suffix to be included in C99. The C embedded systems TR specifies h and H to denote the types short frac or short accum, and one of k, K, r, and R to denote a fixed-point type.

The IBM ILE C compiler[672] supports a packed decimal data type. The suffix d or D may be used to specify that a literal has this type. Microsoft C supports the suffixes i8, i16, i32, and i64 denoting integer constants having the types byte (an extension), short, int, and __int64, respectively.

## Other Languages

Although Ada supports integer constants having bases between 1 and 36 (e.g., 2#101 is the binary representation for 10#13), few other languages support the use of suffixes. Ada also supports the use of underscores within an integer-constant to make the value more readable.

## Coding Guidelines

A study by Brysbaert[174] found that the time taken for a person to process an Arabic integer between 1 and 99 was a function of the logarithm of its magnitude, the frequency of the number (based on various estimates of its frequency of occurrence in everyday life; see Dorogovtsev et al[573] for measurements of numbers appearing in web pages), and sometimes the number of syllables in the spoken form of the value. Subject response times varied from approximately 300 ms for values close to zero, to approximately 550 ms for values in the nineties.

Experience shows that the long-suffix l is often visually confused with the nonzero-digit 1.

| Cg 825.1 |
| --- |
| If a long-suffix is required, only the form l shall be used. |

| Cg 825.2 |
| --- |
| If a long-long-suffix is required, only the form LL shall be used. |

constant types As previously pointed out, constants appearing in the visible form of the source often signify some quantity with real world semantics attached to it. However, uses of the integer constants 0 and 1 in the visible source often have no special semantic associations associated with their usage. They also represent a significant percentage of the total number of integer constants in a source code (see Figure 825.1). The frequency of occurrence of these values (most RISC processors dedicate a single register to permanently hold the value zero) comes about through commonly seen program operations. These operations include: code to count the number of occurrences of entities, or that contain loops, or index the previous or next element of an array (not that 0 or 1 could not also have similar semantic meaning to other constant values). A blanket recommendation that all integer constants be represented in the visible source by symbolic names fails to take into account that a large percentage of the integer constants used in programs have no special
