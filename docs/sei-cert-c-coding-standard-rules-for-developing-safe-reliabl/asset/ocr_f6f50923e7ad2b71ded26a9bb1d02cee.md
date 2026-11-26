```
} }
```

# 6.1.3 Noncompliant Code Example

In this noncompliant code example, a floating-point loop counter is incremented by an amount that is too small to change its value given its precision:

```
void func(void) {
    for (float x = 100000001.0f; x <= 100000010.0f; x += 1.0f) {
    /* Loop may not terminate */
    }
}
```

On many implementations, this produces an infinite loop.

# 6.1.4 Compliant Solution

In this compliant solution, the loop counter is an integer from which the floating-point value is derived. The variable x is incremented to maintain the same value it held at each iteration of the loop in the noncompliant code example.

```
void func(void) {
    float x = 100000001.0f;
    for (size_t count = 1; count <= 10; ++count, x += 1.0f) {
    /* Loop iterates exactly 10 times */
    }
}
```

# 6.1.5 Risk Assessment

The use of floating-point variables as loop counters can result in unexpected behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FLP30-C | Low | Probable | Low | P6 | L2 |

# 6.1.6 Related Guidelines

| SEI CERT C++ Coding Standard | FLP30-CPP. Do not use floating-point variables as loop counters |
| CERT Oracle Secure Coding Standard for Java | NUM09-J. Do not use floating-point variables as loop counters |
| ISO/IEC TR 24772:2013 | Floating-Point Arithmetic (PLF) |
| MISRA C:2012 | Directive 1.1 (required) Rule 14.1 (required) |