# **Other Languages**

The term *width* is used in several different languages to mean a variety of different things.

# **Coding Guidelines**

Many terms are commonly used by developers to describe the number of bits in an integer type, including the term *number of bits*. Because there is no commonly used term, guideline documents will need to fully define the terms used. The term *width* has the advantage of being defined by the C Standard and fitting with the usage of the term *narrow*.

627 thus for unsigned integer types the two values are the same, while for signed integer types the width is one greater than the precision.

# **Commentary**

The standard does not require the precision of integer types having the same rank (i.e., a signed integer type and its equivalent unsigned form) to be the same. However, in practice they are the same in the majority of implementations.

662 rank, signed integer type

628 45) Some combinations of padding bits might generate trap representations, for example, if one padding bit is a parity bit.

# **Commentary**

This footnote duplicates footnote 44.

666 footnote 44

629 Regardless, no arithmetic operation on valid values can generate a trap representation other than as part of an exceptional condition such as an overflow.

# **Commentary**

This footnote duplicates footnote 44.

666 footnote 44

630 All other combinations of padding bits are alternative object representations of the value specified by the value bits.

# **Commentary**

This footnote duplicates footnote 44.

666 footnote 44

# ## 6.2.7 Compatible type and composite type

# **Commentary**

This clause primarily deals with type compatibility across translation units. Few developers are aware of the concept of *composite type*. It is needed to handle the cases where there is more than one declaration of the same identifier in the same scope and name space.

# **Coding Guidelines**

Translators are not required to perform type compatibility checks across translation units, and it is very rare to find one that does. Some static analysis tools perform various kinds of cross translation unit type checking.[632] Without automated tool support, these checks are unlikely to be carried out. The approach of these coding guidelines is to recommend practices that remove the need to perform these checks, e.g., having a single, textual, point of declaration for identifiers.

632 identifier declared in one file

631 Two types have *compatible type* if their types are the same.

# **Commentary**

This defines the term *compatible type*. It is possible for two types to be compatible when their types are not the same type. When are two types the same? Other sentences in the standard specify when two types are the same.

664 qualified type; 1562 pointer types; 1560 array type; to be compatible