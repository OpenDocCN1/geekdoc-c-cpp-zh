
The following is a special case of the guideline recommendation dealing with the use of representation information (just in case developers regard this as a special case).

## Rev 572.1 The possible range of values that an integer type can represent shall not be calculated from the number of bits in its object representation.

## 573 The value may be copied into an object of type `unsigned char` [*n*] (e.g., by `memcpy`);

### Commentary

Using the type `unsigned char` guarantees that all of the bits in the original object representation will be copied because there cannot be any unused bits in that type. While code may be written to copy the value into an array of any type, the standard only guarantees the behavior for this case, and when the element type is the same as the object being copied. Once the value has been copied into an object having type array of `unsigned char` copying them back to an object of the original type will restore the original pattern of bits, and hence the original value. The type pointer to `unsigned char` is a commonly used interface mechanism that offers a generic way of copying one region of storage to another region of storage. Although the library functions provide this functionality, there is existing code that does such copies as loops within the code itself rather than via calls to library functions.

### C90

This observation was first made by the response to DR #069.

### Other Languages

Many languages do not support the equivalent of the memory copying and related library functions. Neither do they define the behavior of casting pointers to different types, which enables developers to provide such functionality. So this discussion does not apply to them.

### Common Implementations

All implementations known to the author use the same number of bits in the representation of the types `unsigned char` and `signed char` and there are no trap representations in the object representation of the type `signed char`. In such implementations values may be copied using an array of any character type.

### Coding Guidelines

Copying objects a byte at a time is making use of representation information. However, this usage is sufficiently common in existing source to be regarded as a cultural norm.

## Dev 569.1 An object may be copied by treating its contents as a sequence of objects having type `unsigned char`.

## 574 the resulting set of bytes is called the *object representation* of the value.

### Commentary

This defines the term *object representation* (it was first used by the response to DR #069). An object representation is the complete sequence of bits making up any object. It differs from the value representation in that it may contain additional bits (which do not form part of the value). An object representation may be thought of in terms of being a sequence of bits, while the value representation is the interpretation of the contents of storage according to a type.

### Other Languages

The term *object* usually has a very different meaning in object-oriented languages. In other languages, this term, if used, is often not defined in this way.

### Coding Guidelines

The term object representation was introduced in C99 and is not used by developers in this context. Many developers have some familiarity with object-oriented languages. It is likely that they will assume this term has a very different meaning from its actual C99 definition. It is probably a good idea not to use the term object representation in guidelines unless plenty of explanatory information is also provided on the terminology.

Values stored in bit-fields consist of m bits, where m is the size specified for the bit-field.

### Commentary

This is a requirement on the implementation. Bit-fields cannot contain any padding bits (although somewhat confusingly unused bits between bit-fields are sometimes called padding bits in the way that unused bytes between non-bit-field members are called padding bytes). A previous requirement specified the representation for bit-fields having an unsigned type. The integer constant given in the declaration of the bit-field member corresponds to the value of m. There is a maximum value that m can take.

> The constant-expression MAY be larger than the number of bits in the object representation (3.9) of the bit-field's type; in such cases the extra bits are used as padding bits and do not participate in the value representation (3.9) of the bit-field.

This specifies the object representation of bit-fields. The C++ Standard does not say anything about the representation of values stored in bit-fields.
C++ allows bit-fields to contain padding bits. When porting software to a C++ translator, where the type int has a smaller width (e.g., 16 bits), there is the possibility that some of the bits will be treated as padding bits on the new host. In:

```
struct T { unsigned int m1:18; };
```

the member m1 will have 18 value bits when the unsigned int has a precision of 32, but only 16 value bits when unsigned int has a precision of 16.

### Other Languages

A few languages (e.g., Ada, CHILL, and PL/1) provide functionality for enabling developers to specify the number of bits of storage to use in representing objects having integer types. Languages in the Pascal family support the specification of types that are subranges of the integer type. Some implementations chose to pack members of records having such types into the smallest number of bits, effectively having the same outcome as a C bit-field definition. But this implementation detail is hidden from the developer and an implementation is at liberty to use exactly the same amount of storage for all integer types.

The object representation is the set of m bits the bit-field comprises in the addressable storage unit holding it.

### Commentary

This defines the object representation for bit-fields. It differs from the object representation for other types in that it is based on addressable storage units rather than bytes. This is because the storage occupied by a bit-field might only partially fill two bytes and share that storage with other bit-fields.

Two values (other than NaNs) with the same object representation compare equal, but values that compare equal may have different object representations.

To be exact, two object representations whose values are interpreted using the same type can compare equal (using an equality operator) and have different object representations (two object representations can only be compared by treating them as an array of `unsigned char` objects and can be compared by using, for instance, the library function `memcmp`). This difference can occur if there are padding bits in the object representation that differ. Thus, although the values compare equal, the object representations are different. Two object representations can have the same bit pattern, but compare unequal when interpreted using two different types (e.g., integer and floating types).

There are also cases that do not involve padding bits in the object representation, two values comparing equal, but the object representations being different. This can occur when there is more than one representation for the same value; for instance, plus and minus zero in signed magnitude notation, or when the values are different but compare equal (i.e., plus and minus floating-point zero).

NaN always compares unequal to anything, including NaN.

### C++

> For any POD type T, if two pointers to T point to distinct T objects obj1 and obj2, if the value of obj1 is copied into obj2 using the memcpy library function, obj2 shall subsequently hold the same value as obj1.

This handles the first case above. The C++ Standard says nothing about the second value compare case.

### Coding Guidelines

This statement highlights the dangers of dealing with object representations. They can contain padding bits whose value may not be explicitly controlled by developers.

### Example

```
#include <string.h>

extern int glob_1,
    glob_2;

int f(void)
{
    if (memcmp(&glob_1, &glob_2, sizeof(glob_1)) == 0)
    {
        if (glob_1 == glob_2
            return 1;
        else
            return 2;
    }
    return 3;
}
```

## 578 Certain object representations need not represent a value of the object type.

### Commentary

On some processors, pointers have a limit on the maximum amount of memory they can access; for instance, 24 bits of a possible 32-bit pointer representation can refer to an object.

The IEC 60559 Standard specifies that certain bit patterns do not represent floating-point numbers. However, these bit patterns are still values within the standard. They represent such quantities as the infinities and NaNs. These are all values of the object type.
