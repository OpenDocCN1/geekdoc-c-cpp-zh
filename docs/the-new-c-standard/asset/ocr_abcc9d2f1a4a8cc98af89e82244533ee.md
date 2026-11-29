Each bit that is a value bit shall have the same value as the same bit in the object representation of the corresponding unsigned type (if there are M value bits in the signed type and N in the unsigned type, then M ≤ N).

value bits signed/unsigned

# **Commentary**

This is a requirement on the implementation. The value bits in the signed integer representation must represent the same power of two as the corresponding bit in the unsigned representation. From this we can deduce that, provided there are no padding bits in the object representation of the unsigned type, the sign bit is the most significant bit.

The relational condition on the number of bits in each value representation is specified in terms of ranges of values elsewhere.

positive 405 signed in signed type is equal to unsigned type

# **C90**

This requirement is new in C99.

# **C++**

> > The range of nonnegative values of a signed integer type is a subrange of the corresponding unsigned integer type, and the value representation of each corresponding signed/unsigned type shall be the same.

3.9.1p3

If the value representation is the same, the value bits will match up. What about the requirement on the number of bits?

> > … each of which occupies the same amount of storage and has the same alignment requirements (3.9) as the corresponding signed integer type^40); that is, each signed integer type has the same object representation as its corresponding unsigned integer type.

3.9.1p3

Combining these requirements with the representations listed in 3.9.1p7, we can deduce that C++ has the same restrictions on the relative number of value bits in signed and unsigned types.

# **Other Languages**

Most languages do not contain both signed and unsigned types. Those languages that do, do not get involved in this level of detail.

# **Common Implementations**

In most implementations there is one more bit in the value representation of an unsigned type than in its corresponding signed type (the sign bit). The Unisys A Series (see Figure 570.2) is the only processor known to your author where the number of value bits in both the signed and unsigned types are the same.

42)Thus, for example, structure assignment may be implemented element-at-a-time or via memcpy; need not copy any padding bits.

footnote 42

# **Commentary**

The wording was changed by the response to DR #222, which also contained the following Committee discussion:

DR #222

> > It was observed that the point of the original footnote was primarily to illustrate one reason why padding bits might not be copied: because member-by-member assignment might be performed. But member-by-member assignment would imply that struct assignment could produce undefined behavior if a member of the struct had a value that was a trap representation. Instead of adding further text explaining that member values that were trap representations were not permitted to render assignment of a containing struct or union object undefined (e.g., if member-by-member copying were used), it was decided that the footnote should simply clarify the issue of padding bits directly.