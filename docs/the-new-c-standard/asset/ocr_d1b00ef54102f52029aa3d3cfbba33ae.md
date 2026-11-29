# Usage

Usage information on the cast operator is given elsewhere (see Table 1134.1).

Table 653.1: Occurrence of implicit conversions (as a percentage of all implicit conversions; an _ prefix indicates a literal operand). Based on the translated form of this book's benchmark programs.

| Converted to | Converted from | % | Converted to | Converted from | % |
|---|---|---|---|---|---|
| ( unsigned char ) | int | 33.0 | ( unsigned int ) | unsigned short | 1.9 |
| ( unsigned short ) | _int | 17.7 | ( unsigned long ) | _int | 1.8 |
| ( other types ) | other types | 11.3 | ( unsigned long ) | int | 1.7 |
| ( short ) | _int | 7.6 | ( short ) | _int | 1.7 |
| ( unsigned int ) | _int | 5.1 | ( enum ) | int | 1.3 |
| ( ptr-to ) | ptr-to | 4.7 | ( unsigned int ) | int | 1.2 |
| ( char ) | _int | 3.6 | ( int ) | char | 1.2 |
| ( ptr-to ) | _ptr-to | 2.9 | ( int ) | enum | 1.0 |
| ( int ) | unsigned char | 2.3 | | | |

This subclause specifies the result required from such an *implicit conversion*, as well as those that result from a cast operation (an *explicit conversion*).

implicit conversion
explicit conversion

# Commentary

This defines the terms *implicit conversion* and *explicit conversion*. The commonly used developer term for *implicit conversion* is *implicit cast* (a term that is not defined by the standard).

# C++

The C++ Standard defines a set of implicit and explicit conversions. Declarations contained in library headers also contain constructs that can cause implicit conversions (through the declaration of constructors) and support additional explicit conversions—for instance, the complex class.

The C++ language differs from C in that the set of implicit conversions is not fixed. It is also possible for user-declared declarations to create additional implicit and explicit conversions.

# Other Languages

Most languages have some form of implicit conversions. Strongly typed languages tend to minimize the number of implicit conversions. Other languages (e.g., APL, Basic, Perl, and PL/1) go out of their way to provide every possible form of implicit conversions. PL/1 became famous for the extent to which it would go to convert operands that had mismatched types. Some languages use the term *coercion*, not conversion. A value is said to be *coerced* from one type to another.

# Coding Guidelines

Although translators do not treat implicit conversions any different from explicit conversions, developers and static analysis tools often treat them differently. The appearance of an explicit construct is given greater weight than its nonappearance (although an operation might still be performed). It is often assumed that an explicit conversion indicates that its consequences are fully known to the person who wrote it, and that subsequent readers will also comprehend its consequences (an implicit conversion is not usually afforded such a status). The possibility that subsequent modifications to the source may have changed the intended behavior of the explicit conversion, or that the developer may not have only had a limited grasp of the effects of the conversion (but just happened to work for an operation that enforces a *no implicit conversion* guideline), is not usually considered.

The issues involved in conversions between integer types is discussed elsewhere. The following example highlights some of the issues:

signed and unsigned integer
corresponding unsigned integer

```
```
1    #if MACHINE_
2    typedef unsigned int X;
```
```