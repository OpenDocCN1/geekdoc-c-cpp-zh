
- long double
- __Bool

- float _Complex
- double _Complex
- long double _Complex
- float _Imaginary
- double _Imaginary
- long double _Imaginary
- struct or union specifier
- enum specifier
- typedef name

### Commentary

The keyword `signed` can only make a difference to the type in two cases (depending on implementation-defined behavior it may not make any difference), (1) when it appears with `char`, and (2) when it appears in the declaration of a bit-field. However, support for its use creates a symmetry with the keyword `unsigned`.

> Some pre-C89 implementations allowed type specifiers to be added to a type defined using `typedef`. Thus
>
> `typedef short int small;`
> `unsigned small x;`
>
> would give x the type `unsigned short int`. The C89 Committee decided that since this interpretation may be difficult to provide in many implementations, and since it defeats much of the utility of `typedef` as a data abstraction mechanism, such type modifications are invalid.

The wording was changed by the response to DR #207.

### C90

Support for the following is new in C99:

- `long long`, `signed long long`, `long long int`, or `signed long long int`
- `unsigned long long`, or `unsigned long long int`
- `_Bool`
- `float _Complex`
- `double _Complex`
- `long double _Complex`

Support for the no type specifiers set, in the `int`, `signed`, `signed int` list has been removed in C99.

```
extern x; /* strictly conforming C90 */
const y; /* constraint violation C99 */
/* strictly conforming C90 */
z; /* constraint violation C99 */
/* strictly conforming C90 */
/* constraint violation C99 */
f(); /* strictly conforming C90 */
/* constraint violation C99 */
```

### C++

The list of combinations, given above as being new in C99 are not supported by C++. Like C99, the C++ Standard does not require a translator to provide an implicit function declaration returning int (footnote 80) being supplied for a missing type specifier.

### Other Languages

Most languages use only one sequence of tokens to represent a given type and have a relatively small number of different integer types (often only one). Cobol allows the number of digits used in the representation of decimal types to be specified and many Fortran implementations support more than one integer type. Languages that support integer subranges allow millions of integer types to be defined, although implementations invariably map these to the same underlying representations that are used by C implementations. PL/1 uses a precision specifier rather than keywords to indicate the number of bits (or digits) in various types (e.g., BINARY(16) specifies a binary (integer) type represented in nine bits).

### Common Implementations

Support for long long existed in some vendors implementations for a number of years before C99 was ratified. The set short double was supported as a synonym for float in a few prestandard implementations. Some implementations continue to support this set for backwards compatibility.

Table 1382.1: Occurrence of type-specifier sequences (as a percentage of all type specifier sequences; cut-off below 0.1%). Based on the visible form of the .c files.

| Type Specifier Sequence | % | Type Specifier Sequence | % |
|---|---|---|---|
| int | 39.9 | long | 2.2 |
| void | 24.3 | unsigned | 1.6 |
| char | 15.6 | unsigned short | 0.9 |
| unsigned long | 6.2 | float | 0.6 |
| unsigned int | 4.0 | short | 0.5 |
| unsigned char | 3.4 | double | 0.5 |

The type specifiers _Complex and _Imaginary shall not be used if the implementation does not provide these complex types, 102)

### Commentary

This is a constraint that depends on a feature being available in the implementation being used. The wording was changed by the response to DR #207.

### C90

Support for this type specifier is new in C99.

### C++

Support for these type specifiers is new in C99 and are not specified as such in the C++ Standard. The header <complex> defines template classes and associated operations whose behavior provides the same functionality as that provided, in C, for objects declared to have type _Complex. There are no equivalent definitions for _Imaginary.

### Other Languages

Cobol and Fortran (77) support optional type specifiers. Only a few languages support complex types.

### Coding Guidelines

Source code that uses the specifier _Complex or _Imaginary has a dependence on implementations providing the necessary support. Translating source code containing one of these type specifiers, using an implementation that does not support them, will result in a diagnostic being issued. The behavior is either defined, or a diagnostic is issued. There is no benefit from having a guideline recommendation.

### Semantics

1384 Specifiers for structures, unions, and enumerations are discussed in 6.7.2.1 through 6.7.2.3.

### Commentary

See subclause 6.7.2.1 through 6.7.2.3 for the discussion.

1385 Declarations of typedef names are discussed in 6.7.7.

### Commentary

See subclause 6.7.7 for the discussion.

1386 The characteristics of the other types are discussed in 6.2.5.

### Commentary

See subclause 6.2.5 for the discussion.

1387 Each of the comma-separated sets designates the same type, except that for bit-fields, it is implementation-defined whether the specifier int designates the same type as signed int or the same type as unsigned int.

### Commentary

That is, the sets appearing on the same line designate the same type. The treatment of bit-field types is not quite the same as the treatment of character types, although it has been influenced by similar historical factors (variations between early implementations). While an int bit-field is the same type as either the signed or unsigned forms, the type char is a different type from the signed and unsigned character types (although it is capable of representing the same range of values as one of them).

C90 Each of the above comma-separated sets designates the same type, except that for bit-fields, the type signed int (or signed) may differ from int (or no type specifiers).

### C++

Rather than giving a set of possibilities, the C++ Standard lists each combination of specifiers and its associated type (Table 7).

### Other Languages

Languages that offer some mechanism for controlling the number of storage bits allocated to an object, do not usually allow that mechanism to change the underlying type of the object.

### Common Implementations

Many translators support an option that enables the developer to control how this choice is made.

### Coding Guidelines

Most operands having a bit-field type promote to the type int. The only bit-field type that does not is one declared with the type specifier unsigned int, using a width that is the same as that of the type unsigned int (which can occur in source designed to be ported to a variety of architectures through the use of macros to define the field width). While occurrences of operands having a bit-field type may promote to int, the underlying value representation supports a limited range of values. It is possible that translating the same source using different implementations will result in a dramatic change in the range of representable values (in the case of signed to unsigned, negative values being unrepresentable).

The declaration of a bit-field type shall always include one of the type specifiers signed or unsigned.

(102-104) Implementations are not required to provide imaginary types. Freestanding implementations are not required to provide complex types.

### Commentary

Complex types are one of many features a freestanding implementation does not have to provide. Not being able to accept a program that uses such types does not affect such an implementation's conformance status.

The wording was changed by the response to DR #207.

### C90

Support for complex types is new in C99.

### C++

There is no specification for imaginary types (in the <complex> header or otherwise) in the C++ Standard.

Forward references: enumeration specifiers (6.7.2.2), structure and union specifiers (6.7.2.1), tags (6.7.2.3), type definitions (6.7.7).

## 6.7.2.1 Structure and union specifiers

```
struct-or-union-specifier:
    struct-or-union identifier_opt { struct-declaration-list }
    struct-or-union identifier
struct-or-union:
    struct
    union
struct-declaration-list:
    struct-declaration
    struct-declaration-list struct-declaration
struct-declaration:
    specifier-qualifier-list struct-declarator-list ;
specifier-qualifier-list:
    type-specifier specifier-qualifier-list_opt
    type-qualifier specifier-qualifier-list_opt
struct-declarator-list:
    struct-declarator
    struct-declarator-list , struct-declarator
struct-declarator:
    declarator
    declarator_opt : constant-expression
```

### Commentary

The use of { and } to delimit the sequence of members is consistent with them being used to delimit the sequence of statements in a compound statement.

### C++

The C++ Standard uses the general term class to refer to these constructs. This usage is also reflected in naming of the nonterminals in the C++ syntax. The production struct-or-union is known as class-key in C++ and also includes the keyword class. The form that omits the brace enclosed list of members is known as an elaborated-type-specifier (7.15.3) in C++.
