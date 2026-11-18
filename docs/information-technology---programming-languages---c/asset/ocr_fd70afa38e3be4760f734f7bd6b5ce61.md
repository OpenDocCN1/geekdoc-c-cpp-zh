+   — end example]

+   — an invocation of a constexpr constructor with arguments that, when substituted by function invocation substitution (7.1.5), do not produce all constant expressions for the constructor calls and full-expressions in the mem-initializers: [Example:

```
int x; // not constant
struct A {
  constexpr A(bool b) : m(b?42:x) { }
  int m;
};
constexpr int v = A(true).m; // OK: constructor call initializes
constexpr int w = A(false).m; // error: initializer for m is
                             // x, which is non-constant
```

+   — end example]

+   — an invocation of a constexpr function or a constexpr constructor that would exceed the implementation-defined recursion limits (see Annex B);

+   — a result that is not mathematically defined or not in the range of representable values for its type;

+   — a lambda-expression (5.1.2);

+   — an lvalue-to-value conversion (4.1) unless it is applied to

+   — a glvalue of integral or enumeration type that refers to a non-volatile const object with a preceding initialization, initialized with a constant expression, or

+   — a glvalue of literal type that refers to a non-volatile object defined with constexpr, or that refers to a sub-object of such an object, or

+   — a glvalue of literal type that refers to a non-volatile temporary object whose lifetime has not ended, initialized with a constant expression;

+   — an lvalue-to-value conversion (4.1) that is applied to a glvalue that refers to a non-active member of a union or a subobject thereof;

+   — an id-expression that refers to a variable or data member of reference type unless the reference has a preceding initialization, initialized with a constant expression;

+   — a dynamic cast (5.2.7);

+   — a reinterpret_cast (5.2.10);

+   — a pseudo-destructor call (5.2.4);

+   — increment or decrement operations (5.2.6, 5.3.2);

+   — a typedef expression (5.2.8) whose operand is of a polymorphic class type;

+   — a new-expression (5.3.4);

+   — a delete-expression (5.3.5);

+   — a subtraction (5.7) where both operands are pointers;

+   — a relational (5.9) or equality (5.10) operator where the result is unspecified;

+   — an assignment or a compound assignment (5.17); or

§ 5.19