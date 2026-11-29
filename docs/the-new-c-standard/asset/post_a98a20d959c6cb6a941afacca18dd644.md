
## Table 1403.2: Occurrence of union member types (as a percentage of the types of all such members). Based on the translated form of this book's benchmark programs.

| Type | % | Type | % | Type | % | Type | % |
|---|---|---|---|---|---|---|---|
| struct | 46.9 | unsigned int | 3.8 | double | 1.9 | char [] | 1.3 |
| other-types | 11.3 | char * | 2.8 | enum | 1.7 | union * | 1.1 |
| struct * | 8.3 | unsigned long | 2.4 | unsigned char | 1.5 | | |
| int | 6.0 | unsigned short | 2.1 | struct [] | 1.3 | | |
| unsigned char [] | 4.3 | long | 2.1 | ( struct * ) [] | 1.3 | | |

## 1404 In addition, a member may be declared to consist of a specified number of bits (including a sign bit, if any).

### Commentary

The ability to declare an object that consists of a specified number of bits is only possible inside a structure or union type declaration.

### Other Languages

Some languages (e.g., CHILL) provide a mechanism for specifying how the elements of arrays are laid out and the number of bits they occupy. Languages in the Pascal family support the concept of subranges. A subrange allows the developer to specify the minimum and maximum range of values that an object needs to be able to represent. The implementation is at liberty to allocate whatever resources are needed to satisfy this requirement (some implementations simply allocate an integer's worth of storage, while others allocate the minimum number of bytes needed).

### Coding Guidelines

Why would a developer want to specify the number of bits to be used in an object representation? This level of detail is usually considered to be a low level implementation information. The following are possible reasons for this usage include:

- Minimizing the amount of storage used by structure objects. This remains, and is likely to continue to remain, an important concern in applications where available storage is very limited (usually for cost reasons).
- There is existing code, originally designed to run in a limited storage environment. The fact that storage requirements are no longer an issue is rarely a cost-effective rationale for spending resources on removing bit-field specifications from declarations.
- Mapping to a hardware device. There are often interfaced via particular storage locations (organized as sequences of bits), or transfer data in some packed format. Being able to mirror the bit sequences of the hardware using some structure type can be a useful abstraction (which can require the specification of the number of bits to be allocated to each object).
- Mapping to some protocol imposed layout of bits. For instance, the fields in a network data structure (e.g., TCP headers).

The following are some of the arguments that can be made for not using bit-fields types:

- Many of the potential problems associated with objects declared to have an integer type, whose rank is less than int, also apply to bit-fields. However, one difference between them is that developers do not habitually use bit-fields, to the extent that character types are used. If developers don't use bit-fields out of habit, but put some thought into deciding that their use is necessary a guideline recommendation would be redundant (treating guideline recommendations as prepackaged decision aids).
- It is making use of representation information.

The specification of bit-field types involves a relatively large number of implementation-defined behaviors, dealing with how bit-fields are allocated in storage. However, recommending against the use of bit-fields only prevents developers from using one of the available techniques for accessing sequences of bits within objects. It is not obvious that bit-fields offer the least cost/benefit of all the available techniques (although some coding guideline documents do recommend against the use of bit-fields).

Bit-fields may be used to interface to some externally imposed storage layout requirements.

Such a member is called a *bit-field*.(04)

### Commentary

This defines the term *bit-field*. Common usage is for this term to denote bit-fields that are named. The less frequently used unnamed bit-fields being known as *unnamed bit-fields*.

### Other Languages

Languages supporting such a type use a variety of different terms to describe such a member.

its width is preceded by a colon.

### Commentary

Specifying in words the interpretation to be given to the syntax.

### Other Languages

Declarations in languages in the Pascal family require the range of values, that need to be representable, to be specified in the declaration. The number of bits used is implementation-defined.

A bit-field is interpreted as a signed or unsigned integer type consisting of the specified number of bits.(105)

### Commentary

The value and object representation use the same number of bits. In some cases there may be padding between bit-fields, but such padding cannot be said to belong to any particular member.

### C++

The C++ Standard does not specify (9.6p1) that the specified number of bits is used for the value representation.

### Coding Guidelines

Using a symbolic name to specify the width might reduce the effort needed to comprehend the source and reduce the cost making changes to the value in the future.

If the value 0 or 1 is stored into a nonzero-width bit-field of type _Bool_, the value of the bit-field shall compare equal to the value stored.

### Commentary

This is a requirement on the implementation. It is implied by the type _Bool_ being an unsigned integer type (for signed types a single bit bit-field can only hold the values 0 and -1). These are also the only two values that are guaranteed to be represented by the type _Bool_.

### C90

Support for the type _Bool_ is new in C99.

An implementation may allocate any addressable storage unit large enough to hold a bit-field.

### Commentary

There is no requirement on implementations to allocate the smallest possible storage unit. They may even allocate more bytes than sizeof(int).

### Other Languages

Languages that support some form of object layout specification often require developers to specify the storage unit and the bit offset, within that unit, where the storage for an object starts.

### Common Implementations

Many implementations allocate the same storage unit for bit-fields as they do for the type int. The only difference being that they will often allocate storage for more than one bit-field in such storage units. Implementations that support bit-field types having a rank different from int usually base the properties of the storage unit used (e.g., alignment and size) on those of the type specifier used.

### Coding Guidelines

Like other integer types, the storage unit used to hold bit-field types is decided by the implementation. The applicable guidelines are the same.

### Example

```c
#include <stdio.h>

struct
{
    char m1;
    signed int m_2 : 3;
    char m_3;
} x;

void f(void)
{
    if ((&x.m_3 - &x.m1) == sizeof(int))
        printf("bit-fields probably use the same storage unit as int\n");
    if ((&x.m_3 - &x.m1) == 2*sizeof(int))
        printf("bit-fields probably use the same storage unit and alignment as int\n");
}
```

## 1410 If enough space remains, a bit-field that immediately follows another bit-field in a structure shall be packed into adjacent bits of the same unit.

### Commentary

This is a requirement on the implementation. However, any program written to verify what the implementation has done, has to make use of other implementation-defined behavior. This requirement does not guarantee that all adjacent bit-fields will be packed in any way. An implementation could choose its addressable storage unit to be a byte, limiting the number of bit-fields that it is required to pack. However, if the storage unit used by an implementation is a byte, this requirement means that all members in the following declaration must be allocated storage in the same byte.

```c
struct
{
    int mem_1 : 5;
    int mem_2 : 1;
    int mem_3 : 2;
} x;
```

### C++

This requirement is not specified in the C++ Standard.
