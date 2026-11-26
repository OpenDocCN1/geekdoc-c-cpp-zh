# ## 2.2 PRE31-C. Avoid side effects in arguments to unsafe macros

An unsafe function-like macro is one whose expansion results in evaluating one of its parameters more than once or not at all. Never invoke an unsafe macro with arguments containing an assignment, increment, decrement, volatile access, input/output, or other expressions with side effects (including function calls, which may cause side effects).

The documentation for unsafe macros should warn against invoking them with arguments with side effects, but the responsibility is on the programmer using the macro. Because of the risks associated with their use, it is recommended that the creation of unsafe function-like macros be avoided. (See PRE00-C. Prefer inline or static functions to function-like macros.)

This rule is similar to EXP44-C. Do not rely on side effects in operands to sizeof, Alignof, or Generic.

# ### 2.2.1 Noncompliant Code Example

One problem with unsafe macros is side effects on macro arguments, as shown by this noncompliant code example:

```
#define ABS(x) (((x) < 0) ? -(x) : (x))

void func(int n) {
    /* Validate that n is within the desired range */
    int m = ABS(++n);

    /* ... */
}
```

The invocation of the ABS() macro in this example expands to

```
m = (((++n) < 0) ? -(++n) : (++n));
```

The resulting code is well defined but causes n to be incremented twice rather than once.

# ### 2.2.2 Compliant Solution

In this compliant solution, the increment operation ++n is performed before the call to the unsafe macro.

```
#define ABS(x) (((x) < 0) ? -(x) : (x)) /* UNSAFE */

void func(int n) {
    /* Validate that n is within the desired range */
    ++n;
}
int m = ABS(n);
```