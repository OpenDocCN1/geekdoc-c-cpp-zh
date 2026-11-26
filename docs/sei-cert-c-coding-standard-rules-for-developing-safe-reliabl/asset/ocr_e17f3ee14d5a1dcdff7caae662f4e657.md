# ## 4.9.2 Compliant Solution

The compliant solution depends on the intent of the programmer. If the intent is that the value of `i` is modifiable, then it should not be declared as a constant, as in this compliant solution:

```
```c
int **ipp;
int *ip;
int i = 42;

void func(void) {
    ipp = &ip; /* Valid */
    *ipp = i; /* Valid */
    *ip = 0; /* Valid */
}
```
```

If the intent is that the value of `i` is not meant to change, then do not write noncompliant code that attempts to modify it.

# ## 4.9.3 Risk Assessment

Modifying constant objects through nonconstant references is undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| EXP40-C | Low | Unlikely | Medium | P2 | L3 |

# ## 4.9.4 Related Guidelines

| CERT C Secure Coding Standard | EXP05-C. Do not cast away a const qualification STR30-C. Do not attempt to modify string literals |
|---|---|

# ## 4.9.5 Bibliography

| [ISO/IEC 9899:2011] | Subclause 6.7.3, “Type Qualifiers” |
|---|---|