the result of each of the operators is unspecified.

6 If both operands are of arithmetic or enumeration type, the usual arithmetic conversions are performed on both operands; each of the operators shall yield true if the specified relationship is true and false if it is false.

# 8.11 Bitwise AND operator

```
and-expression:
 equality-expression
 and-expression & equality-expression
```

1 The usual arithmetic conversions are performed; the result is the bitwise AND function of the operands. The operator applies only to integral or unscoped enumeration operands.

# 8.12 Bitwise exclusive OR operator

```
exclusive-or-expression:
 and-expression
 exclusive-or-expression ^ and-expression
```

1 The usual arithmetic conversions are performed; the result is the bitwise exclusive OR function of the operands. The operator applies only to integral or unscoped enumeration operands.

# 8.13 Bitwise inclusive OR operator

```
inclusive-or-expression:
 exclusive-or-expression
 inclusive-or-expression | exclusive-or-expression
```

1 The usual arithmetic conversions are performed; the result is the bitwise inclusive OR function of its operands. The operator applies only to integral or unscoped enumeration operands.

# 8.14 Logical AND operator

```
logical-and-expression:
 inclusive-or-expression
 logical-and-expression && inclusive-or-expression
```

1 The && operators groups left-to-right. The operands are both contextually converted to bool (Clause 7). The result is true if both operands are true and false otherwise. Unlike &, && guarantees left-to-right evaluation: the second operand is not evaluated if the first operand is false.

2 The result is a bool. If the second expression is evaluated, every value computation and side effect associated with the first expression is sequenced before every value computation and side effect associated with the second expression.

# 8.15 Logical OR operator

```
logical-or-expression:
 logical-and-expression
 logical-or-expression || logical-and-expression
```

1 The || operators groups left-to-right. The operands are both contextually converted to bool (Clause 7). It returns true if either of its operands is true, and false otherwise. Unlike |, || guarantees left-to-right evaluation; moreover, if the second operand is not evaluated if the first operand evaluates to true.

2 The result is a bool. If the second expression is evaluated, every value computation and side effect associated with the first expression is sequenced before every value computation and side effect associated with the second expression.