# Commentary

This defines the term trap representation. The standard does not require that use of this representation cause a processor to generate a trap (the original source for this terminology). As specified in the previous two sentences, the behavior is undefined. The term trap representation is not often used by developers because there are few implementations that contain such a representation. The Committee’s response to DR #222 said, in part: “A TC should remove the notion of objects of struct or union type having a trap representation . . . ”

# C90

This term was not defined in the C90 Standard.

# C++

Trap representations in C++ only apply to floating-point types.

# Common Implementations

Support for a trap representations outside of pointer and floating-point types is very rarely seen. A few processors use tagged memory; for instance, the Tera computer system[26] has four access bits for each 64-bit object, two of these bits are available for the translator implementor to use. Possible uses include stack limit checking and runtime type exception signaling. (If a location’s trap bit is set and the corresponding trap-disable bit in the pointer is clear, a trap will occur.)

The IEC 60559 Standard specifies support for signaling NaNs. While these trigger the invalid exception when accessed, they are not trap representations (although their use may be intended to act as a trap for when certain kinds of situations occur during program execution).

Note: Some processors are said to trap for reasons other than accessing a trap representation. For instance, use of an invalid instruction is often defined, by processor specifications, to cause a trap.

40) A positional representation for integers that uses the binary digits 0 and 1, in which the values represented by successive bits are additive, begin with 1, and are multiplied by successive integral powers of 2, except perhaps the bit with the highest position.

# Commentary

The bit with the highest position might be used as a sign bit.

# C90

Integer type representation issues were discussed in DR #069.

# Other Languages

Most languages rely on the definitions given for this representation provided by other standards and don't repeat them in modified form.

> (Adapted from the American National Dictionary for Information Processing Systems.)

# Commentary

The ISO definition is in ISO 2382-1.

# unsigned char value range

A byte contains CHAR_BIT bits, and the values of type unsigned char range from 0 to 2^CHAR_BIT - 1.

# Commentary

This duplicates requirements given elsewhere for CHAR_BIT and UCHAR_MAX.

# C++

The C++ Standard includes the C library by reference, so a definition of CHAR_BIT will be available in C++.

```
Unsigned integers, declared unsigned, shall obey the laws of arithmetic modulo 2^n where n is the number of bits in the value representation of that particular size of integer.
```

From which it can be deduced that the C requirement holds true in C++.