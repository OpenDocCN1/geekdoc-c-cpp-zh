Otherwise if either is a pointer to a virtual member function, the result is unspecified. Otherwise they compare equal if and only if they would refer to the same member of the same most derived object (1.8) or the same subobject if they were dereferenced with a hypothetical object of the associated class type.

```
[Example:
struct B {
    int f();
};
struct L : B { };
struct R : B { };
struct D : L, B { };

int (B::*pb)() = &B::f;
int (L::*pl)() = pb;
int (R::*pr)() = pb;
int (D::*pd1)() = pl;
int (D::*pd2)() = pr;
bool x = (pd1 == pdr);    // false
— end example]
```

+   3 If two operands of type std::nullptr_t are compared, the result is true if the operator is ==, and false otherwise.

+   4 Each of the operators shall yield true if the specified relationship is true and false if it is false.

# 5.11 Bitwise AND operator [expr.bit.and]

and-expression:
 equality-expression
 and-expression & equality-expression

+   1 The usual arithmetic conversions are performed; the result is the bitwise AND function of the operands. The operator applies only to integral or unscoped enumeration operands.

# 5.12 Bitwise exclusive OR operator [expr.xor]

exclusive-or-expression:
 and-expression
 exclusive-or-expression ^ and-expression

+   1 The usual arithmetic conversions are performed; the result is the bitwise exclusive OR function of the operands. The operator applies only to integral or unscoped enumeration operands.

# 5.13 Bitwise inclusive OR operator [expr.or]

inclusive-or-expression:
 exclusive-or-expression
 inclusive-or-expression | exclusive-or-expression

+   1 The usual arithmetic conversions are performed; the result is the bitwise inclusive OR function of its operands. The operator applies only to integral or unscoped enumeration operands.

# 5.14 Logical AND operator [expr.log.and]

logical-and-expression:
 inclusive-or-expression
 logical-and-expression && inclusive-or-expression

§ 5.14