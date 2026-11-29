# **C90**

This observation was not explicitly made in the C90 Standard.

# **C++**

> *The value representation of an object is the set of bits that hold the value of type T. For POD types, the value representation is a set of bits in the object representation that determines a value, which is one discrete element of an implementation-defined set of values.³⁵*

> *37) The intent is that the memory model of C++ is compatible with that of ISO/IEC 9899 Programming Languages C.*

By implication this is saying what C says. It also explicitly specifies that these representation issues are implementation-defined.

# **Other Languages**

Most languages do not get involved in specifying this level of detail.

# **Common Implementations**

This situation is sometimes seen for pointer types. A processor may place restrictions on what storage locations can be addressed (perhaps because the program does not have access rights to them, or because there is no physical storage at those locations). The representation of the floating-point significand on the Motorola DSP563CCC⁹⁵⁹⁴ reserves the bit patterns 0x000001 through 0x3fffff and 0xc00000 through 0xfffff.

# **Coding Guidelines**

Although such object representations may exist, creating a value having such a representation invariably relies on undefined or implementation-defined behavior:

+   * An object that has not been initialized can contain an object representation that is not a value in the object type.
+   * For pointer and floating-point types, there are implementations where some object representations do not represent a value of the object type. Creating such a representation invariably requires modifying the object through types other than the underlying pointer or floating-point type.

If the stored value of an object has such a representation and is read by a value expression that does not have character type, the behavior is undefined.

# **Commentary**

The pattern of bits held in an object has no meaning until they are interpreted as having a particular type. A pattern of bits that does not correspond to a value of the type used for the read access may be treated by the host processor in special ways—for instance, raising an exception. This statement points out this fact.
The exception for character types is to support the practice of copying objects using a pointer-to-character type. This would not work if accessing one or more values, having a character type, represented undefined behavior.

# **C90**

The C90 Standard specified that reading an uninitialized object was undefined behavior. But, it did not specify undefined behaviors for any other representations.