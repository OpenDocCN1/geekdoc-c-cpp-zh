```
1 signed int si;
2 unsigned long ul;
3
4 void f(void)
5 {
6   /* ... */ si + ul;
7 }
```

# 715

Otherwise, if the type of the operand with signed integer type can represent all of the values of the type of the operand with unsigned integer type, then the operand with unsigned integer type is converted to the type of the operand with signed integer type.

# Commentary

This rule is worded in terms of representable values, not rank. It preserves the value of the operand, but not its signedness. While a greater range of representable values does map to greater rank, the reverse is not true. It is possible for types that differ in their rank to have the same range of representable values. The case of same representation is covered in the following rule.

# Other Languages

Most languages have a single integer type. Those that support an unsigned type usually only have one of them. A rule like this one is very unlikely to be needed.

# Common Implementations

In this case an implementation need not generate any machine code. The translator can simply regard the value as having the appropriate signed integer type.

# Example

In the following addition two possible combinations of representation yield the conversions:

+   1. 16-bit unsigned int plus 32-bit long ⇒ 32-bit long
+   2. 32-bit unsigned int plus 32-bit long ⇒ this rule not matched

```
1 unsigned int ui;
2 signed long sl;
3
4 void f(void)
5 {
6   /* ... */ ui + sl;
7 }
```

# 716

Otherwise, both operands are converted to the unsigned integer type corresponding to the type of the operand with signed integer type.

# Commentary

This rule is only reached when one operand is an unsigned integer type whose precision is greater than or equal to the precision of a signed type having a greater rank. This can occur when two standard types have the same representation, or when the unsigned type is an extended unsigned integer type (which must have a lesser rank than any standard integer type having the same precision). In this rule the result type is different from the type of either of the operands. The unsignedness is taken from one operand and the rank from another to create the final result type. This rule is the value-driven equivalent of the rank-driven rule specified previously.