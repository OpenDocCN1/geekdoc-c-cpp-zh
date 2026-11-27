9 [Note: Operators can be regrouped according to the usual mathematical rules only where the operators really are associative or commutative.8 For example, in the following fragment

```
int a, b;
/* ... */
a = a + 32760 + b + 5;
```

the expression statement behaves exactly the same as

```
a = (((a + 32760) + b) + 5);
```

due to the associativity and precedence of these operators. Thus, the result of the sum (a + 32760) is next added to b, and that result is then added to 5 which results in the value assigned to a. On a machine in which overflows produce an exception and in which the range of values representable by an int is [-32768, +32767], the implementation cannot rewrite this expression as

```
a = ((a + b) + 32765);
```

since if the values for a and b were, respectively, -32754 and -15, the sum a + b would produce an exception while the original expression would not; nor can the expression be rewritten either as

```
a = ((a + 32765) + b);
```

or

```
a = (a + (b + 32765));
```

since the values for a and b might have been, respectively, 4 and -8 or -17 and 12. However on a machine in which overflows do not produce an exception and in which the results of overflows are reversible, the above expression statement can be rewritten by the implementation in any of the above ways because the same result will occur. — end note]

10 A constituent expression is defined as follows:

+   (10.1) — The constituent expression of an expression is that expression.

+   (10.2) — The constituent expressions of a braced-init-list or of a (possibly parenthesized) expression-list are the constituent expressions of the elements of the respective list.

+   (10.3) — The constituent expressions of a brace-or-equal-initializer of the form = initializer-clause are the constituent expressions of the initializer-clause.

[Example:

```
struct A { int x; };
struct B { int y; struct A a; };
B b = { 5, { 1+1 } };
```

The constituent expressions of the initializer used for the initialization of b are 5 and 1+1. — end example]

11 The immediate subexpressions of an expression e are

+   (11.1) — the constituent expressions of e's operands (Clause 5),

+   (11.2) — any function call that e implicitly invokes,

+   (11.3) — if e is a lambda-expression (5.1.5), the initialization of the entities captured by copy and the constituent expressions of the init-captures,

+   (11.4) — if e is a function call (5.2.2) or implicitly invokes a function, the constituent expressions of each default argument (8.3.6) used in the call, or

+   (11.5) — if e creates an aggregate object (8.6.1), the constituent expressions of each default member initializer (9.2) used in the initialization.

8) Overloaded operators are never assumed to be associative or commutative.