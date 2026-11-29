The specification of bit-field types involves a relatively large number of implementation-defined behaviors, dealing with how bit-fields are allocated in storage. However, recommending against the use of bit-fields only prevents developers from using one of the available techniques for accessing sequences of bits within objects. It is not obvious that bit-fields offer the least cost/benefit of all the available techniques (although some coding guideline documents do recommend against the use of bit-fields).

Bit-fields may be used to interface to some externally imposed storage layout requirements.

Such a member is called a *bit-field*.(04)

# **Commentary**

This defines the term *bit-field*. Common usage is for this term to denote bit-fields that are named. The less frequently used unnamed bit-fields being known as *unnamed bit-fields*.

# **Other Languages**

Languages supporting such a type use a variety of different terms to describe such a member.

its width is preceded by a colon.

# **Commentary**

Specifying in words the interpretation to be given to the syntax.

# **Other Languages**

Declarations in languages in the Pascal family require the range of values, that need to be representable, to be specified in the declaration. The number of bits used is implementation-defined.

A bit-field is interpreted as a signed or unsigned integer type consisting of the specified number of bits.(105)

# **Commentary**

The value and object representation use the same number of bits. In some cases there may be padding between bit-fields, but such padding cannot be said to belong to any particular member.

# **C++**

The C++ Standard does not specify (9.6p1) that the specified number of bits is used for the value representation.

# **Coding Guidelines**

Using a symbolic name to specify the width might reduce the effort needed to comprehend the source and reduce the cost making changes to the value in the future.

If the value 0 or 1 is stored into a nonzero-width bit-field of type *Bool_, the value of the bit-field shall compare equal to the value stored.

# **Commentary**

This is a requirement on the implementation. It is implied by the type *Bool_ being an unsigned integer type (for signed types a single bit bit-field can only hold the values 0 and -1). These are also the only two values that are guaranteed to be represented by the type *Bool_.

# **C90**

Support for the type *Bool_ is new in C99.

An implementation may allocate any addressable storage unit large enough to hold a bit-field.