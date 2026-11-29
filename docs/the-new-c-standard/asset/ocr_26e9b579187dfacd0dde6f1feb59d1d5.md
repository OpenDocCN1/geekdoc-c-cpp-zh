> An *lvalue* is an expression (with an *object type* or an *incomplete type* other than **void**) that designates an object. 3.1)

The C90 Standard required that an *lvalue* designate an object. An implication of this requirement was that some constraint requirements could only be enforced during program execution (e.g., the left operand of an assignment operator must be an lvalue). The Committee intended that constraint requirements be enforceable during translation.

Technically this is a change of behavior between C99 and C90. But since few implementations enforced this requirement during program execution, the difference is unlikely to be noticed.

# C++

> An *value* refers to an *object* or *function*.  3.10p2

Incomplete types, other than **void**, are object types in C++, so all C lvalues are also C++ lvalues.

The C++ support for a function *lvalue* involves the use of some syntax that is not supported in C.

> *As another example, the function*
> *int&* f();
> 
> *yields* an *lvalue*, *so the call* f() *is an lvalue* *expression*.  3.10p3

# Other Languages

While not being generic to programming languages, the concept of *lvalue* is very commonly seen in the specification of other languages.

722 if an *lvalue* does not designate an object when it is evaluated, the behavior is undefined.

# Commentary

This can occur if a dereferenced pointer does not refer to an object, or perhaps it refers to an object whose lifetime has ended.

# C90

In the C90 Standard the definition of the term *lvalue* required that it designate an object. An expression could not be an lvalue unless it designated an object.

# C++

In C++ the behavior is not always undefined:

> *Similarly, before the lifetime of an object has started but after the storage which the object will occupy has been allocated or, after the lifetime of an object has ended before the storage which the object occupied is reused or released, any lvalue which refers to the original object may be used but only in limited ways. Such an lvalue refers to allocated storage (3.7.3.2), and using the properties of the lvalue which do not depend on its value is well-defined.*  3.8p6

# Coding Guidelines

A guideline recommending that an *lvalue* always denote an object when it is evaluated is equivalent to a guideline recommending that programs not contain defects.

# Example