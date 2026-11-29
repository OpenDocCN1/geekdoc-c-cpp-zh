
## 6.2.5 Types

The incentive for vendors to use these spellings is that they can claim their extensions have been added in a standards-conforming way. What do developers gain from it? Existing code is less likely to be broken (because it is not supposed to use these spellings) and the Committee continues to have the option of using nonreserved words in future language enhancements (the Committee never makes extensions).

### C90

The C90 Standard did not go into this level of detail on implementation extensions.

### C++

The C++ Standard does not say anything about how an implementation might go about adding additional keywords. However, it does list a set of names that is always reserved for the implementation (17.4.3.1.2).

### Other Languages

Most languages say nothing about possible extensions to themselves, perhaps in the hope that there will not be any such extensions. Those that do rarely specify a list of reserved identifiers.

### Common Implementations

Suggestions about the spelling of additional keywords was not given in C90 and vendors used a variety of identifiers, only a few of them following the usage described in 7.1.3. One of the most commonly seen keyword extensions, **asm**, is not in the list of reserved words. The keywords **near** and **far** (and sometimes **tiny** and **huge**) were used by translators targeting the Intel x86 processor when many of the applications were predominantly 16 bit. While most applications for this processor are now 32 bit, support for these keywords is kept for backwards compatibility. These keywords have also been adopted by translators targeting other processors, where pointers of various widths need to be supported.

The token sequence **long long** was a relatively common extension in C90 implementations. This usage did not introduce a new keyword; it used existing keywords to create a new type.

Experience shows that developers prefer keywords that are short and meaningful, and they often complain that having to prefix keywords with underscores is irksome. A solution used by some implementations that have added extra keywords is to define matching macro names (e.g. gcc defines the keywords `__attribute__` and `__typeof__`; it also predefines the macro names `attribute` and `typedef`, which expand to the respective keywords.

The Keil compiler [728] supported the keyword **bit**, for some processors, well before the C99 Standard was published.

> 29) Therefore, any statement in this Standard about signed integer types also applies to the extended signed integer types.

### Commentary

Because the extended integer types are included in the definition of signed integer types, any statement that refers to the term *signed integer types* also includes any extended integer types.

### C++

The C++ Standard does not place any requirement on extended integer types that may be provided by an implementation.

### Common Implementations

It remains to be seen whether implementations abide by this non-normative footnote.

### Coding Guidelines

Any guideline recommendation that applies to the signed integer types also applies to any extended signed integer types. The additional guidelines that apply to extended signed integer types are those that apply generally to the use of extensions. The additional complexity introduced into the usual arithmetic conversions needs to be considered.

492) Therefore, any statement in this Standard about unsigned integer types also applies to the extended unsigned integer types.

### Commentary

The discussion on statements that apply to the signed integer types is also applicable here.

493) The standard signed integer and standard unsigned integer types are collectively called the standard integer types, the extended signed integer types and extended unsigned integer types are collectively called the extended integer types.

### Commentary

This defines the terms standard integer types and extended integer types. Note that this definition does not include the type char or the enumerated types. These are included in the definition of the term integer types.

### C++

Types bool, char, wchar_t, and the signed and unsigned integer types are collectively called integral types. A synonym for integral type is integer type.

43) Therefore, enumerations (7.2) are not integral; however, enumerations can be promoted to int, unsigned int, long, or unsigned long, as specified in 4.5.

The issue of enumerations being distinct types, rather than integer types, is discussed elsewhere.

494) For any two integer types with the same signedness and different integer conversion rank (see 6.3.1.1), the range of values of the type with smaller integer conversion rank is a subrange of the values of the other type.

### Commentary

The specification of the sizes of integer types provides a minimum range of values that each type must be able to represent. Nothing is said about maximum values. The specification of rank is based on the names of the types, not their representing ranges. This requirement prevents, for instance, an implementation from supporting a greater range of representable values in an object of type short than in an object of type int. An implementation could choose to support an integer type, with a given conversion rank, capable of representing the same range of values as an integer type with greater rank. But an integer type cannot be capable of representing a greater range of values than another integer type (of the same sign) without also having a greater rank.

The concept of rank is new in C99.

### C90

There was no requirement in C90 that the values representable in an unsigned integer type be a subrange of the values representable in unsigned integer types of greater rank. For instance, a C90 implementation could make the following choices:

```
1 SHRT_MAX == 32767 /* 15 bits */
2 USHRT_MAX == 262143 /* 18 bits */
3 INT_MAX == 65535 /* 16 bits */
4 UINT_MAX == 131071 /* 17 bits */
```

No C90 implementation known to your author fails to meet the stricter C99 requirement.

### C++

> In this list, each type provides at least as much storage as those preceding it in the list.

C++ appears to have a lower-level view than C on integer types, defining them in terms of storage allocated, rather than the values they can represent. Some deduction is needed to show that the C requirement on values also holds true for C++:

- In the case of the signed integer types, there exists a corresponding (but different) unsigned integer type: "**unsigned char**", "**unsigned short int**", "**unsigned int**", and "**unsigned long int**", each of which occupies the same amount of storage and has the same alignment requirements (3.9) as the corresponding signed integer type 20;

They occupy the same storage,

- that is, each signed integer type has the same *object representation* as its corresponding unsigned integer type. The range of nonnegative values of a signed integer type is a *subrange* of the corresponding unsigned integer type, and the value representation of each corresponding signed/unsigned type shall be the same.

they have a common set of values, and

- Unsigned integers, declared **unsigned**, shall obey the laws of *arithmetic modulo* 2^n *where n is the number of bits in the value representation of that particular size of integer*: 21

more values can be represented as the amount of storage increases.
QED.

### Coding Guidelines

Each integer type’s ability to represent values, relative to other integer types, is something developers learn early and have little trouble with thereafter. It is developers’ expectation of specific integer types being able to represent the same range of values as other integer types that is often the root cause of faults and portability problems.

In a 16-bit environment there is often an expectation that the type **int** is represented in 16 bits, a width that differs from the type **long** and (sometimes) pointer types. In a 32-bit environment there is often an expectation that the pointer types and the types **int** and **long** are represented using the same amount of storage, each being capable of storing any value that can be represented in the other’s type.

The introduction of the type **long long** in C99 uncovered a new expectation—that the type **long** is the widest integer type (and the less reasonable expectation that the type **long** occupies at least the same amount of storage as a pointer). The typedef *intmax_t* was introduced to provide a name for the concept of widest integer type to prevent this issue from causing a problem in the future. However, this typedef name does not solve the problem in existing code.

> The range of nonnegative values of a signed integer type is a subrange of the corresponding unsigned integer type, and the representation of the same value in each type is the same. 21

### Commentary

This is a requirement on the implementation (even though it does not use the term *shall*). The standard is doing more than enshrining various, low-level representation issues within the language. If the type of operands differ in their sign only, the result of the usual arithmetic conversions is an unsigned type. This requirement ensures that such a conversion does not lead to any surprises if the operand with signed type is positive. This requirement does rule out implementations using the following:

- More representation bits in the signed type; for instance, the signed type using 24 bits and the unsigned type 16 bits.
