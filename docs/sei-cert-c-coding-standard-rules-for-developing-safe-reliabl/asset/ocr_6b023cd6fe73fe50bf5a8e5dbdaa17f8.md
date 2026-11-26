# 4.13.3 Compliant Solution (Intentional Assignment)

When the assignment is intended, this compliant solution explicitly uses inequality as the outermost expression while performing the assignment in the inner expression:

```
if ((a = b) != 0) {
/* ... */
}
```

It is less desirable in general, depending on what was intended, because it mixes the assignment in the condition, but it is clear that the programmer intended the assignment to occur.

# 4.13.4 Noncompliant Code Example

In this noncompliant code example, the expression x = y is used as the controlling expression of the while statement:

```
do { /* ... */ } while (foo(), x = y);
```

The same result can be obtained using the for statement, which is specifically designed to evaluate an expression on each iteration of the loop, just before performing the test in its controlling expression:

```
for (; x; foo(), x = y) { /* ... */ }
```

# 4.13.5 Compliant Solution (Unintentional Assignment)

When the assignment of y to x is not intended, the conditional block should be executed only when x is equal to y, as in this compliant solution:

```
do { /* ... */ } while (foo(), x == y);
```

# 4.13.6 Compliant Solution (Intentional Assignment)

When the assignment is intended, this compliant solution can be used:

```
do { /* ... */ } while (foo(), (x = y) != 0);
```

# 4.13.7 Noncompliant Code Example

In this noncompliant example, the expression p = q is used as the controlling expression of the while statement:

```
do { /* ... */ } while (x = y, p = q);
```