# 2 It specifies

# **Commentary**

This list is not exhaustive in that permission is explicitly given for an implementation to have extensions.

# **C++**

The C++ Standard does not list the items considered to be within its scope.

# **Coding Guidelines**

These coding guideline subsections sometimes specify recommendations to be followed by developers for the usage of C language constructs.

# 3— the representation of C programs;

# **Commentary**

The representation described is essentially the same as written text, with special meaning attributed to certain characters, singly or in sequences (e.g., end-of-line indicators). The representation also includes how the components of a C program are organized. In most cases files are used.

The representation of C programs occurs at many different levels. There is the representation as it appears to the developer, the bytes read from media by the operating system, and the pattern of bits held on storage media. The representation we are interested in is the one that appears, to a developer, when viewed with an editor that supports the characters required by the C Standard.

# **Common Implementations**

The C language was first implemented on hosts that used the Ascii character set. The EBCDIC (Extended Binary-Coded-Decimal Interchange Code) character set is commonly used on mainframes and C can be represented using this character set.

Use of C for embedded applications and the prominence of Japanese in this area meant that C was the first standardized language to allow the writing of programs that contained other character sets.

# 4— the syntax and constraints of the C language;

# **Commentary**

These two sets of specifications are set in concrete and must be implemented, as written, by every conforming implementation. These specifications appear in the Standard within clauses headed by “Syntax”, or by “Constraints”.

# **C++**

> *The first such requirement is that they implement the language, and so this International Standard also defines C++.*

While the specification of the C++ Standard includes syntax, it does not define and use the term *constraints*. What the C++ specification contains is *diagnosable rules*. A conforming implementation is required to check and issue a diagnostic if violated.

# **Common Implementations**

Some implementations add additional syntax. Adding additional constraints, or relaxing the existing ones is not commonly seen in implementations, but it does occur.

# **Coding Guidelines**

Constructs that violate C syntax or constraints are required to be diagnosed by a conforming implementation. Working programs rarely contain such constructs (unless there is a bug in the implementation; for instance,