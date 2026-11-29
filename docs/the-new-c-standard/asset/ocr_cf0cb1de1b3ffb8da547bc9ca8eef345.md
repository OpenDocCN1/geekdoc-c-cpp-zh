# Commentary

This duplicates a sentence given earlier. The earlier sentence could be read to apply to unsigned integer types only. This sentence applies to all integer types.

unsigned integer type padding bit values

623 A valid (non-trap) object representation of a signed integer type where the sign bit is zero is a valid object representation of the corresponding unsigned type, and shall represent the same value.

object representation same padding signed/unsigned

# Commentary

This is a requirement on the implementation. Two corresponding integer types must use the same number of bytes in their object representation. The value bits of a signed integer type are required to be a subset of the corresponding unsigned type and these value bits are at the same relative bit positions. If a signed integer object contains a positive value it can be copied, using memcpy, into an object having the corresponding unsigned integer type and the two value representations will compare equal. The signed integer type contains a sign bit, which may be a value bit in the corresponding unsigned integer type (in two's complement implementations), or it may not (in some sign and magnitude implementation—e.g., the Unisys A Series[1427]). It is possible for the unsigned type to have more than one additional value bit. An earlier sentence deals with the value representation.

value bits corresponding signed integer type subset of corresponding unsigned type

The interchangeability discussed in footnote 31 does not mention pointers to corresponding signed/unsigned integer types. The preceding requirement, along with the alignment requirements, is sufficient to deduce that pointers to corresponding signed/unsigned integer types can be used to access positive values held in the pointed-to objects.

positive signed integer type subset of corresponding unsigned type

alignment

# C90

There was no such requirement on the object representation in C90, although this did contain the C99 requirement on the value representation.

# C++

> > ...; that is, each signed integer type has the same object representation as its corresponding unsigned integer type. The range of nonnegative values of a signed integer type is a subrange of the corresponding unsigned integer type, and the value representation of each corresponding signed/unsigned type shall be the same.

3.9.1p3

# Example

This requirement guarantees that:

```
```c
1 #include <stdio.h>
2 #include <string.h>
3
4 signed short ss;
5 unsigned short us;
6
7 void f(void)
8 {
9     memcpy(&us, &ss, sizeof(ss));
10
11    if ((long)us == (long)ss)
12        printf("Value of ss is positive or (sizeof(short) == sizeof(long))\n");
13 }
```
```

is defined if the value of ss is positive.

624 For any integer type, the object representation where all the bits are zero shall be a representation of the value zero in that type.