# C++

The C++ Standard is less restrictive; if does not specify that the value of the pointer becomes indeterminate.

> Before the lifetime of an object has started but after the storage which the object will occupy has been allocated[4], or after the lifetime of an object has ended and before the storage which the object occupied is reused or released, any pointer that refers to the storage location where the object will be or was located may be used but only in limited ways. Such a pointer refers to allocated storage (3.7.3.2), and using the pointer as if the pointer were of type void*, is well-defined. Such a pointer may be dereferenced but the resulting lvalue may only be used in limited ways, as described below. If the object will be or was of a class type with a nontrivial destructor, and the pointer is used as the operand of a delete-expression, the program has undefined behavior.

Source developed using a C++ translator may contain pointer accesses that will cause undefined behavior when a program image created by a C implementation is executed.

# Other Languages

Languages in the Pascal/Ada family only allow pointers to refer to objects with allocated storage lifetime. These objects can have their storage freed. In this case, the same issues as those in C apply.

# Common Implementations

Some processors load addresses into special registers (sometimes called address registers; for instance, the Motorola 68000[985]). Loading a value into such an address register may cause checks on its validity as an address to be made by the processor. If the referenced address refers to storage that is no longer available to the program, a trap may be generated.

# Coding Guidelines

One way to ensure that pointers never refer to objects whose lifetime has ended is to ensure they are never assigned the address of an object whose lifetime is greater than their own. Scope is a concept that developers are more familiar with than lifetime and a guideline recommendation based on scope is likely to be easier to learn. The applicable recommendations are given elsewhere.

Returning the address of a block scope object, in a return statement, is a fault. Although other guidelines sometimes recommend against this usage, these coding guidelines are not intended to recommend against the use of constructs that are obviously faults.

# 455 An object whose identifier is declared with external or internal linkage, or with the storage-class specifier static has static storage duration.

# Commentary

This defines the term static storage duration. Objects have storage duration, identifiers have linkage. The visibility of an identifier defined with internal linkage may be limited to the block that defined it, but its lifetime extends from program startup to program termination.

Objects declared in block scope can have static storage duration. The extern or static storage-class specifiers can occur on declarations in block scope. In the former case it refers to a definition outside of the block. In the latter case it has the definition.

All file scope objects have static storage duration. String literals also have static storage duration.

# C++

The wording in the C++ Standard is not based on linkage and corresponds in many ways to how C developers often deduce the storage duration of objects.

> All objects which neither have dynamic storage duration nor are local have static storage duration.