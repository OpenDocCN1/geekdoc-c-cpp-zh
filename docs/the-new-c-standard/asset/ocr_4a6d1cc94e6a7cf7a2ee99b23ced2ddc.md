# C90

Support for the type _Bool is new in C99.

# C++

In C++ the type bool is classified as an integer type (3.9.1p6). However, it is a type distinct from the signed and unsigned integer types.

# Coding Guidelines

Although the type _Bool may, technically, be an integer type, there are benefits to treating it as a distinct type. However, there is a potential cost in doing so. Treating it as a distinct type reinforces the (technically incorrect) developer expectation that implementations will treat it as purely a boolean, having one of two values. If a value other than 0 or 1 (through use of a constructor exhibiting undefined behavior) is stored in such an object, implicit assumptions in a program may no longer hold. These coding guidelines assume that the benefits of treating the type _Bool as a distinct type significantly outweigh the potential costs The fact that the type _Bool is classified as an unsigned integer type is not of any practical significance to coding guidelines.

# 488

The unsigned integer types that correspond to the extended signed integer types are the extended unsigned integer types.

# Commentary

This defines the term extended unsigned integer type. By definition any unsigned integer type that does not have a corresponding extended signed integer type is not as an extended unsigned integer type.

# Common Implementations

The concept of extended integer types is still too new to be able to say anything about common implementations. The Motorola AltiVec implementation[988] supports the type pixel. This uses 16 bits to represent a display pixel (a 1/5/5/5 bit interpretation of the bits is used, and the type is treated like an unsigned short).

# Coding Guidelines

The use of extended unsigned integer types violates the guideline recommendation dealing with using extensions and using a single integer type. Such types are not usually provided by implementations. Support for them, by an implementation, implies customer demand. Given such demand is likely that they will be used, in some cases, by developers. Following coding guidelines is unlikely to take precedence in these cases, and nothing more is said about the issue.

# 489

The standard and extended unsigned integer types are collectively called unsigned integer types.30)

# Commentary

This defines the term unsigned integer types. It is common practice to use the term unsigned types to denote these types.

# C90

Explicitly including the extended signed integer types in the definition is new in C99.

# 490

7.13 Implementation-defined keywords shall have the form of an identifier reserved for any use as described in 7.1.3.

# Commentary

An implementation-defined keyword is an extension, however it is spelled. In specifying how new keywords are to be added to the language the Committee is recognizing that this is often done by translator vendors. By listing the identifier spellings that should be used, the Committee is also giving a warning to developers not to use them in their own declarations.