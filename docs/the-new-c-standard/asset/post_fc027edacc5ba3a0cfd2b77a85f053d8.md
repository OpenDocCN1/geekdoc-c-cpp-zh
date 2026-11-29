
execution of *expression 1* will not change the state of the abstract machine. It contains no side effects. Execution of *expression 2* will change the state of the abstract machine, but it may not have any effect on subsequent calculations; or, if it does, those calculations may not have any effect on the output of the program, so is a redundant side effect. *expression 3* contains a side effect, but in a nested subexpression. The root operator in *expression 3* does not contain a side effect.

## 6.3.2.3 Pointers

743 A pointer to **void** may be converted to or from a pointer to any incomplete or object type.

pointer to void converted to/from

### Commentary

Pointer to **void** is intended to implement the concept of a generic pointer (other terms include abstract pointer, anonymous pointer), which may point at an object having any type. Constraints on pointer conversions are discussed elsewhere.

523 generic pointer

1135 pointer conversions constraints

### C++

> An rvalue of type “pointer to cv **void**” can be explicitly converted to a pointer to object type.

5.2.9p10

In C++ incomplete types, other than cv **void**, are included in the set of object types.

475 object types

In C++ the conversion has to be explicit, while in C it can be implicit. C source code that relies on an implicit conversion being performed by a translator will not be accepted by a C++ translator.

The suggested resolution to SC22/WG21 DR #137 proposes changing the above sentence, from 5.2.9p10, to:

> An rvalue of type “pointer to cv1 **void**” can be converted to an rvalue of type “pointer to cv2 T,” where T is an object type and cv2 is the same cv-qualification as, or greater cv-qualification than, cv1.

Proposed change to C++

If this proposal is adopted, a pointer-to qualified type will no longer, in C++, be implicitly converted unless the destination type is at least as well qualified.

### Common Implementations

A pointer to **void** is required to have the same representation as a pointer to **char**. On existing processors where there is a difference between pointer representations, it is between pointer-to character types and pointers-to other types. So the above requirement is probably made possible by the previous representation requirement.

555 pointer to object representation and alignment requirements

### Coding Guidelines

The pointed-to type, of a pointer type, is useful information. It can be used by a translator to perform type checking and it tells readers of the source something about the pointed-to object. Converting a pointer type to pointer to **void** throws away this information, while converting a pointer to **void** to another pointer type adds information. Should this conversion process be signaled by an explicit cast, or is an implicit conversion acceptable? This issue is discussed elsewhere. The main difference between conversions involving pointer to **void** and other conversions is that they are primarily about a change of information content, not a change of value.

651 operand conversion automatic?

744

### Example

```c
extern int ei;
extern unsigned char euc;

void f(void *sp)
{
    (char *)sp++;
}

void q(void)
{
    unsigned char *p_uc = &euc;
    int *p_i = &ei;

    f(p_uc);
    f((void *)p_uc);

    f(p_i);
    f((void *)p_i);
}
```

A pointer to any incomplete or object type may be converted to a pointer to **void** and back again;

### Commentary

This is actually a requirement on the implementation that is worded as a permission for the language user. It implies that any pointer can be converted to pointer to **void** without loss of information about which (storage location) is being referred to. There is no requirement that the two pointer representations be the same (except for character types), only that the converted original can be converted back to a value that compares equal to the original (see next C sentence). This sentence is a special case of wording given elsewhere, except that here there are no alignment restrictions.

The purpose of this requirement is to support the passing of different types of pointers as function arguments, allowing a single function to handle multiple types rather than requiring multiple functions each handling a single type. This single function is passed sufficient information to enable it to interpret the pointed-to object in a meaningful way, or at least pass the pointer on to another function that does. Using a union type would be less flexible, since a new member would have to be added to the union type every time a new pointer type was passed to that function (which would be impossible to do in the interface to a third-party library).

### C++

> Except that converting an rvalue of type “pointer to T1” to the type “pointer to T2” (where T1 and T2 are object types and where the alignment requirements of T2 are no stricter than those of T1) and back to its original type yields the original pointer value, the result of such a pointer conversion is unspecified.

The C++ wording is more general than that for C. A pointer can be converted to any pointer type and back again, delivering the original value, provided the relative alignments are no stricter.

Source developed using a C++ translator may make use of pointer conversion sequences that are not required to be supported by a C translator.

### Coding Guidelines

Developers who want to convert a pointer-to-X into a pointer-to Y usually do so directly, using a single cast. A conversion path that goes via pointer to **void** is not seen as providing a more reliable result (it doesn’t) or a more *type correct* way of doing things (it isn’t).

A pointer converted to pointer to **void** and subsequently converted to a different pointer type is either unintended behavior by the developer or a case of deliberate type punning by the developer. Guideline recommendations are not intended to deal with constructs that are obviously faults, and the issue of type punning is discussed elsewhere.

The result shall compare equal to the original pointer.

### Commentary

This is a requirement on the implementation. It is not the same as one specifying that the representation shall be bit-for-bit identical. The standard says nothing about the internal representation of pointers. It is possible for two pointers to compare equal and have different bit representations.

### C++

> *A value of type pointer to object converted to "pointer to cv **void**"* *and back to the original pointer type will have its original value.*

In C++ incomplete types, other than **cv void**, are included in the set of object types.

### Common Implementations

Implementations don't usually change the representation of a pointer value when it is cast to another pointer type. However, when the target processor has a segmented architecture, there may be a library call that checks that the value is in canonical form. On most implementations, it is very likely that when converted back the result will be bit-for-bit identical to the original value.

For any qualifier *q*, a pointer to a non-*q*-qualified type may be converted to a pointer to the *q*-qualified version of the type;

### Commentary

This specification is asymmetric. The specification for when a pointer to a q-qualified type is converted to a pointer to a non-q-qualified version of the type is handled by the general wording on converting object and incomplete types. Converting a pointer to a non-q-qualified type to a pointer to a q-qualified version of the type is going to possibly:

- Limit the operations that will be performed on it (for the **const** qualifier).
- Prevent the translator from optimizing away accesses (for the **volatile** qualifier) and reusing values already held in a register.
- Improve the quality of optimizations performed by a translator (for the **restrict** qualifier) or cause undefined behavior.

When converting from a pointer-to-non-q-qualified to a pointer-to q-qualified type, under what circumstances is it possible to guarantee that the following requirements (sometimes known as *type safe* requirements) are met?

- 1. A program will not attempt to change the value of an object defined using the **const** qualifier.
- 2. A program will not access an object defined with the **volatile** in a manner that is not a volatile-qualified access.

For instance, allowing the implicit conversion char ** -> char const** would violate one of the above requirements. It could lead to a const-qualified object being modified:
