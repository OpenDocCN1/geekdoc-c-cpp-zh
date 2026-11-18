operators are functions, and the categories of values they expect and yield are determined by their parameter and return types. — end note]

2 The result of a prvalue is the value that the expression stores into its context. A prvalue whose result is the value V is sometimes said to have or name the value V. The result object of a prvalue is the object initialized by the prvalue; a prvalue that is used to compute the value of an operand of an operator or that has a type cv void has no result object. [Note: Except when the prvalue is the operand of a decltype-specifier, a prvalue of class or array type always has a result object. For a discarded prvalue, a temporary object is materialized; see Clause 8. — end note] The result of a glvalue is the entity denoted by the expression.

3 [Note: Whenever a glvalue appears in a context where a prvalue is expected, the glvalue is converted to a prvalue; see 7.1, 7.2, and 7.3. An attempt to bind an rvalue reference to an lvalue is not such a context; see 11.6.3. — end note] [Note: There are no prvalue bit-fields; if a bit-field is converted to a prvalue (7.1), a prvalue of the type of the bit-field is created, which might then be promoted (7.6). — end note]

4 [Note: Whenever a prvalue appears in a context where a glvalue is expected, the prvalue is converted to an xvalue; see 7.4. — end note]

5 The discussion of reference initialization in 11.6.3 and of temporaries in 15.2 indicates the behavior of lvalues and rvalues in other significant contexts.

6 Unless otherwise indicated (8.2.2), a prvalue shall always have complete type or the void type. A glvalue shall not have type cv void. [Note: A glvalue may have complete or incomplete non-void type. Class and array prvalues can have cv-qualified types; other prvalues always have cv-unqualified types. See Clause 8. — end note]

7 An lvalue is modifiable unless its type is const-qualified or is a function type. [Note: A program that attempts to modify an object through a nonmodifiable lvalue expression or through an rvalue expression is ill-formed (8.18, 8.2.6, 8.3.2). — end note]

8 If a program attempts to access the stored value of an object through a glvalue of other than one of the following types the behavior is undefined:56

+   (8.1) — the dynamic type of the object,
+   (8.2) — a cv-qualified version of the dynamic type of the object,
+   (8.3) — a type similar (as defined in 7.5) to the dynamic type of the object,
+   (8.4) — a type that is the signed or unsigned type corresponding to the dynamic type of the object,
+   (8.5) — a type that is the signed or unsigned type corresponding to a cv-qualified version of the dynamic type of the object,
+   (8.6) — an aggregate or union type that includes one of the aforementioned types among its elements or non-static data members (including, recursively, an element or non-static data member of a subaggregate or contained union),
+   (8.7) — a type that is a (possibly cv-qualified) base class of the dynamic type of the object,
+   (8.8) — a char, unsigned char, or std::byte type.

# 6.11 Alignment

1 Object types have alignment requirements (6.9.1, 6.9.2) which place restrictions on which an object of that type may be allocated. An alignment is an implementation-defined integer value representing the number of bytes between successive addresses at which a given object can be allocated. An object type imposes an alignment requirement on every object of that type; stricter alignment can be requested using the alignment specifier (10.6.2).

56) The intent of this list is to specify those circumstances in which an object may or may not be aliased.