```
if ((left == Integer.MIN_VALUE) && (right == -1)) {
    throw new ArithmeticException("Integer overflow");
}
return left / right;
}
static final int safeNegate(int a) throws ArithmeticException {
    if (a == Integer.MIN_VALUE) {
        throw new ArithmeticException("Integer overflow");
    }
    return -a;
}
static final int safeAbs(int a) throws ArithmeticException {
    if (a == Integer.MIN_VALUE) {
        throw new ArithmeticException("Integer overflow");
    }
    return Math.abs(a);
}
```

These method calls are likely to be inlined by most just-in-time systems (JITs).
These checks can be simplified when the original type is char. Because the range of type
char includes only positive values, all comparisons with negative values may be omitted.

# Noncompliant Code Example

Either operation in this noncompliant code example could result in an overflow. When
overflow occurs, the result will be incorrect.

```
public static int multAccum(int oldAcc, int newVal, int scale) {
    // May result in overflow
    return oldAcc + (newVal * scale);
}
```

# Compliant Solution (Precondition Testing)

This compliant solution uses the safeAdd() and safeMultiply() methods defined in the
Precondition Testing section to perform secure integral operations or throw Arithmetic-
Exception on overflow.

```
public static int multAccum(int oldAcc, int newVal, int scale)
    throws ArithmeticException {
    return safeAdd(oldAcc, safeMultiply(newVal, scale));
}
```