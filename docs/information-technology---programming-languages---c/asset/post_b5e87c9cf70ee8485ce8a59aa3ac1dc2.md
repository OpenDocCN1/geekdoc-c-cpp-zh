
object (1.7) or a pointer to the designated function. [Note: In particular, the address of an object of type “cv T*” is “pointer to cv T”, with the same cv-qualification. — end note] [Example:

```
struct A { int i; };
struct B : A {};
... &B::i ... // has type int A::*
```

... end example] [Note: a pointer to member formed from a mutable non-static data member (7.1.1) does not reflect the mutable specifier associated with the non-static data member. — end note]

- 4 A pointer to member is only formed when an explicit & is used and its operand is a qualified-id not enclosed in parentheses. [Note: that is, the expression &(qualified-id), where the qualified-id is enclosed in parentheses, does not form an expression of type “pointer to member.” Neither does qualified-id because there is no implicit conversion from a qualified-id to a non-static member function to the type “pointer to member function” as there is from an lvalue of function type to the type “pointer to function.” (4.3). Nor is &unqualified-id a pointer to member, even within the scope of the unqualified-id’s class. — end note]

- 5 The address of an object of incomplete type can be taken, but if the complete type of that object is a class type that declares operator&() as a member function, then the behavior is undefined (and no diagnostic is required). The operand of & shall not be a bit-field.

- 6 The address of an overloaded function (Clause 13) can be taken only in a context that uniquely determines which version of the overloaded function is referred to (see 13.4). [Note: since the context might determine whether the operand is a static or non-static member function, the context can also affect whether the expression has type “pointer to function” or “pointer to member function.” — end note]

- 7 The operand of the unary + operator shall have arithmetic, unscoped enumeration, or pointer type and the result is the value of the argument. Integral promotion is performed on integral or enumeration operands. The type of the result is the type of the promoted operand.

- 8 The operand of the unary - operator shall have arithmetic or unscoped enumeration type and the result is the negation of its operand. Integral promotion is performed on integral or enumeration operands. The negative of an unsigned quantity is computed by subtracting its value from 2^n, where n is the number of bits in the promoted operand. The type of the result is the type of the promoted operand.

- 9 The operand of the logical negation operator ! is contextually converted to bool (Clause 4); its value is true if the converted operand is false and false otherwise. The type of the result is bool.

- 10 The operand of ~ shall have integral or unscoped enumeration type; the result is the one’s complement of its operand. Integral promotions are performed. The type of the result is the type of the promoted operand. There is an ambiguity in the unary-expression ~X(), where X is a class-name or decltype-specifier. The ambiguity is resolved in favor of treating ~ as a unary complement rather than treating ~X as referring to a destructor.

## 5.3.2 Increment and decrement [expr.pre.incr]

- 1 The operand of prefix ++ is modified by adding 1, or set to true if it is bool (this use is deprecated). The operand shall be a modifiable lvalue. The type of the operand shall be an arithmetic type or a pointer to a completely-defined object type. The result is the updated operand; it is an lvalue, and it is a bit-field if the operand is a bit-field. If x is not of type bool, the expression ++x is equivalent to x+=1. [Note: See the discussions of addition (5.7) and assignment operators (5.17) for information on conversions. — end note]

- 2 The operand of prefix -- is modified by subtracting 1. The operand shall not be of type bool. The requirements on the operand of prefix -- and the properties of its result are otherwise the same as those of prefix ++ . [Note: For postfix increment and decrement, see 5.2.6. — end note]

## 5.3.3 Sizeof [expr.sizeof]

- 1 The sizeof operator yields the number of bytes in the object representation of its operand. The operand is either an expression, which is an unevaluated operand (Clause 5), or a parenthesized type-id. The sizeof operator shall not be applied to an expression that has function or incomplete type, to an enumeration type whose underlying type is not fixed before all its enumerators have been declared, to the parenthesized name of such types, or to an lvalue that designates a bit-field. sizeof (char), sizeof (signed char) and sizeof (unsigned char) are 1. The result of sizeof applied to any other fundamental type (3.9.1) is implementation-defined. [Note: in particular, sizeof (bool), sizeof (char16_t), sizeof (char32_t), and sizeof (wchar_t) are implementation-defined.74) — end note] [Note: See 1.7 for the definition of byte and 3.9 for the definition of object representation. — end note]

- 2 When applied to a reference or a reference type, the result is the size of the referenced type. When applied to a class, the result is the number of bytes in an object of that class including any padding required for placing objects of that type in an array. The size of a most derived class shall be greater than zero (1.8). The result of applying sizeof to a base class subobject is the size of the base class type.75) When applied to an array, the result is the total number of bytes in the array. This implies that the size of an array of n elements is n times the size of an element.

- 3 The sizeof operator can be applied to a pointer to a function, but shall not be applied directly to a function.

- 4 The lvalue-to-rvalue (4.1), array-to-pointer (4.2), and function-to-pointer (4.3) standard conversions are not applied to the operand of sizeof.

- 5 The identifier in a sizeof ... expression shall name a parameter pack. The sizeof ... operator yields the number of arguments provided for the parameter pack identifier. A sizeof ... expression is a pack expansion (14.5.3). [Example:

```
template<class... Types>
struct count {
  static const std::size_t value = sizeof...(Types);
};
```

— end example]

- 6 The result of sizeof and sizeof ... is a constant of type std::size_t. [Note: std::size_t is defined in the standard header <cstddef> (18.2). — end note]

74) sizeof (bool) is not required to be 1. 75) The actual size of a base class subobject may be less than the result of applying sizeof to the subobject, due to virtual base classes and less strict padding requirements on base class subobjects.

```
new-expression:
    ::opt new new-placementopt new-type-id new-initializeropt
    ::opt new new-placementopt ( type-id ) new-initializeropt
new-placement:
    ( expression-list )
new-type-id:
    type-specifier-seq new-declaratoropt
new-declarator:
    ptr-operator new-declaratoropt
    noptr-new-declarator
noptr-new-declarator:
    [ expression ] attribute-specifier-seqopt
    noptr-new-declarator [ constant-expression ] attribute-specifier-seqopt
new-initializer:
    ( expression-listopt )
    braced-init-list
```

Entities created by a _new-expression_ have dynamic storage duration (3.7.4). [_Note:_ the lifetime of such an entity is not necessarily restricted to the scope in which it is created. —_end note_] If the entity is a non-array object, the _new-expression_ returns a pointer to the object created. If it is an array, the _new-expression_ returns a pointer to the initial element of the array.

- 2 If the _auto_ _type-specifier_ appears in the _type-specifier-seq_ of a _new-type-id_ or _type-id_ of a _new-expression_, the _new-expression_ shall contain a _new-initializer_ of the form
    ( assignment-expression )

The allocated type is deduced from the _new-initializer_ as follows: Let `e` be the _assignment-expression_ in the _new-initializer_ and `T` be the _new-type-id_ or _type-id_ of the _new-expression_, then the allocated type is the type deduced for the variable `x` in the invented declaration (7.1.6.4):
    T x(e);

[_Example:_
    new auto(1);             // allocated type is int
    auto x = new auto('a');  // allocated type is char, x is of type char*
— _end example_]

- 3 The _new-type-id_ in a _new-expression_ is the longest possible sequence of _new-declarator_s. [_Note:_ this prevents ambiguities between the declarator operators `&`, `&&`, `*`, and `[]` and their expression counterparts. —_end note_] [_Example:_
    new int * i;             // syntax error: parsed as (new int*) i, not as (new int)*i
The `*` is the pointer declarator and not the multiplication operator. — _end example_]

- 4 [_Note:_ parentheses in a _new-type-id_ of a _new-expression_ can have surprising effects. [_Example:_
    new int(*[10])();        // error
is ill-formed because the binding is
    (new int) (*[10])();     // error
Instead, the explicitly parenthesized version of the `new` operator can be used to create objects of compound types (3.9.2):

§ 5.3.4
