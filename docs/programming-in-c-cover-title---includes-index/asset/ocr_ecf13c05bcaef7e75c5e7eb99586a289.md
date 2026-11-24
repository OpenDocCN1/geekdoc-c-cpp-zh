+   1. Structure
+   2. Union
+   3. Enumeration

Forward Reference: Structure, union, enumeration (Chapter 9).

# 1.8 Type Qualifiers and Type Modifiers

The declaration statement can optionally have type qualifiers or type modifiers or both.

# 1.8.1 Type Qualifiers

A type qualifier neither affects the range of values nor the arithmetic properties of the declared object. They are used to indicate the special properties of data within an object. Two type qualifiers available in C are:

+   1. const** qualifier: Declaring an object const announces that its value will not be changed during the execution of a program.
+   2. volatile qualifier: volatile qualifier announces that the object has some special properties relevant to optimization.

# 1.8.2 Type Modifiers

A type modifier modifies the base type to yield a new type. It modifies the range## and the arithmetic properties of the base type. The type modifiers and the corresponding keywords available in C are:

+   1. Signed (signed)
+   2. Unsigned (unsigned)
+   3. Short (short)
+   4. Long (long)

# 1.9 Difference Between Declaration and Definition

It is very important to know the difference between the terms declaration and definition. Declaration only introduces the name of an identifier along with its type to the compiler before it is used. During declaration, no memory space is allocated to an identifier. Definition of an identifier means the declaration of an identifier plus reservation of space for it in the memory. The amount of memory space reserved for an identifier depends upon the data type of the identifier. Identifiers of different data types take different amounts of memory space. The memory space required by an identifier also depends upon the compiler and the working environment used. Table 1.2 lists the length of various data types in DOS and Windows environment.