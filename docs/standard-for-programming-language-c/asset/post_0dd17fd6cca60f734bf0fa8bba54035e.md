
see 8.6.3 — end note] [Note: There are no prvalue bit-fields; if a bit-field is converted to a prvalue (4.1), a prvalue of the type of the bit-field is created, which might then be promoted (4.6). — end note]

4 [Note: Whenever a prvalue appears in a context where a glvalue is expected, the prvalue is converted to an xvalue; see 4.4. — end note]

5 The discussion of reference initialization in 8.6.3 and of temporaries in 12.2 indicates the behavior of lvalues and rvalues in other significant contexts.

6 Unless otherwise indicated (5.2.2), a prvalue shall always have complete type or the void type. A glvalue shall not have type cv void. [Note: A glvalue may have complete or incomplete non-void type. Class and array prvalues can have cv-qualified types; other prvalues always have cv-unqualified types. See Clause 5. — end note]

7 An lvalue is modifiable unless its type is const-qualified or is a function type. [Note: A program that attempts to modify an object through a nonmodifiable lvalue expression or through an rvalue expression is ill-formed (5.18, 5.2.6, 5.3.2). — end note]

8 If a program attempts to access the stored value of an object through a glvalue of other than one of the following types the behavior is undefined:56)

- (8.1) — the dynamic type of the object,
- (8.2) — a cv-qualified version of the dynamic type of the object,
- (8.3) — a type similar (as defined in 4.5) to the dynamic type of the object,
- (8.4) — a type that is the signed or unsigned type corresponding to the dynamic type of the object,
- (8.5) — a type that is the signed or unsigned type corresponding to a cv-qualified version of the dynamic type of the object,
- (8.6) — an aggregate or union type that includes one of the aforementioned types among its elements or non-static data members (including, recursively, an element or non-static data member of a subaggregate or contained union),
- (8.7) — a type that is a (possibly cv-qualified) base class type of the dynamic type of the object,
- (8.8) — a char or unsigned char type.

## 3.11 Alignment [basic.align]

1 Object types have alignment requirements (3.9.1, 3.9.2) which place restrictions on the addresses at which an object of that type may be allocated. An alignment is an implementation-defined integer value representing the number of bytes between successive addresses at which a given object can be allocated. An object type imposes an alignment requirement on every object of that type; stricter alignment can be requested using the alignment specifier (7.6.2).

2 A fundamental alignment is represented by an alignment less than or equal to the greatest alignment supported by the implementation in all contexts, which is equal to alignof(std::max_align_t) (18.2). The alignment required for a type might be different when it is used as the type of a complete object and when it is used as the type of a subobject. [Example:

```
struct B { long double d; };
struct D : virtual B { char c; };
```

When D is the type of a complete object, it will have a subobject of type B, so it must be aligned appropriately for a long double. If D appears as a subobject of another object that also has B as a virtual base class, the B subobject might be part of a different subobject, reducing the alignment requirements on the D subobject.

56) The intent of this list is to specify those circumstances in which an object may or may not be aliased.

— end example] The result of the alignof operator reflects the alignment requirement of the type in the complete-object case.

3 An extended alignment is represented by an alignment greater than alignof(std::max_align_t). It is implementation-defined whether any extended alignments are supported and the contexts in which they are supported (7.6.2). A type having an extended alignment requirement is an over-aligned type. [Note: Every over-aligned type is or contains a class type to which extended alignment applies (possibly through a non-static data member). — end note] A new-extended alignment is represented by an alignment greater than __STDCPP_DEFAULT_NEW_ALIGNMENT__ (16.8).

4 Alignments are represented as values of the type std::size_t. Valid alignments include only those values returned by an alignof expression for the fundamental types plus an additional implementation-defined set of values, which may be empty. Every alignment value shall be a non-negative integral power of two.

5 Alignments have an order from weaker to stronger or stricter alignments. Stricter alignments have larger alignment values. An address that satisfies an alignment requirement also satisfies any weaker valid alignment requirement.

6 The alignment requirement of a complete type can be queried using an alignof expression (5.3.6). Furthermore, the narrow character types (3.9.1) shall have the weakest alignment requirement. [Note: This enables the narrow character types to be used as the underlying type for an aligned memory area (7.6.2). — end note]

7 Comparing alignments is meaningful and provides the obvious results:

- (7.1) — Two alignments are equal when their numeric values are equal.
- (7.2) — Two alignments are different when their numeric values are not equal.
- (7.3) — When an alignment is larger than another it represents a stricter alignment.

8 [Note: The runtime pointer alignment function (20.10.5) can be used to obtain an aligned pointer within a buffer; the aligned-storage templates in the library (20.15.7.6) can be used to obtain aligned storage. — end note]

9 If a request for a specific extended alignment in a specific context is not supported by an implementation, the program is ill-formed.

## 4 Standard conversions [conv]

1 Standard conversions are implicit conversions with built-in meaning. Clause 4 enumerates the full set of such conversions. A *standard conversion sequence* is a sequence of standard conversions in the following order:

- (1.1) — Zero or one conversion from the following set: lvalue-to-rvalue conversion, array-to-pointer conversion, and function-to-pointer conversion.
- (1.2) — Zero or one conversion from the following set: integral promotions, floating-point promotion, integral conversions, floating-point conversions, floating-integral conversions, pointer conversions, pointer to member conversions, and bool conversions.
- (1.3) — Zero or one function pointer conversion.
- (1.4) — Zero or one qualification conversion.

[Note: A standard conversion sequence can be empty, i.e., it can consist of no conversions. — end note] A standard conversion sequence will be applied to an expression if necessary to convert it to a required destination type.

2 [Note: Expressions with a given type will be implicitly converted to other types in several contexts:

- (2.1) — When used as operands of operators. The operator's requirements for its operands dictate the destination type (Clause 5).
- (2.2) — When used in the condition of an *if* statement or iteration statement (6.4, 6.5). The destination type is *bool*.
- (2.3) — When used in the expression of a *switch* statement. The destination type is integral (6.4).
- (2.4) — When used as the source expression for an initialization (which includes use as an argument in a function call and use as the expression in a *return* statement). The type of the entity being initialized is (generally) the destination type. See 8.6, 8.6.3.
— end note]

3 An expression **e** can be *implicitly converted* to a type T if and only if the declaration `T t=e;` is well-formed, for some invented temporary variable t (8.6).

4 Certain language constructs require that an expression be converted to a Boolean value. An expression **e** appearing in such a context is said to be *contextually converted to bool* and is well-formed if and only if the declaration `bool t(e);` is well-formed, for some invented temporary variable t (8.6).

5 Certain language constructs require conversion to a value having one of a specified set of types appropriate to the construct. An expression **e** of class type E appearing in such a context is said to be *contextually implicitly converted* to a specified type T and is well-formed if and only if **e** can be implicitly converted to a type T that is determined as follows: E is searched for non-explicit conversion functions whose return type is cv T or reference to cv T such that T is allowed by the context. There shall be exactly one such T.

6 The effect of any implicit conversion is the same as performing the corresponding declaration and initialization and then using the temporary variable as the result of the conversion. The result is an lvalue if T is an lvalue reference type or an rvalue reference to function type (8.3.2), an xvalue if T is an rvalue reference to object type, and a prvalue otherwise. The expression **e** is used as a glvalue if and only if the initialization uses it as a glvalue.

7 [Note: For class types, user-defined conversions are considered as well; see 12.3. In general, an implicit conversion sequence (13.3.3.1) consists of a standard conversion sequence followed by a user-defined conversion.
