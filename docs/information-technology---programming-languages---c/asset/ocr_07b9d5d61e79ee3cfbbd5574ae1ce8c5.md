```
const Y y;
y.x++;          // well-formed: mutable member can be modified
y.x.+++;        // ill-formed: const-qualified member modified
Y* p = const_cast<Y*>(&y); // cast away const-ness of y
p->x.i = 99;    // well-formed: mutable member can be modified
p->x.j = 99;    // undefined: modifies a const member
— end example
```

6 If an attempt is made to refer to an object defined with a volatile-qualified type through the use of a glvalue with a non-volatile-qualified type, the program behavior is undefined.

7 [Note: volatile is a hint to the implementation to avoid aggressive optimization involving the object because the value of the object might be changed by means undetectable by an implementation. See 1.9 for detailed semantics. In general, the semantics of volatile are intended to be the same in C++ as they are in C. — end note]

# 7.1.6.2 Simple type specifiers [dcl.type.simple]

+   1 The simple type specifiers are
+   simple-type-specifier:
+       nested-name-specifier_opt type-name
+       nested-name-specifier template simple-template-id
+       char
+       char16_t
+       char32_t
+       wchar_t
+       bool
+       short
+       int
+       long
+       signed
+       unsigned
+       float
+       double
+       void
+       auto
+       decltype-specifier
+   type-name:
+       class-name
+       enum-name
+       typedef-name
+       simple-template-id
+   decltype-specifier:
+       decltype ( expression )

2 The auto decltype is a placeholder for a type to be deduced (7.1.6.4). The other simple-type-specifiers specify either a previously-declared user-defined type or one of the fundamental types (3.9.1). Table 10 summarizes the valid combinations of simple-type-specifiers and the types they specify.

3 When multiple simple-type-specifiers are allowed, they can be freely intermixed with other decl-specifiers in any order. [Note: It is implementation-defined whether objects of char type and certain bit-fields (9.6) are represented as signed or unsigned quantities. The signed specifier forces char objects and bit-fields to be signed; it is redundant in other contexts. — end note]

§ 7.1.6.2