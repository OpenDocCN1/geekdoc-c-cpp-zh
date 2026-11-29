
Arithmetic involving hexadecimal constants differs from that involving decimal constants in that developers will have had much less experience in performing it. The results of the Logan and Klapp study show that the only way for developers to achieve the same level of proficiency is to commit the hexadecimal addition table to memory. Whether the cost of this time investment has a worthwhile benefit is unknown.

## Table 8.30.1: Occurrence of hexadecimal-constants containing a given number of digits (as a percentage of all such constants). Based on the visible form of the .c files.

| Digits | Occurrence | Digits | Occurrence | Digits | Occurrence | Digits | Occurrence |
|---|---|---|---|---|---|---|---|
| 0 | 0.003 | 5 | 0.467 | 10 | 0.005 | 15 | 0.000 |
| 1 | 1.092 | 6 | 0.226 | 11 | 0.001 | 16 | 0.209 |
| 2 | 59.406 | 7 | 0.061 | 12 | 0.001 | | |
| 3 | 1.157 | 8 | 2.912 | 13 | 0.000 | | |
| 4 | 34.449 | 9 | 0.010 | 14 | 0.000 | | |

## Semantics

### 831 The value of a decimal constant is computed base 10;

### Commentary

C supports the representation of constants in the base chosen by evolution on planet Earth.

### 832 that of an octal constant, base 8;

### Commentary

The C language requires the use of binary representation for the integer types. The use of both base 8 and base 16 visual representations of binary information has been found to be generally more efficient, for people, than using a binary representation. Developers continue to debate the merits of one base over another. Both experience with using one particular base and the kind of application domain affect preferences.

### unsigned integer types and their representations

### 833 that of a hexadecimal constant, base 16.

### Commentary

The correct Latin prefix is sex, giving sexdecimal. It has been claimed that this term was considered too racy by IBM who adopted hexadecimal (hex is the equivalent Greek prefix, the Latin decimal being retained) in the 1960s to replace it (the term was used in 1952 by Carl-Eric Froenberg in a set of conversion tables).

### 834 The lexically first digit is the most significant.

### Commentary

The Arabic digits in a constant could be read in any order. In Arabic, words and digits are read/written right-to-left (least significant to most significant in the case of numbers). The order in which Arabic numerals are written was exactly copied by medieval scholars, except that they interpreted them using the left-to-right order used in European languages.

### 835 The type of an integer constant is the first of the corresponding list in which its value can be represented.

### Commentary

This list only applies to those pp-numbers that are converted to integer-constant tokens as part of translation phase 7. Integer constants in #if preprocessor directives always have type intmax_t, or uintmax_t (in C90 they had type long or unsigned long).

- integer constant type first in list
- translation phase 7

## Other Languages

In Java integer constants have type `int` unless they are suffixed with `l`, or `L`, in which case they have type `long`. Many languages have a single integer type, which is also the type of all integer constants.

## Coding Guidelines

The type of an integer constant may depend on the characteristics of the host on which the program executes and the form used to express its value. For instance, the integer constant 40000 may have the type `int` or `long int` (depending on whether `int` is represented in more than 16 bits, or in just 16 bits). The hexadecimal constant 0x9C40 (40000 decimal) may have type `int` or `unsigned int` (depending on whether the `int` is represented in more than 16 bits, or in just 16 bits).

For objects having an integer type there is a guideline recommending that a single integer type always be used (the type `int`). However, integer constants never have a type whose rank is less than `int` and so the developer issues associated with the integer promotions do not apply. It makes no sense for a coding guideline to recommend against the use of an `integer-constant` whose value is not representable in the type `int` (a developer is unlikely to use such a value without the application requiring it).

The possibility that the type of an integer constant can vary between implementations and platforms creates a portability cost. There is also the potential for incorrect developer assumptions about the type of an integer constant, leading to additional maintenance costs. The specification of a guideline recommendation is complicated by the fact that C does not support a suffix that specifies the type `int` (or its corresponding unsigned version). This means it is not possible to specify that a constant, such as 40000, has type `int` and expect a diagnostic to appear when using a translator that gives it the type `long`.

- **Cg 835.1** An unsuffixed `integer-constant` having a value greater than 32767 shall be treated, for the purposes of these guideline recommendations, as if its lexical form included a suffix specifying the type `int`.

An integer constant containing a suffix is generally taken as a statement of intent by the developer. A suffixed integer constant that is immediately converted to another type is suspicious.

- **Cg 835.2** An integer constant containing a suffix shall not be immediately converted to another type.
- **Dev 835.2** The use of a macro defined in a system header may be immediately cast to another type.
- **Dev 835.2** The use of a macro defined in a developer written system header may be immediately cast to another type, independent of how the macro is implemented.
- **Dev 835.2** If the body of a macro may convert, to an integer type, one of the parameters of that macro definition.
- **Dev 835.2** If the range of values supported by the type `unsigned short`, or `unsigned char`, is the same as that supported by `unsigned int`, an integer constant containing an unsigned suffix may be converted to those types.

Is there anything to be gained from recommending that integer constants less than 32767 be suffixed rather than implicitly converted to another type? The original type of such an integer constant is obvious to the reader and a conversion to a type for which the standard provides a suffix will not change its value; the real issue is developer expectation. Expectation can become involved through the semantics of what the constant represents. For instance, a program that manipulates values associated with the ISO 10646 Standard may store these values in objects that always have type `unsigned int`. This usage can lead to developers learning (implicitly or explicitly) that objects manipulating these semantic quantities have type `unsigned int`, creating an expectation that all such quantities have this type. Expectations on the sign of an operand can show up as a difference between actual and expected behavior; for instance, the following expression checks if any bits outside of the least significant octet are set: `-F00_char > 0x00ff`. It only works if the left operand has an unsigned type. (If it has a signed type, setting the most significant bit will cause the result to be negative.) If the identifier F00_char is a macro whose body is a constant integer having a signed type, developer expectations will not have been met.

In those cases where developers have expectations of an operand having a particular type, use of a suffix can help ensure that this expectation is met. If the integer constant appears in the visible source at the point its value is used, developers can immediately deduce its type. An integer constant in the body of a macro definition or as an argument in a macro invocation are the two circumstances where type information is not immediately apparent to readers of the source. (The integer constant is likely to be widely separated from its point of use in an expression.)

The disadvantage of specifying a suffix on an integer constant because of the context in which it is used is that the applicable type may change. The issues involved with implicit conversion versus explicit conversion are discussed elsewhere. An explicit cast, using a typedef name rather than a suffix, is more flexible in this regard.

Use of a suffix not defined by the standard, but provided by the implementation, is making use of an extension. Does this usage fall within the guideline recommendation dealing with use of extensions, or is it sufficiently useful that a deviation should be made for it? Suffixes are a means for the developer to specify type information on integer constants. Any construct that enables the developer to provide more information is usually to be encouraged. While there are advantages to this usage, at the time of this writing insufficient experience is available on the use of suffixes to know whether the advantages outweigh the disadvantages. A deviation against the guideline recommendation might be applicable in some cases.

- **Dev 95.1** Any integer constant suffix supported by an implementation may be used.

## Table 835.1: Occurrence of integer-constants having a particular type (as a percentage of all such constants; with the type denoted by any suffix taken into account) when using two possible representations of the type int (i.e., 16- and 32-bit). Based on the visible form of the .c and .h files.

| Type | 16-bit int | 32-bit int |
|---|---|---|
| int | 94.117 | 99.271 |
| unsigned int | 3.493 | 0.414 |
| long | 1.805 | 0.118 |
| unsigned long | 0.557 | 0.138 |
| other-types | 0.029 | 0.059 |
