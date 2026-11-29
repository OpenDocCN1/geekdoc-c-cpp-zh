# **Other Languages**

Many languages have some form of type **char**. Objects declared to have this type are capable of representing the value of a single character.

# **Coding Guidelines**

The terms *char* (a type) and *character* (a bit representation) are often interchanged by developers. While technically they have different meanings in C (but not C++), there does not appear to be anything to be gained by educating developers about the correct C usage.

**478** If a member of the basic execution character set is stored in a **char** its value is guaranteed to be *positive-non-negative*.

# **Commentary**

This guarantee only applies during program execution (i.e., it does not apply during preprocessing). The nonnegative value is also representable in a byte. No standardized character set specifies a negative value for its member representations. However, this is not a requirement on the character set an implementation may use. It is a requirement on an implementation that its representation of the type **char** be capable of supporting its chosen basic execution character set.

The wording was changed by the response to DR #216.

# **C++**

The following is really a tautology since a **single** character literal is defined to have the type **char** in C++.

> If a character from this set is stored in a *character object*, the *integral value of that character object is equal to the value of the single character literal form of that character*.

The C++ does place a requirement on the basic execution character set used.

> For each basic execution character set, the *values of the members shall be non-negative and distinct from one another*.

# **Other Languages**

Few languages say anything about the values of character set members. But they invariably use the same character sets as C, so the above statement is also likely to be true for them.

# **Common Implementations**

Although the basic execution character set has less than 127 members, it is possible for a character set to use values outside of the range 0 to 127 to represent members (and EBCDIC does).

# **Coding Guidelines**

**Dev 569.1** A program may rely on the value of a member of the basic execution character set stored in an object of type **char** being positive.

**479** If any other character is stored in a **char** object, the resulting value is implementation-defined but shall be within the range of values that can be represented in that type.

# **Commentary**

This is a requirement on the implementation. They cannot, for instance, specify the implementation-defined value of ‘@’ as 999 when objects of type **char** can only represent values between -128 and 127 (but such an implementation-defined value would be possible if the type **char** supported a range of values that included 999).