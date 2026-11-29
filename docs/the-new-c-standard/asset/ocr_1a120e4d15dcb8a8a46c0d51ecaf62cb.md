# C++

The C++ Standard does not explicitly specify any behavior when the result cannot be represented in the integer type. (The wording in 5.2.10p4 applies to “any integral type large enough to hold it.”)

# Common Implementations

Most implementations exhibit no special behavior if the result cannot be represented. In most cases a selection of bits (usually the least significant) from the pointer value is returned as the result.

# 757 The result need not be in the range of values of any integer type.

# Commentary

This statement means that there is no requirement on the implementation to provide either an integer type capable of representing all information in a pointer value, or a mapping if such an integer type is available

# C90

The C90 requirement was based on sufficient bits being available, not representable ranges.

# C++

There is no equivalent permission given in the C++ Standard.

# Common Implementations

Implementation vendors invariably do their best to ensure that such a mapping is supported by their implementations. The IBM AS/400(625) uses 16 bytes to represent a pointer value (the option datamodel can be used to change this to 8 bytes), much larger than can be represented in any of the integer types available on that host.

# Coding Guidelines

While the typedef names intptr_t and uintptr_t (specified in the library subsection) provide a mechanism for portable representing pointer values in an integer type, support for them is optional. An implementation is not required to provide definitions for them in the <stdint.h> header.

# 758 A pointer to an object or incomplete type may be converted to a pointer to a different object or incomplete type.

# Commentary

This is a more general case of the permission given for pointer to void conversions.

# C++

The C++ Standard states this in 5.2.9p5, 5.2.9p8, 5.2.10p7 (where the wording is very similar to the C wording), and 5.2.11p10.

# Other Languages

Many languages that support pointer types and a cast operator also support some form of conversion between different pointers.

# Coding Guidelines

Experience suggests that there are two main reasons for developers wanting to convert a pointer-to object type to point at different object types:

+   1. Pointer-to-object types are often converted to pointer-to-character type. A pointer to unsigned char is commonly used as a method of accessing all of the bytes in an object’s representation (e.g., so they can be read or written to a different object, file, or communications link). The standard specifies requirements on the representation of type unsigned char in order to support this common usage. The definition of effective type also recognizes this usage.

+   2. Pointers to different structure types are sometimes cast to each other’s types. This usage is discussed in detail elsewhere.