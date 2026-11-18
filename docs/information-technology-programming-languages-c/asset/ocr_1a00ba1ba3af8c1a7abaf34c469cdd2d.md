```
void k() {
    link* q = new link;
    h(q);
}
```

declares p to be a reference to a pointer to link so h(q) will leave q with the value zero. See also 11.6.3. —end example]

4 It is unspecified whether or not a reference requires storage (6.7).

5 There shall be no references to references, no arrays of references, and no pointers to references. The declaration of a reference shall contain an initializer (11.6.3) except when the declaration contains an explicit extern specifier (10.1.1), is a class member (12.2) declaration within a class definition, or is the declaration of a parameter or a return type (11.3.5); see 6.1. A reference shall be initialized to refer to a valid object or function. [Note: In particular, a null reference cannot exist in a well-defined program, because the only way to create such a reference would be to bind it to the “object” obtained by indirection through a null pointer, which causes undefined behavior. As described in 12.2.4, a reference cannot be bound directly to a bit-field. —end note]

6 If a typedef-name (10.1.3, 17.1) or a decltype-specifier (10.1.7.2) denotes a type TR that is a reference to a type T, an attempt to create the type “lvalue reference to cv TR” creates the type “lvalue reference to T”, while an attempt to create the type “value reference to cv TR” creates the type TR. [Note: This rule is known as reference collapsing. —end note] [Example:

```
int i;
typedef int& LRI;
typedef int&& RRI;

LRI& r1 = i;        // r1 has the type int&
const LRI& r2 = i;    // r2 has the type int&
const LRI&& r3 = i;   // r3 has the type int&

RRI& r4 = i;        // r4 has the type int&
RRI&& r5 = 5;       // r5 has the type int&

decltype(r2)& r6 = 1; // r6 has the type int&
decltype(r2)&& r7 = i; // r7 has the type int&
```

—end example]

7 [Note: Forming a reference to function type is ill-formed if the function type has cv-qualifiers or a ref-qualifier; see 11.3.5. —end note]

# 11.3.3 Pointers to members [dcl.mptr]

1 In a declaration T D where D has the form
nested-name-specifier * attribute-specifier-seqopt cv-qualifier-seqopt D1

and the nested-name-specifier denotes a class, and the type of the identifier in the declaration T D1 is “derived-declarator-type-list T”, then the type of the identifier of D is “derived-declarator-type-list cv-qualifier-seq pointer to member of class nested-name-specifier of type T”. The optional attribute-specifier-seq (10.6.1) appertains to the pointer-to-member.

2 [Example:
struct X {
    void f(int);
    int a;
}; ]