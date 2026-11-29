
## Common Implementations

For most implementations the converted and original values are bit for bit identical, even when the target processor uses a segmented architecture. (On such processors, it is usually only the result of arithmetic operations that need to be checked for being in canonical form.)

When a pointer to an object is converted to a pointer to a character type, the result points to the lowest addressed byte of the object.

## Commentary

This is a requirement on the implementation. By specifying an address, the standard makes it possible to predictably walk a pointer over the entire storage space allocated to the object (using sizeof to determine how many bytes it contains). The standard could equally have chosen the highest address. But common developer thinking is for addresses to refer to the beginning of an object, which is the lowest address when storage starts at zero and increases. The vast majority of processors have an address space that starts at zero (the INMOS Transputer[103] has a signed address space). Instructions for loading scalars from a given address invariably assume that successive values are at greater addresses.

The lowest address of an object is not required to correspond to the least significant byte of that object, if it represents a scalar type.

## C90

The C90 Standard does not explicitly specify this requirement.

## C++

> 4.10p2 The result of converting a “pointer to cv T” to a “pointer to cv void” points to the start of the storage location where the object of type T resides. ...

However, the C wording is for pointer to character type, not pointer to void.

> 3.9.2p4 A cv-qualified or cv-unqualified (3.9.3) void* shall have the same representation and alignment requirements as a cv-qualified or cv-unqualified char*.

> 5.2.10p7 A pointer to an object can be explicitly converted to a pointer to an object of different type[43]. Except that converting an rvalue of type “pointer to T1” to the type “pointer to T2” (where T1 and T2 are object types and where the alignment requirements of T2 are no stricter than those of T1) and back to its original type yields the original pointer value, the result of such a pointer conversion is unspecified.

The C++ Standard does not require the result of the conversion to be a pointer to the lowest addressed byte of the object. However, it is very likely that C++ implementations will meet the C requirement.

## Other Languages

Most languages do not get involved in specifying this level of detail.

## Coding Guidelines

Needing to know that an address refers to the lowest addressed byte of an object suggests that operations are performed at this level of implementation detail (which violates the guideline recommendation dealing with use of representation information). However, there are situations where the specification of different functionality, in the standard, is interconnected. For instance, the specification of the memcpy library function needs to know whether the addresses passed to it points at the lowest or highest byte.

> Dev 569.1 A program may depend on the lowest address of a byte returned by the address-of operator (after conversion to pointer to character type) when the result is either passed as an argument to a standard library function defined to accept such a value, or assigned to another object that is used for that purpose.

- 762 55) The macro NULL is defined in `<stddef.h>` (and other headers) as a null pointer constant; see 7.17.

### Commentary

It is also defined in the headers `<locale.h>`, `<stdio.h>`, `<stdint.h>`, `<string.h>`, `<time.h>`, and `<wchar.h>`.

### Other Languages

Many languages defined a reserved word to represent the null pointer constant. The word nil is often used.

### Coding Guidelines

Some existing source code provides its own definition of this macro rather than #includeing the appropriate header. Given that the value of the null pointer constant is defined by the standard this usage would appear to be harmless.

- 763 56) The mapping functions for converting a pointer to an integer or an integer to a pointer are intended to be consistent with the addressing structure of the execution environment.

### Commentary

Allowing conversions between pointers and integers is of no practical use unless implementations are willing to go along with developers' expectations of being able to convert pointers in some meaningful way. One, formally validated, C90 implementation[692] represents pointers as an index into an array (the array holding the base address of the actual object and the offset within it). In this implementation a pointer-to-integer conversion yielded the value of the array index, not the actual address of the object. While presence of this footnote does not prevent such an implementation from conforming to C99, its behavior might limit the number of product sales made.

### C++

[Note: it is intended to be unsurprising to those who know the addressing structure of the underlying machine. ]

Is an unsurprising mapping the same as a consistent one? Perhaps an unsurprising mapping is what C does. :-)

### Other Languages

While languages do not get involved in this level of detail, their implementations often pander to developer expectations.

### Common Implementations

The intended execution environments addressing structure is the one visible to an executing program. The extent to which the underlying hardware addressing is visible to programs varies between target processors. A processor may have a linear address space at the physical level, but at the logical level the addressing structure could be segmented. It is likely to be in vendors' commercial interest for their implementations to support some form of meaningful mapping. Some of the issues involved in representing the null pointer constant in a consistent manner are discussed elsewhere.

### Coding Guidelines

This footnote expresses the assumption that C developers might want to convert between integer and pointer types in some meaningful way. Such usage is making use of representation information and is covered by a guideline recommendation.

- 57) In general, the concept “correctly aligned” is transitive: if a pointer to type A is correctly aligned for pointer to type B, which in turn is correctly aligned for a pointer to type C, then a pointer to type A is correctly aligned for a pointer to type C.

### Commentary

The author knows of no implementations where the concept *correctly aligned* is not transitive.

### C90

This observation was not explicitly specified in the C90 Standard.

### C++

The C++ Standard does not point out that alignment is a transitive property.

Successive increments of the result, up to the size of the object, yield pointers to the remaining bytes of the object.

### Commentary

Here the standard is specifying the second of the two requirements needed to allow strictly conforming C code to handle objects as a sequence of bytes, via a pointer-to-character type (the other is that the address of individual bytes is unique). The increment value here being sizeof(unsigned char), which is defined to be 1.

The standard specifies elsewhere that the bytes making up an object are contiguously allocated. There is also no guarantee to be able to increment the result one past the end of the object.

### C90

The C90 Standard does not explicitly specify this requirement.

### C++

The equivalent C++ requirement is only guaranteed to apply to pointer to *void* and it is not possible to perform arithmetic on this pointer type. However, in practice C++ implementations are likely to meet this C requirement.

### Other Languages

Most languages do not support the concept of converting a pointer-to-character type for the purpose of accessing the bytes of the pointed-to object. However, this concept is sometimes used by developers in other languages (they have to make use of particular implementation details that are not given any language standard’s blessing).

### Coding Guidelines

Pointing at the individual bytes making up an object is one of the steps involved in making use of representation information. The applicable coding guideline discussion is the one dealing with the overall general issue of using representation information complete process, not the individual steps involved.

A pointer to a function of one type may be converted to a pointer to a function of another type and back again;

### Commentary

This is a requirement on the implementation. It mimics the one specified for pointer-to-object conversions. The standard is silent on the issue of converting a pointer-to function type to a pointer-to object type. As such the behavior is implicitly undefined.

### Other Languages

Few languages support pointers to functions. Some languages allow objects to have a function type, they can be assigned references to functions but are not treated as pointers. Those languages that do support some form of indirect function call via objects do not always support casting of function types.
